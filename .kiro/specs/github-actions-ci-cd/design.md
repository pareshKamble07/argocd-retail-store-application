# Design Document — GitHub Actions CI/CD Pipeline

## Overview

This document describes the technical design for the GitHub Actions CI/CD pipeline that automates the GitOps delivery loop for the retail-store-sample-app. The pipeline lives at `.github/workflows/deploy.yml` and covers five microservices: **cart**, **catalog**, **checkout**, **orders**, and **ui**.

The end-to-end flow is:

1. A developer pushes source code to the `gitops` branch.
2. The pipeline detects which of the five service source trees changed.
3. For each changed service, a parallel build job builds a Docker image, pushes it to a private Amazon ECR repository, and then updates `image.tag` and `image.repository` in `src/{service}/chart/values.yaml`.
4. The updated `values.yaml` is committed back to the `gitops` branch with a `[skip ci]` commit message, completing the GitOps loop.
5. ArgoCD detects the changed `values.yaml` on the `gitops` branch and automatically reconciles the Kubernetes deployment for that service.

The design is structured to ensure security (least-privilege, pinned action SHAs, no credential leakage), reliability (idempotent ECR provisioning, push-retry logic), observability (structured log messages at each key step), and efficiency (parallel per-service jobs triggered only when that service's source changes).

---

## Architecture

The workflow is composed of two logical stages:

```mermaid
flowchart TD
    A[Push to gitops branch] --> B[detect-changes job]
    B -->|outputs: cart=true/false\ncatalog=true/false\ncheckout=true/false\norders=true/false\nui=true/false| C{Fan-out}
    C -->|cart changed| D[build-cart job]
    C -->|catalog changed| E[build-catalog job]
    C -->|checkout changed| F[build-checkout job]
    C -->|orders changed| G[build-orders job]
    C -->|ui changed| H[build-ui job]
    D --> I[Update src/cart/chart/values.yaml\nGitbot commit → gitops]
    E --> J[Update src/catalog/chart/values.yaml\nGitbot commit → gitops]
    F --> K[Update src/checkout/chart/values.yaml\nGitbot commit → gitops]
    G --> L[Update src/orders/chart/values.yaml\nGitbot commit → gitops]
    H --> M[Update src/ui/chart/values.yaml\nGitbot commit → gitops]
    I --> N[ArgoCD detects values.yaml change → reconcile]
    J --> N
    K --> N
    L --> N
    M --> N
```

### Stage 1 — `detect-changes` job

Runs unconditionally on every push to `gitops`. Performs a `git diff HEAD~1 --name-only` to produce a list of changed file paths and maps each path to a service boolean output. All five build jobs declare `needs: detect-changes` to prevent any build from starting until this job completes successfully.

### Stage 2 — `build-{service}` jobs (parallel)

Five independent jobs, each gated by the corresponding service boolean output from Stage 1. Jobs that are not triggered (flag is `false`) exit immediately with a skip step. Jobs that are triggered execute the full build sequence:

```
checkout → configure-aws-credentials → ecr-login → ensure-ecr-repo → docker-build → docker-push → update-values → gitbot-commit-push
```

All five build jobs run concurrently with `continue-on-error: false` at the step level but the workflow uses `continue-on-error: true` at the job level so that one failing service does not cancel sibling jobs.

---

## Components and Interfaces

### 1. Workflow Trigger Block

```yaml
on:
  push:
    branches:
      - gitops
  workflow_dispatch: {}
```

The `workflow_dispatch` trigger enables manual runs from the GitHub Actions UI. When triggered manually, the change detection job marks all five services as changed (all flags default to `'true'`).

### 2. `detect-changes` Job

**Inputs:** `github.event_name`, `github.sha`  
**Outputs:** `cart`, `catalog`, `checkout`, `orders`, `ui` — string values `'true'` or `'false'`

```mermaid
flowchart LR
    A[git diff HEAD~1 --name-only] --> B{file path prefix?}
    B -->|src/cart/| C[cart=true]
    B -->|src/catalog/| D[catalog=true]
    B -->|src/checkout/| E[checkout=true]
    B -->|src/orders/| F[orders=true]
    B -->|src/ui/| G[ui=true]
    B -->|other| H[flag unchanged]
```

The diff command runs inside a step that outputs values to `$GITHUB_OUTPUT`. If `git diff HEAD~1` fails (e.g., shallow clone with a single commit), the step catches the error and defaults all five flags to `'true'`. If `event_name == 'workflow_dispatch'`, all five flags are set to `'true'` before the diff runs.

**Shallow clone handling:** The `actions/checkout` step in `detect-changes` uses `fetch-depth: 2` to ensure `HEAD~1` is always available for the diff.

### 3. `build-{service}` Job Template

Each service job follows the same step sequence. The design uses a repeated job definition (no matrix, to satisfy the requirement for individually named and addressable jobs):

| Step | Action / Command | Key Details |
|------|-----------------|-------------|
| Skip check | `if: needs.detect-changes.outputs.{service} == 'true'` | Job-level condition; if false, entire job is skipped |
| Checkout | `actions/checkout@{SHA}` | `fetch-depth: 1`, `ref: gitops` |
| Configure AWS | `aws-actions/configure-aws-credentials@{SHA}` | Reads `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_ACCOUNT_ID` from secrets |
| Verify identity | `aws sts get-caller-identity` | Asserts non-empty `Account` field; fails the step otherwise |
| ECR Login | `aws-actions/amazon-ecr-login@{SHA}` | Returns `registry` output used in subsequent steps |
| Ensure ECR repo | inline shell | `aws ecr describe-repositories` → create if 404, else skip; `--image-scanning-configuration scanOnPush=true` on create |
| Build image | `docker build` | `--file src/{service}/Dockerfile --tag {URI}:{SHORT_SHA} --tag {URI}:latest src/{service}/` |
| Push image | `docker push` | Pushes both `SHORT_SHA` and `latest` tags |
| Update values.yaml | inline shell (`sed`) | Replaces `image.tag` and `image.repository` top-level keys only |
| Gitbot commit | inline git commands | Configures identity, stages `values.yaml`, commits, pushes with rebase-retry |

**SHORT_SHA computation:**

```yaml
env:
  SHORT_SHA: ${{ github.sha }}
```

In the build step, `SHORT_SHA` is computed inline:

```bash
SHORT_SHA="${GITHUB_SHA:0:7}"
```

### 4. ECR Repository Idempotency Logic

```bash
SERVICE="cart"   # substituted per job
REGION="${AWS_REGION}"
ACCOUNT="${AWS_ACCOUNT_ID}"
REPO_NAME="retail-store-${SERVICE}"

if aws ecr describe-repositories --repository-names "${REPO_NAME}" --region "${REGION}" 2>/dev/null; then
  echo "ECR repository ${REPO_NAME} already exists"
else
  echo "Creating ECR repository ${REPO_NAME}"
  aws ecr create-repository \
    --repository-name "${REPO_NAME}" \
    --region "${REGION}" \
    --image-scanning-configuration scanOnPush=true \
    --image-tag-mutability MUTABLE
fi
```

If `create-repository` returns a non-zero exit code, the step fails and the job halts before any docker build or push.

### 5. `values.yaml` Update Logic

The update uses `sed` to perform in-place substitution of only the top-level `image.tag` and `image.repository` keys. This approach preserves comments, blank lines, and nested sub-chart image fields (e.g., `dynamodb.image.tag`):

```bash
SERVICE="cart"
SHORT_SHA="abc1234"
ECR_URI="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/retail-store-${SERVICE}"
VALUES_FILE="src/${SERVICE}/chart/values.yaml"

# Update only top-level image.tag (the line directly following 'image:')
sed -i "s|^  tag:.*|  tag: \"${SHORT_SHA}\"|" "${VALUES_FILE}"

# Update only top-level image.repository
sed -i "s|^  repository:.*|  repository: ${ECR_URI}|" "${VALUES_FILE}"
```

The regex anchors (`^`) ensure that only lines at the two-space indent level directly under the top-level `image:` key are matched. Lines like `    tag:` (four-space indent, inside `dynamodb.image`) are not touched.

> **Design decision:** `sed` is preferred over `yq` because it is universally available on the `ubuntu-latest` runner without additional installation steps, and the target lines are structurally simple. If the values.yaml structure ever becomes more complex, migrating to `yq` (with pinned version) is straightforward.

### 6. Gitbot Commit and Push with Rebase Retry

```bash
git config user.name  "GitHub Actions"
git config user.email "actions@github.com"
git add "src/${SERVICE}/chart/values.yaml"
git commit -m "ci: update ${SERVICE} image tag to ${SHORT_SHA} [skip ci]"

# Push with one rebase retry on non-fast-forward rejection
if ! git push origin gitops; then
  echo "Push rejected, attempting rebase and retry..."
  git pull --rebase origin gitops
  git push origin gitops || { echo "Retry push failed for ${SERVICE}"; exit 1; }
fi
```

The `[skip ci]` token in the commit message causes GitHub Actions to skip triggering a new workflow run for this automated commit, preventing infinite loops.

### 7. Permissions Model

```yaml
# Workflow-level default: read only
permissions:
  contents: read

jobs:
  detect-changes:
    permissions:
      contents: read   # only reads git history
  
  build-cart:          # same pattern for all five build jobs
    permissions:
      contents: write  # needed for gitbot commit+push step only
```

`contents: write` is applied at the job level (not step level, since GitHub Actions does not support step-level permissions). The write permission covers the entire job but is the minimum required for the gitbot commit step.

### 8. Pinned Action SHAs

All third-party actions are pinned to 40-character commit SHAs. The table below lists the actions and their intended pinned versions (SHAs to be verified against official release tags at implementation time):

| Action | Tag at time of design | Note |
|--------|----------------------|------|
| `actions/checkout` | `v4` → pin to full SHA | Standard checkout |
| `aws-actions/configure-aws-credentials` | `v4` → pin to full SHA | AWS auth |
| `aws-actions/amazon-ecr-login` | `v2` → pin to full SHA | ECR docker login |

---

## Data Models

### Job Output Schema (`detect-changes`)

```
outputs:
  cart:     string  # "true" | "false"
  catalog:  string  # "true" | "false"
  checkout: string  # "true" | "false"
  orders:   string  # "true" | "false"
  ui:       string  # "true" | "false"
```

### Image Tag Schema

```
Full URI:    {AWS_ACCOUNT_ID}.dkr.ecr.{AWS_REGION}.amazonaws.com/retail-store-{service}:{SHORT_SHA}
Latest tag:  {AWS_ACCOUNT_ID}.dkr.ecr.{AWS_REGION}.amazonaws.com/retail-store-{service}:latest
SHORT_SHA:   first 7 characters of github.sha (lowercase hex)
```

### `values.yaml` Target Fields

The pipeline reads and writes the top-level `image` map in each service's `values.yaml`. Example (cart):

```yaml
image:
  repository: <AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/retail-store-cart
  pullPolicy: Always
  tag: "abc1234"
```

Only `image.repository` and `image.tag` are written. All other keys (`pullPolicy`, `replicaCount`, `dynamodb.image.*`, etc.) are preserved as-is.

### Gitbot Commit Message Schema

```
ci: update {service} image tag to {SHORT_SHA} [skip ci]
```

Where `{service}` is one of: `cart`, `catalog`, `checkout`, `orders`, `ui`, and `{SHORT_SHA}` is the 7-character SHA.

### GitHub Secrets Interface

| Secret Name | Usage |
|------------|-------|
| `AWS_ACCESS_KEY_ID` | IAM access key for ECR push |
| `AWS_SECRET_ACCESS_KEY` | IAM secret key for ECR push |
| `AWS_REGION` | Target AWS region (e.g., `us-east-1`) |
| `AWS_ACCOUNT_ID` | 12-digit AWS account ID for ECR URI construction |

### ECR Repository Naming Convention

```
retail-store-{service}
```

Where `{service}` ∈ `{cart, catalog, checkout, orders, ui}`.

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

#### Consolidation Notes

Before listing properties, all PROPERTY-classified criteria were reviewed and consolidated where possible:

- **5.3 and 5.4** (SHA tag and :latest tag construction) share the same logic and inputs — combined into a single image URI property.
- **6.1 and 6.2** (image.tag and image.repository update) are performed by the same operation on the same file — combined into a single values update property.
- **6.3 and 6.4** (field preservation and sub-chart protection) test the same invariant from different angles — combined into a single preservation property.
- **8.1, 8.2, and 8.4** all test log message string construction — combined into a single log output property.
- **2.1–2.5 and 2.8** all test facets of the same change detection function — combined into two properties (one for correct flag setting, one for flag type).

After reflection: 7 distinct, non-redundant properties remain.

---

### Property 1: Change Detection Correctly Identifies Modified Services

*For any* non-empty set of file paths where at least one path begins with `src/{service}/`, the change detection function SHALL return `true` for that service and `false` for all services whose paths are not present in the input set.

**Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5, 2.8**

---

### Property 2: Change Detection Outputs Are Strictly Boolean Strings

*For any* input set of changed file paths, each of the five service outputs produced by the change detection function SHALL be either the string `'true'` or the string `'false'`, and no other value.

**Validates: Requirements 2.8**

---

### Property 3: Image URI Construction Matches Expected Format

*For any* valid AWS account ID (12 digits), AWS region string, service name from the allowed set, and 7-character lowercase hex SHORT_SHA, the constructed Docker image tags SHALL be:
- `{account_id}.dkr.ecr.{region}.amazonaws.com/retail-store-{service}:{SHORT_SHA}`
- `{account_id}.dkr.ecr.{region}.amazonaws.com/retail-store-{service}:latest`

**Validates: Requirements 5.2, 5.3, 5.4**

---

### Property 4: `values.yaml` Image Fields Are Updated Correctly

*For any* valid `values.yaml` file content, service name, ECR URI, and SHORT_SHA, after running the update operation:
- The top-level `image.tag` field SHALL equal `SHORT_SHA`
- The top-level `image.repository` field SHALL equal the ECR URI

**Validates: Requirements 6.1, 6.2**

---

### Property 5: `values.yaml` Non-Image Fields Are Preserved

*For any* valid `values.yaml` file content containing arbitrary fields, YAML comments, blank lines, and sub-chart image fields (e.g., `dynamodb.image.tag`, `mysql.image.repository`), after running the update operation, all content other than the top-level `image.tag` and `image.repository` values SHALL be byte-for-byte identical to the original.

**Validates: Requirements 6.3, 6.4**

---

### Property 6: Gitbot Commit Message Matches Expected Format

*For any* service name from the allowed set and any 7-character SHORT_SHA string, the constructed commit message SHALL be exactly:

```
ci: update {service} image tag to {SHORT_SHA} [skip ci]
```

**Validates: Requirements 6.5**

---

### Property 7: All Third-Party Action References Are Pinned to Full SHA

*For any* `uses:` directive in the workflow YAML file, the version specifier (the string following `@`) SHALL consist of exactly 40 lowercase hexadecimal characters and no other characters.

**Validates: Requirements 9.3**

---

## Error Handling

### AWS Credential Validation

If any of the four required GitHub Secrets resolves to an empty string at job startup, an early validation step checks each variable and exits with a descriptive error before any AWS API call is made:

```bash
for secret in AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_REGION AWS_ACCOUNT_ID; do
  if [ -z "${!secret}" ]; then
    echo "ERROR: Required secret '${secret}' is not set or is empty."
    exit 1
  fi
done
```

### STS Identity Verification

After `configure-aws-credentials`, the pipeline runs:

```bash
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
if [ -z "${ACCOUNT}" ]; then
  echo "ERROR: AWS authentication failed — STS GetCallerIdentity returned empty Account."
  exit 1
fi
echo "Authenticated as AWS account: ${ACCOUNT}"
```

### ECR Provisioning Failure

If `aws ecr create-repository` exits non-zero, the step exits with a message identifying the repository name and the AWS error output:

```bash
aws ecr create-repository ... || {
  echo "ERROR: Failed to create ECR repository 'retail-store-${SERVICE}'. Halting before build."
  exit 1
}
```

### Docker Build Failure

The `docker build` step exits non-zero on any build error. Because no subsequent step has an `if: always()` guard, the job halts naturally — the push and values-update steps are skipped automatically.

### ECR Push Failure

The `docker push` steps exit non-zero on any push error. The `values.yaml` update step is placed after both push steps, so it is skipped automatically if either push fails.

### Gitbot Push Rejection (Concurrent Parallel Jobs)

When multiple service jobs complete near-simultaneously, git push may be rejected due to a non-fast-forward state. The retry logic performs exactly one rebase and retry:

```bash
if ! git push origin gitops; then
  git pull --rebase origin gitops
  git push origin gitops || { echo "ERROR: Retry push failed for ${SERVICE} values.yaml"; exit 1; }
fi
```

If the retry also fails (e.g., a second concurrent job pushed during the rebase), the job fails with a clear error message.

### Job Failure Isolation

All five build jobs declare `continue-on-error: true` at the job level. This means a failure in `build-cart` does not cancel `build-catalog`, `build-checkout`, etc. The overall workflow run is reported as failed if any job exits non-zero, but all sibling jobs are allowed to complete.

### Job Summary on Failure

On build job failure, a step with `if: failure()` writes to `$GITHUB_STEP_SUMMARY`:

```bash
echo "### Build Failed: ${SERVICE}" >> "$GITHUB_STEP_SUMMARY"
echo "- Failing step: ${FAILED_STEP}" >> "$GITHUB_STEP_SUMMARY"
echo "- Exit code: ${EXIT_CODE}" >> "$GITHUB_STEP_SUMMARY"
```

---

## Testing Strategy

This pipeline is declarative YAML and shell scripting. The majority of its logic resides in:
1. The change detection shell function (file path → boolean flags)
2. The image URI and commit message string construction functions
3. The `values.yaml` sed update operation

These are the only components amenable to unit or property-based testing. All other behavior (workflow scheduling, GitHub Actions trigger logic, AWS API calls, git remote operations) is verified through integration/smoke tests.

### PBT Applicability Assessment

Property-based testing IS applicable to this feature for the shell script logic components: change detection, URI construction, values.yaml update, and commit message construction. These are pure string/data transformation functions with no external dependencies, and input variation meaningfully exercises edge cases.

PBT is NOT applicable to: workflow trigger behavior (GitHub platform), AWS API calls (external service), git remote operations (external service), Docker build/push (external tool).

### Property-Based Tests

Use a property-based testing framework appropriate for shell script testing. Since the logic is in bash, the recommended approach is to extract each logical unit into a testable bash function and test it using **Bats** (Bash Automated Testing System) with **bats-support** and **bashunit** for property-style generation, or alternatively rewrite the core logic functions in Python and test with **Hypothesis**.

**Minimum 100 iterations per property test** due to randomization.

#### Property 1: Change detection identifies modified services

```
Feature: github-actions-ci-cd, Property 1: change detection correctly identifies modified services
```
Generate random sets of file paths, ensuring the service flags produced by the detection function match exactly the services whose paths appear in the input.

#### Property 2: Change detection outputs are boolean strings

```
Feature: github-actions-ci-cd, Property 2: change detection outputs are strictly boolean strings
```
For any random file path input, assert each of the five outputs is exactly `'true'` or `'false'`.

#### Property 3: Image URI construction matches expected format

```
Feature: github-actions-ci-cd, Property 3: image URI construction matches expected format
```
Generate random (but structurally valid) account IDs, regions, service names, and SHAs. Assert the produced tag strings match the expected URI format precisely.

#### Property 4: values.yaml image fields updated correctly

```
Feature: github-actions-ci-cd, Property 4: values.yaml image fields are updated correctly
```
Generate random `values.yaml` content (with valid YAML structure) and random SHAs/URIs. Apply the update function. Assert `image.tag` equals the input SHA and `image.repository` equals the input URI.

#### Property 5: values.yaml non-image fields preserved

```
Feature: github-actions-ci-cd, Property 5: values.yaml non-image fields are preserved
```
Generate random `values.yaml` content with varying other fields, comments, blank lines, and sub-chart image fields. Apply the update function. Assert the difference between original and updated file is exactly two lines (image.tag and image.repository values).

#### Property 6: Commit message format

```
Feature: github-actions-ci-cd, Property 6: gitbot commit message matches expected format
```
Generate random service names from the allowed set and random 7-char hex SHAs. Assert the constructed commit message matches the exact template string.

#### Property 7: All action SHAs are pinned

```
Feature: github-actions-ci-cd, Property 7: all third-party action references are pinned to full SHA
```
Parse the workflow YAML file and extract all `uses:` values. For each, assert the version specifier after `@` is exactly 40 hex characters. Run against the actual workflow file (not generated input — this is a structural assertion over the document).

### Unit / Example-Based Tests

- **Missing secret detection**: Test each of the four secrets absent individually; verify exit code 1 and error message names the missing secret.
- **ECR repo exists path**: Mock `aws ecr describe-repositories` to return success; verify create is not called.
- **ECR repo absent path**: Mock `aws ecr describe-repositories` to return error; verify create is called with `scanOnPush=true`.
- **ECR create failure**: Mock `aws ecr create-repository` to return error; verify job halts with descriptive message before docker build.
- **Push retry success**: Mock `git push` to fail once then succeed; verify rebase-and-retry sequence is followed.
- **Push retry failure**: Mock `git push` to fail twice; verify job exits with error message.
- **workflow_dispatch all-services**: Verify that when `event_name == 'workflow_dispatch'`, all five service flags are `'true'`.
- **Shallow clone fallback**: Simulate `git diff HEAD~1` failure; verify all five flags are `'true'`.

### Integration / Smoke Tests

- **Branch trigger filter**: Push to a non-`gitops` branch; verify workflow does not execute.
- **gitops push trigger**: Push to `gitops` branch; verify workflow executes.
- **AWS authentication**: Verify STS `get-caller-identity` returns a non-empty account after credential configuration.
- **End-to-end single service**: Modify `src/cart/Dockerfile`, push to `gitops`, verify image appears in ECR and `src/cart/chart/values.yaml` is updated with the correct SHA.
- **Parallel execution**: Modify two services in one push; verify both build jobs run concurrently and both `values.yaml` files are updated.
- **Failure isolation**: Introduce a deliberate build failure in one service; verify the other service's job completes successfully.
- **ArgoCD reconciliation**: After a successful pipeline run, verify ArgoCD detects the `values.yaml` change and reconciles the deployment within its configured sync interval.
