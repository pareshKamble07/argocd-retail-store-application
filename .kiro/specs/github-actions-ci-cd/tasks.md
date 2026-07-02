# Implementation Plan: GitHub Actions CI/CD Pipeline

## Overview

Implement the GitHub Actions CI/CD pipeline at `.github/workflows/deploy.yml` for the retail-store-sample-app. The pipeline automates the full GitOps delivery loop: detecting which of the five microservices changed on a `gitops` branch push, building and pushing Docker images to Amazon ECR, and updating `image.tag`/`image.repository` in each service's Helm chart `values.yaml`. Property-based tests for the shell logic are written in Python + Hypothesis and placed under `tests/`.

---

## Tasks

- [ ] 1. Create test infrastructure and helper library
  - Create `tests/` directory with a `conftest.py` (or shared fixtures file) and install Hypothesis + PyYAML as test dependencies (`tests/requirements.txt`)
  - Extract the three pure shell functions (change detection, image URI construction, values.yaml update, commit message construction) into a testable Python module `tests/pipeline_logic.py` that mirrors the bash logic so properties can be exercised without running bash
  - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.8, 2.9, 5.3, 5.4, 6.1, 6.2, 6.3, 6.4, 6.5, 9.3_

- [ ] 2. Implement and test change-detection logic
  - [ ] 2.1 Implement `detect_changed_services(file_paths: list[str]) -> dict[str, bool]` in `tests/pipeline_logic.py`
    - Returns a dict with keys `cart`, `catalog`, `checkout`, `orders`, `ui` set to `True` if any path starts with `src/{service}/`, `False` otherwise
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.8_

  - [ ]* 2.2 Write property test for change detection — Property 1
    - **Property 1: Change detection correctly identifies modified services**
    - **Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5, 2.8**
    - Generate random non-empty sets of file paths; assert each service flag equals whether any path has the matching `src/{service}/` prefix
    - Minimum 100 iterations

  - [ ]* 2.3 Write property test for change detection — Property 2
    - **Property 2: Change detection outputs are strictly boolean strings**
    - **Validates: Requirements 2.8**
    - For any random file path input, assert all five returned values are exactly `True` or `False` (boolean), never `None` or any other type
    - Minimum 100 iterations

- [ ] 3. Implement and test image URI and commit message construction
  - [ ] 3.1 Implement `build_image_uris(account_id, region, service, short_sha)` and `build_commit_message(service, short_sha)` in `tests/pipeline_logic.py`
    - `build_image_uris` returns a tuple `(sha_tag_uri, latest_uri)` matching the ECR URI schema
    - `build_commit_message` returns the exact `ci: update {service} image tag to {short_sha} [skip ci]` string
    - _Requirements: 5.3, 5.4, 6.5, 8.1, 8.2_

  - [ ]* 3.2 Write property test for image URI construction — Property 3
    - **Property 3: Image URI construction matches expected format**
    - **Validates: Requirements 5.2, 5.3, 5.4**
    - Generate random valid account IDs (12 digits), region strings, service names from the allowed set, and 7-char lowercase hex SHAs; assert both produced tag strings match the expected URI template exactly
    - Minimum 100 iterations

  - [ ]* 3.3 Write property test for commit message format — Property 6
    - **Property 6: Gitbot commit message matches expected format**
    - **Validates: Requirements 6.5**
    - Generate random service names from `{cart, catalog, checkout, orders, ui}` and random 7-char hex SHAs; assert the output equals the exact template string
    - Minimum 100 iterations

- [ ] 4. Implement and test values.yaml update logic
  - [ ] 4.1 Implement `apply_values_update(content: str, ecr_uri: str, short_sha: str) -> str` in `tests/pipeline_logic.py`
    - Performs the same substitution as the `sed` commands in the design: replaces only lines matching `^  tag:` and `^  repository:` (two-space indent, top-level `image:` block)
    - Returns the updated file content as a string
    - _Requirements: 6.1, 6.2, 6.3, 6.4_

  - [ ]* 4.2 Write property test for values.yaml update — Property 4
    - **Property 4: values.yaml image fields are updated correctly**
    - **Validates: Requirements 6.1, 6.2**
    - Generate random `values.yaml` content (with a valid top-level `image:` block containing `repository:` and `tag:` at two-space indent); apply the update; assert `image.tag` equals `short_sha` and `image.repository` equals `ecr_uri`
    - Minimum 100 iterations

  - [ ]* 4.3 Write property test for values.yaml field preservation — Property 5
    - **Property 5: values.yaml non-image fields are preserved**
    - **Validates: Requirements 6.3, 6.4**
    - Generate random `values.yaml` content with arbitrary other fields, YAML comments, blank lines, and sub-chart image fields (e.g., `dynamodb.image.tag` at four-space indent); apply the update; assert every line except the two updated lines is byte-for-byte identical to the original
    - Minimum 100 iterations

- [ ] 5. Checkpoint — Ensure all property and unit tests pass
  - Run `python -m pytest tests/` and confirm all tests pass; ask the user if questions arise.

- [ ] 6. Create the workflow file skeleton and trigger configuration
  - Create `.github/workflows/deploy.yml` with the `on:` trigger block (`push: branches: [gitops]` and `workflow_dispatch: {}`) and the top-level `permissions: contents: read` default
  - _Requirements: 1.1, 1.2, 1.3, 9.1_

- [ ] 7. Implement the `detect-changes` job
  - Add the `detect-changes` job to `deploy.yml` with `permissions: contents: read`, `fetch-depth: 2` checkout using `actions/checkout` pinned to its full 40-character commit SHA
  - Add an inline shell step that: sets all flags to `'true'` when `event_name == 'workflow_dispatch'`, otherwise runs `git diff HEAD~1 --name-only`, maps each path to its service flag, and falls back to all-true on diff failure (shallow clone)
  - Expose five job outputs (`cart`, `catalog`, `checkout`, `orders`, `ui`) from `$GITHUB_OUTPUT`
  - _Requirements: 1.3, 1.4, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.8, 2.9_

- [ ] 8. Implement the `build-{service}` job template (cart first)
  - Add the `build-cart` job with `needs: detect-changes`, job-level condition `if: needs.detect-changes.outputs.cart == 'true'`, `continue-on-error: true`, and `permissions: contents: write`
  - Add the following steps in order:
    - **Checkout**: `actions/checkout` (pinned SHA), `fetch-depth: 1`, `ref: gitops`
    - **Validate secrets**: inline bash that checks all four AWS secrets are non-empty, exits 1 with named-secret error if any is absent
    - **Configure AWS credentials**: `aws-actions/configure-aws-credentials` (pinned SHA) reading the four secrets
    - **Verify STS identity**: inline bash calling `aws sts get-caller-identity`, asserting non-empty `Account`
    - **ECR login**: `aws-actions/amazon-ecr-login` (pinned SHA)
    - **Ensure ECR repo**: inline bash with idempotency logic (`describe-repositories` → create if absent with `scanOnPush=true`)
    - **Build and push image**: inline bash computing `SHORT_SHA="${GITHUB_SHA:0:7}"`, running `docker build` with SHA and latest tags, then `docker push` both tags; log full image URI
    - **Update values.yaml**: inline bash `sed` commands updating only `^  tag:` and `^  repository:` in `src/cart/chart/values.yaml`
    - **Gitbot commit and push**: inline bash configuring git identity, staging, committing with `[skip ci]` message, pushing with one rebase-retry
    - **Failure summary**: step with `if: failure()` writing to `$GITHUB_STEP_SUMMARY`
  - _Requirements: 1.4, 3.1, 3.2, 3.3, 3.4, 3.5, 4.1, 4.2, 4.3, 4.4, 4.5, 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7, 5.8, 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7, 7.1, 7.3, 7.4, 8.1, 8.2, 8.3, 8.4, 8.5, 9.1, 9.3, 9.4, 9.5_

- [ ] 9. Replicate `build-{service}` job for the remaining four services
  - Copy the `build-cart` job four times in `deploy.yml`, substituting `cart` → `catalog`, `checkout`, `orders`, `ui` for all service-specific strings (job name, condition output key, Dockerfile path, ECR repo name, values.yaml path, commit message)
  - Verify that all five jobs are named independently and their conditions reference the correct `detect-changes` output key
  - _Requirements: 7.1, 7.2, 7.3, 7.4_

- [ ] 10. Pin all third-party action SHAs and verify security configuration
  - Replace all `actions/checkout@v4`, `aws-actions/configure-aws-credentials@v4`, and `aws-actions/amazon-ecr-login@v2` references with their full 40-character commit SHAs (verify against official GitHub release tags)
  - Confirm top-level `permissions: contents: read` is set and only `build-*` jobs have `permissions: contents: write`
  - Confirm no secret values appear in any `env:` or `with:` plaintext field
  - _Requirements: 9.1, 9.2, 9.3, 9.4_

- [ ]* 10.1 Write property test for pinned action SHAs — Property 7
  - **Property 7: All third-party action references are pinned to full SHA**
  - **Validates: Requirements 9.3**
  - Parse `.github/workflows/deploy.yml` and extract all `uses:` values; for each, assert the version specifier after `@` is exactly 40 lowercase hex characters
  - This is a structural assertion over the actual workflow file

- [ ] 11. Final checkpoint — Ensure all tests pass
  - Run `python -m pytest tests/` and confirm all tests pass; ask the user if questions arise.

---

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- The implementation language for pipeline logic is **bash** (in the workflow YAML) and **Python + Hypothesis** for the property-based tests
- `tests/pipeline_logic.py` mirrors the bash logic in Python to make it unit-testable without executing shell; the bash implementation in the YAML is the authoritative runtime version
- Property tests must run a minimum of 100 iterations each (configure via `settings(max_examples=100)`)
- Action SHAs must be verified against the official GitHub releases at implementation time — the design lists target versions (v4/v2) but not the actual SHAs
- The `[skip ci]` token in gitbot commit messages prevents recursive workflow triggers
- Sub-chart image fields (e.g., `dynamodb.image.tag` at four-space indent) must never be modified by the `sed` update — this is enforced by anchoring on `^  tag:` (exactly two leading spaces)

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1"] },
    { "id": 1, "tasks": ["2.1", "3.1", "4.1"] },
    { "id": 2, "tasks": ["2.2", "2.3", "3.2", "3.3", "4.2", "4.3"] },
    { "id": 3, "tasks": ["6"] },
    { "id": 4, "tasks": ["7"] },
    { "id": 5, "tasks": ["8"] },
    { "id": 6, "tasks": ["9", "10"] },
    { "id": 7, "tasks": ["10.1"] }
  ]
}
```
