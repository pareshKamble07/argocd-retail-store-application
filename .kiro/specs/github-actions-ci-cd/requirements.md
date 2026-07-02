# Requirements Document

## Introduction

This feature introduces a GitHub Actions CI/CD pipeline for the retail-store-sample-app. The pipeline enables fully automated, GitOps-driven delivery for five microservices: **cart**, **catalog**, **checkout**, **orders**, and **ui**. When a developer pushes source code changes to the `gitops` branch, the pipeline detects which service changed, builds and pushes a Docker image to a private Amazon ECR repository, and updates the `image.tag` field in that service's Helm chart `values.yaml`. ArgoCD then detects the updated values file and automatically reconciles the Kubernetes deployment — completing the GitOps loop with no manual steps.

---

## Glossary

- **CI_CD_Pipeline**: The GitHub Actions workflow defined in `.github/workflows/deploy.yml` that automates build, push, and Helm chart update operations.
- **Service**: One of the five application microservices — `cart`, `catalog`, `checkout`, `orders`, or `ui` — each located under `src/{service}/` with its own Dockerfile and Helm chart at `src/{service}/chart/`.
- **ECR**: Amazon Elastic Container Registry — the private container registry used to store built Docker images.
- **ECR_Repository**: A per-service private ECR repository named `retail-store-{service}` (e.g., `retail-store-cart`).
- **Helm_Chart**: The Helm chart for a service located at `src/{service}/chart/`, including `values.yaml` which holds `image.repository` and `image.tag` fields.
- **Image_Tag**: The Docker image tag written into `values.yaml` under `image.tag`; set to the 7-character short Git commit SHA of the triggering commit.
- **Change_Detection**: The mechanism by which the CI_CD_Pipeline determines which services have modified source files in the current push, so that only affected services are built and deployed.
- **GitOps_Branch**: The `gitops` branch of the repository, which is the target branch for all CI/CD pipeline triggers and contains the Helm chart values tracked by ArgoCD.
- **ArgoCD**: The GitOps continuous delivery tool that watches `src/{service}/chart/` paths on the `gitops` branch and synchronises Kubernetes deployments when `values.yaml` changes.
- **GitHub_Secrets**: Repository-level secrets (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_ACCOUNT_ID`) used by the CI_CD_Pipeline to authenticate with AWS services.
- **Gitbot_Commit**: An automated Git commit made by the CI_CD_Pipeline to persist updated `values.yaml` files back to the `gitops` branch.

---

## Requirements

### Requirement 1: Trigger on Source Code Changes

**User Story:** As a developer, I want the CI/CD pipeline to trigger automatically when I push source code changes to the `gitops` branch, so that deployments happen without manual intervention.

#### Acceptance Criteria

1. WHEN a push event occurs on the `gitops` branch, THE CI_CD_Pipeline SHALL start execution.
2. WHEN a push event occurs on any branch other than `gitops`, THE CI_CD_Pipeline SHALL NOT execute.
3. WHEN the `workflow_dispatch` event is triggered manually, THE CI_CD_Pipeline SHALL execute for all five services (`cart`, `catalog`, `checkout`, `orders`, `ui`) regardless of which files changed.
4. WHEN the CI_CD_Pipeline is triggered, THE CI_CD_Pipeline SHALL NOT start any build job until the change-detection job has completed with a success status.

---

### Requirement 2: Per-Service Change Detection

**User Story:** As a developer, I want the pipeline to build only the services whose source code has changed, so that unchanged services are not rebuilt unnecessarily.

#### Acceptance Criteria

1. WHEN files under `src/cart/` are modified in a push, THE CI_CD_Pipeline SHALL mark the `cart` service as changed.
2. WHEN files under `src/catalog/` are modified in a push, THE CI_CD_Pipeline SHALL mark the `catalog` service as changed.
3. WHEN files under `src/checkout/` are modified in a push, THE CI_CD_Pipeline SHALL mark the `checkout` service as changed.
4. WHEN files under `src/orders/` are modified in a push, THE CI_CD_Pipeline SHALL mark the `orders` service as changed.
5. WHEN files under `src/ui/` are modified in a push, THE CI_CD_Pipeline SHALL mark the `ui` service as changed.
6. WHEN a push modifies files exclusively outside `src/cart/`, `src/catalog/`, `src/checkout/`, `src/orders/`, and `src/ui/`, THE CI_CD_Pipeline SHALL mark no service as changed and SHALL skip all build jobs.
7. WHEN multiple services are changed in a single push, THE CI_CD_Pipeline SHALL build each changed service independently and in parallel.
8. THE CI_CD_Pipeline SHALL expose per-service change flags as boolean job outputs (`true` if the service changed, `false` if unchanged) so that downstream build jobs can consume them as conditions.
9. WHEN computing change detection, THE CI_CD_Pipeline SHALL diff against the immediate parent commit (`HEAD~1`). IF the parent commit is unavailable (e.g., shallow clone or initial commit), THEN THE CI_CD_Pipeline SHALL mark all five services as changed and build all of them.

---

### Requirement 3: AWS Authentication

**User Story:** As a platform engineer, I want the pipeline to authenticate with AWS using repository secrets, so that it can push images to ECR and is never exposed to hard-coded credentials.

#### Acceptance Criteria

1. WHEN a build job starts, THE CI_CD_Pipeline SHALL authenticate with AWS using the `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, and `AWS_ACCOUNT_ID` values stored in GitHub_Secrets.
2. IF any required GitHub_Secret (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_ACCOUNT_ID`) is absent, THEN THE CI_CD_Pipeline SHALL fail with an error message identifying the missing secret.
3. THE CI_CD_Pipeline SHALL use the `aws-actions/configure-aws-credentials` action, pinned to an explicit SHA-tagged version, for AWS authentication.
4. WHEN AWS authentication completes, THE CI_CD_Pipeline SHALL verify the authenticated identity by calling the AWS STS `GetCallerIdentity` endpoint and confirming a non-empty `Account` value is returned.
5. THE CI_CD_Pipeline SHALL NOT log or echo the value of any GitHub_Secret in any step output.

---

### Requirement 4: ECR Repository Provisioning

**User Story:** As a developer, I want the pipeline to ensure the ECR repository exists before pushing an image, so that the first push to a new service succeeds without manual pre-creation steps.

#### Acceptance Criteria

1. WHEN a build job runs for a service, THE CI_CD_Pipeline SHALL verify whether the ECR_Repository named `retail-store-{service}` exists in the AWS region configured in the pipeline environment.
2. IF the ECR_Repository does not exist, THEN THE CI_CD_Pipeline SHALL create it before attempting the image push.
3. IF the ECR_Repository already exists, THEN THE CI_CD_Pipeline SHALL proceed without attempting to create it again.
4. WHEN a provisioning check or creation is performed, THE CI_CD_Pipeline SHALL produce an identical pipeline state regardless of whether the repository pre-existed (idempotent behaviour).
5. IF the ECR_Repository creation fails, THEN THE CI_CD_Pipeline SHALL halt the build job and surface an error identifying the repository name and the failure reason before any push is attempted.

---

### Requirement 5: Docker Image Build and ECR Push

**User Story:** As a developer, I want the pipeline to build a Docker image from the service's source code and push it to ECR, so that the latest code is always available as a container image.

#### Acceptance Criteria

1. WHEN a service is marked as changed, THE CI_CD_Pipeline SHALL check out the repository code on the `gitops` branch before building.
2. WHEN building a Docker image for a service, THE CI_CD_Pipeline SHALL invoke the Docker build using the `Dockerfile` at `src/{service}/Dockerfile` with the build context set to `src/{service}/`.
3. WHEN building a Docker image, THE CI_CD_Pipeline SHALL tag the image as `{AWS_ACCOUNT_ID}.dkr.ecr.{AWS_REGION}.amazonaws.com/retail-store-{service}:{SHORT_SHA}`, where `SHORT_SHA` is the first 7 characters of `github.sha` (the SHA of the commit that triggered the workflow run).
4. WHEN building a Docker image, THE CI_CD_Pipeline SHALL also tag the image as `{AWS_ACCOUNT_ID}.dkr.ecr.{AWS_REGION}.amazonaws.com/retail-store-{service}:latest`.
5. WHEN the Docker image is built successfully, THE CI_CD_Pipeline SHALL push both the `SHORT_SHA` tag and the `latest` tag to the ECR_Repository.
6. IF the Docker build step fails, THEN THE CI_CD_Pipeline SHALL fail the job and SHALL NOT attempt to push any image.
7. IF the ECR push step fails, THEN THE CI_CD_Pipeline SHALL fail the job and SHALL NOT proceed to the Helm chart update step.
8. WHEN a build job is about to push an image, THE CI_CD_Pipeline SHALL authenticate to ECR using the `aws-actions/amazon-ecr-login` action before any push is attempted.
9. IF the ECR_Repository for the service does not exist at build time, THEN THE CI_CD_Pipeline SHALL fail the build job with an error identifying the missing repository before attempting any build or push.

---

### Requirement 6: Helm Chart Image Tag Update

**User Story:** As a platform engineer, I want the pipeline to update the `image.tag` field in the service's `values.yaml` after a successful image push, so that ArgoCD detects the change and redeploys only the updated service.

#### Acceptance Criteria

1. WHEN a Docker image is successfully pushed to ECR, THE CI_CD_Pipeline SHALL update the `image.tag` field in `src/{service}/chart/values.yaml` to the `SHORT_SHA` value used during the build.
2. WHEN updating `values.yaml`, THE CI_CD_Pipeline SHALL update the `image.repository` field to `{AWS_ACCOUNT_ID}.dkr.ecr.{AWS_REGION}.amazonaws.com/retail-store-{service}`.
3. WHEN updating `values.yaml`, THE CI_CD_Pipeline SHALL preserve all other fields, YAML comments, and blank lines in the file without modification.
4. WHEN updating `values.yaml`, THE CI_CD_Pipeline SHALL modify only the top-level `image.tag` and `image.repository` keys; all sub-chart image fields (e.g., keys nested under `dynamodb.image` or `mysql.image`) SHALL remain unchanged.
5. WHEN the `values.yaml` update is complete, THE CI_CD_Pipeline SHALL stage and commit the file with the message `ci: update {service} image tag to {SHORT_SHA} [skip ci]`, which implicitly prevents a recursive pipeline trigger via the `[skip ci]` token.
6. WHEN committing the updated `values.yaml`, THE CI_CD_Pipeline SHALL push the Gitbot_Commit to the `gitops` branch using a Git identity with name `GitHub Actions` and email `actions@github.com`.
7. IF the push of the Gitbot_Commit is rejected (e.g., non-fast-forward due to a concurrent parallel job), THEN THE CI_CD_Pipeline SHALL perform a `git pull --rebase` and retry the push once; if the retry also fails, the job SHALL fail with an error.
8. IF multiple services are updated in a single workflow run, THE CI_CD_Pipeline SHALL commit and push each service's `values.yaml` change separately after each service's build job completes.

---

### Requirement 7: Job Isolation and Parallel Execution

**User Story:** As a platform engineer, I want each service's build job to run independently, so that a failure in one service does not block deployment of other changed services.

#### Acceptance Criteria

1. THE CI_CD_Pipeline SHALL define a separate build job for each of the five services (`cart`, `catalog`, `checkout`, `orders`, `ui`), with each job nameable and independently addressable in the workflow.
2. WHEN multiple services are changed, THE CI_CD_Pipeline SHALL start their build jobs concurrently (within the same workflow run, without sequential ordering between them) rather than sequentially.
3. WHEN a build job for one service fails, THE CI_CD_Pipeline SHALL continue executing build jobs for other services and report the overall workflow as failed only after all service jobs complete.
4. WHEN a service is not marked as changed, THE CI_CD_Pipeline SHALL skip that service's build job with a neutral (non-failure) exit status.

---

### Requirement 8: Pipeline Observability

**User Story:** As a developer, I want the pipeline to provide clear status information at each stage, so that I can diagnose failures quickly.

#### Acceptance Criteria

1. WHEN a build job begins for a service, THE CI_CD_Pipeline SHALL write to the GitHub Actions job log the service name, triggering commit SHA, and the full target ECR image URI (including the `SHORT_SHA` tag).
2. WHEN a build job completes successfully, THE CI_CD_Pipeline SHALL write to the GitHub Actions job log the pushed image URI including the `SHORT_SHA` tag.
3. WHEN a build job fails, THE CI_CD_Pipeline SHALL write to the GitHub Actions job summary the name of the failing step and its exit code; IF the exit code is unavailable, the step name alone SHALL be written.
4. WHEN the `values.yaml` update commit is pushed, THE CI_CD_Pipeline SHALL write to the GitHub Actions job log the updated file path and the new `image.tag` value.
5. IF the `values.yaml` update commit or push fails, THEN THE CI_CD_Pipeline SHALL write to the GitHub Actions job log an error message identifying the file path, the intended `image.tag` value, and the failure reason.

---

### Requirement 9: Workflow Security

**User Story:** As a security-conscious engineer, I want the pipeline to operate with least-privilege permissions and protect the repository from unauthorised modifications, so that the CI/CD system does not become an attack vector.

#### Acceptance Criteria

1. THE CI_CD_Pipeline SHALL grant `permissions: contents: write` only to the job steps that commit and push `values.yaml` changes; all other job steps SHALL be granted `permissions: contents: read` or no contents permission.
2. IF a job step is granted `contents: write` permission but does not perform a Git commit or push operation, THEN THE CI_CD_Pipeline SHALL be considered non-compliant with this requirement.
3. THE CI_CD_Pipeline SHALL pin each third-party GitHub Action (including `actions/checkout`, `aws-actions/configure-aws-credentials`, and `aws-actions/amazon-ecr-login`) to a full 40-character commit SHA rather than a mutable version tag or branch name.
4. THE CI_CD_Pipeline SHALL store all AWS credentials exclusively in GitHub_Secrets and SHALL NOT define them as plaintext environment variables or workflow inputs in the workflow file.
5. WHEN a new ECR_Repository is created by the pipeline, THE CI_CD_Pipeline SHALL enable image scanning on push for that repository so that vulnerability scans run automatically on every pushed image.
