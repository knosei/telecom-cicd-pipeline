# Telecom CI/CD Pipeline on AWS

> End-to-end software delivery for a containerised telecom billing API, with automated quality gates, controlled production releases, rollback and operational monitoring.

![AWS](https://img.shields.io/badge/AWS-Cloud-232F3E?logo=amazonwebservices&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-Quality%20Gates-4E9BCD?logo=sonarqube&logoColor=white)
![CodeDeploy](https://img.shields.io/badge/AWS-CodeDeploy-FF9900)
![CloudWatch](https://img.shields.io/badge/AWS-CloudWatch-FF4F8B)

## Table of contents

- [Project overview](#project-overview)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Application and local development](#application-and-local-development)
- [Infrastructure setup](#infrastructure-setup)
- [CI/CD workflow](#cicd-workflow)
- [Security and quality controls](#security-and-quality-controls)
- [Deployment and rollback](#deployment-and-rollback)
- [Monitoring and alerting](#monitoring-and-alerting)
- [Validation and results](#validation-and-results)
- [Troubleshooting and lessons learned](#troubleshooting-and-lessons-learned)
- [Cost management](#cost-management)
- [Future improvements](#future-improvements)

## Project overview

This project simulates the software delivery lifecycle of a telecommunications company operating a customer-facing billing service. It was designed to address the risks of manual releases: inconsistent installations, configuration errors, exposed credentials, service disruption and slow recovery from failed deployments.

The solution automates the journey from a Git commit to a validated deployment on AWS. Jenkins orchestrates the pipeline, Docker packages the application, Amazon ECR stores versioned images, and AWS CodeDeploy manages deployments to EC2 instances behind Application Load Balancers (ALBs). CloudWatch, EventBridge and SNS provide monitoring and incident notifications.

This is an independent, hands-on portfolio project inspired by telecom operations, not a deployment into a live telecommunications company's infrastructure.

### Engineering objectives

| Objective              | Design or acceptance criterion                                                          |
| ---------------------- | --------------------------------------------------------------------------------------- |
| Repeatable delivery    | Automated build, test, packaging and deployment                                         |
| Release speed          | Target deployment duration under 10 minutes, excluding human approval                   |
| Software quality       | Unit tests, coverage reporting and enforced SonarQube quality gate                      |
| Environment separation | Development branch deploys to staging; main branch deploys to production                |
| Availability           | Rolling deployment with load balancer health checks                                     |
| Recovery               | Automatic rollback to the previous working revision; target recovery within 180 seconds |
| Security               | Secret scanning, centralised secrets, IAM roles and restricted network access           |
| Observability          | CPU, error rate, deployment alarms, email notifications and operational dashboard       |

The timing objectives are design targets, not guaranteed service-level commitments. See [validation and results](#validation-and-results) for the evidence and remaining measurements to document.

## Architecture

![Logical AWS architecture for the Telecom CI/CD pipeline](public/Telecomcicdarchitecture.png)

_Figure 1 — Logical architecture of the full project, including the staging environment used during validation._

> [!NOTE]
> The architecture illustration is conceptual: its CIDR blocks, subnet placements and service icons are illustrative, not a verified inventory of the deployed network. The repository is `telecom-cicd-pipeline`. The active deployment branches are `dev` and `main`; staging is an environment, not a required deployment branch. Jenkins is one logical CI service, not two controllers. Regional services such as S3, ECR and CodeDeploy are not hosted inside the application's subnets. The authoritative deployment and monitoring flows are described below. Staging compute was decommissioned after testing to reduce costs.

### Architecture flow

```mermaid
flowchart LR
    D[Developer] --> G[GitHub]
    G -->|Webhook| J[Jenkins on EC2]
    J -->|Analysis and quality gate| Q[SonarQube on EC2]
    J -->|Push versioned image| E[Amazon ECR]
    J -->|Upload deployment bundle| S[Amazon S3]
    J -->|Create deployment| C[AWS CodeDeploy]
    S -->|Revision| C
    C -->|dev| ST[Staging ASG]
    C -->|main after approval| PR[Production ASG]
    E -->|Image pull| ST
    E -->|Image pull| PR
    U[Application clients] --> L[Production ALB :80]
    L -->|HTTP :5000| PR
    C -->|Failed validation| R[Rollback to previous revision]
    R --> PR
```

The CI system is separate from the application runtime. Jenkins publishes two related artifacts: the container image in ECR and the deployment bundle in S3. CodeDeploy uses the bundle to execute lifecycle hooks on the application hosts. These hooks install the corresponding image and validate the running application.

The runtime uses an Auto Scaling Group (ASG) to maintain EC2 capacity and an ALB to distribute incoming HTTP requests to healthy instances. The deployment workflow is branch-aware and incorporates a production approval gate. Deployment failures can trigger CodeDeploy's native rollback without requiring an engineer to manually reinstall the previous image.

## Technology stack

| Layer                      | Technologies                                                   |
| -------------------------- | -------------------------------------------------------------- |
| Source control             | Git, GitHub, webhooks                                          |
| CI orchestration           | Jenkins, Declarative Pipeline, shell scripting                 |
| Application                | Python, Flask                                                  |
| Automated tests            | Pytest, pytest-cov, JUnit XML                                  |
| Code quality               | SonarQube, SonarScanner                                        |
| Secret detection           | TruffleHog                                                     |
| Containerisation           | Docker                                                         |
| Artifact storage           | Amazon ECR, Amazon S3                                          |
| Deployment                 | AWS CodeDeploy, AppSpec, lifecycle hooks                       |
| Infrastructure             | EC2, Auto Scaling, VPC, security groups, ALB                   |
| Identity and configuration | IAM roles, AWS Secrets Manager                                 |
| Observability              | CloudWatch metrics, Logs, alarms, dashboards, EventBridge, SNS |

## Repository structure

Key files and directories used in the project (the `docs/images` directory is the proposed documentation layout):

```text
telecom-cicd-pipeline/
├── app/
│   └── main.py                     # Flask application
├── tests/
│   └── test_main.py                # API unit tests
├── scripts/
│   ├── before_install.sh          # Pre-deployment preparation
│   ├── after_install.sh           # Image retrieval and container startup
│   └── validate_service.sh         # Deployment health validation
├── docs/
│   └── images/                    # Architecture and screenshot evidence
├── appspec.yml                     # CodeDeploy lifecycle configuration
├── Dockerfile                      # Container build instructions
├── Jenkinsfile                     # Declarative CI/CD pipeline
├── requirements.txt                # Python dependencies
├── sonar-project.properties        # SonarQube analysis configuration
└── README.md
```

Jenkins generates `deployment.env`, `deployment-bundle.zip`, `coverage.xml` and `test-results.xml` during execution. Generated artifacts and local credentials should not be committed to the repository.

## Application and local development

The workload is a lightweight Flask API representing a telecom billing service. It provides a reproducible application for testing the infrastructure and release process rather than a complete billing platform.

| Method | Endpoint        | Purpose                                        |
| ------ | --------------- | ---------------------------------------------- |
| GET    | `/`             | Application entry point                        |
| GET    | `/health`       | Health checks and smoke tests                  |
| GET    | `/billing/<id>` | Sample customer billing information            |
| GET    | `/version`      | Release identification and rollback validation |

### Prerequisites

- Git, Python 3, pip and Docker.
- An AWS account and AWS CLI access for cloud deployment.
- Jenkins and SonarQube for the full pipeline; neither is necessary for local application testing.

### Clone and test

```bash
git clone https://github.com/knosei/telecom-cicd-pipeline.git
cd telecom-cicd-pipeline
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt pytest pytest-cov
python -m pytest tests/ -v --cov=app --cov-report=term-missing --cov-report=xml:coverage.xml
```

On Windows PowerShell, activate the environment with `.\.venv\Scripts\Activate.ps1` instead.

### Run locally with Docker

```bash
docker build -t telecom-cicd-pipeline:local .
docker run --rm -p 5000:5000 telecom-cicd-pipeline:local
```

If the application requires runtime configuration, provide a local, untracked environment file using `--env-file` and dummy development values. Never use live customer credentials for local tests.

In another terminal:

```bash
curl -i http://localhost:5000/health
curl -i http://localhost:5000/version
curl -i http://localhost:5000/billing/12345
```

Example health response:

```json
{ "status": "healthy" }
```

The health endpoint should return HTTP 200 when the service is running correctly. The version endpoint identifies the deployed release and makes rollback verification more meaningful than a health check alone.

## Infrastructure setup

The AWS resources were provisioned in `us-east-1`. The following table records the main resource names used during implementation; recreate them or update the Jenkinsfile to match your own environment.

| Resource                    | Name or configuration                    |
| --------------------------- | ---------------------------------------- |
| ECR repository              | `telecom-cicd-pipeline`                  |
| S3 artifact bucket          | `telecom-cicd-codedeploy-artifacts-2026` |
| CodeDeploy application      | `telecom-cicd-application`               |
| Staging deployment group    | `telecom-cicd-staging-group`             |
| Production deployment group | `telecom-cicd-deployment-group`          |
| Production ASG              | `telecom-cicd-asg`                       |
| Production ALB              | `telecom-cicd-alb`                       |
| Production target group     | `telecom-cicd-targets`                   |
| Secrets Manager secret      | `telecom-cicd/app`                       |
| SNS topic                   | `telecom-cicd-alerts`                    |

### 1. CI infrastructure

Provision EC2 hosts for Jenkins and SonarQube. Install the Java runtime appropriate for each service, Git, Docker, AWS CLI, Python, TruffleHog and ZIP utilities where needed. Configure Jenkins with the Pipeline, Git/GitHub and SonarQube integration plugins, a SonarScanner tool named `SonarScanner`, and a SonarQube server configuration named `SonarQube`.

Configure the SonarQube token through Jenkins credentials and register the SonarQube quality-gate webhook to Jenkins. Configure GitHub webhook delivery to the Jenkins GitHub endpoint. Use TLS and restrict access to administrative interfaces in a production-grade setup.

> **Screenshot to add:** Jenkins configuration or pipeline job view, showing the repository and webhook integration without revealing tokens.

<!-- ![Jenkins configuration](docs/images/jenkins-configuration.png) -->

### 2. Application infrastructure

Provision the VPC, subnets, security groups, launch template and EC2 Auto Scaling Groups. Application instances require Docker, the CodeDeploy agent, and an IAM instance profile with access to their deployment artifacts and authorised runtime secrets.

Create the ALBs and target groups for each environment. The production listener accepts HTTP on port 80 and forwards traffic to the application host port 5000. Configure `/health` as the target group health check path.

| Traffic flow              | Protocol / port          | Intended access                                                              |
| ------------------------- | ------------------------ | ---------------------------------------------------------------------------- |
| Clients to production ALB | HTTP / 80                | Public application access in the lab                                         |
| ALB to application EC2    | HTTP / 5000              | Source restricted to the ALB security group                                  |
| Jenkins to SonarQube      | TCP / 9000               | Source restricted to Jenkins                                                 |
| Administrative access     | SSH / 22; Jenkins / 8080 | Restricted to authorised sources; webhook connectivity separately configured |

Application hosts must be able to reach ECR, S3, Secrets Manager and CodeDeploy through appropriate outbound networking. A private-subnet implementation would require suitable NAT or VPC endpoints and routing; verify against the actual network before reproducing the architecture.

> **Screenshot to add:** production target group showing healthy EC2 targets.

<!-- ![Healthy production targets](docs/images/alb-healthy-targets.png) -->

### 3. Artifact and deployment services

Create the ECR repository and S3 artifact bucket, then configure the CodeDeploy application for the EC2/On-Premises compute platform. Create separate deployment groups linked to the staging and production ASGs and their target groups. Enable deployment-failure automatic rollback.

Configure the Jenkinsfile with the correct region, repository, bucket, deployment groups and current ALB URLs. S3 bucket names must be globally unique; do not assume the original project's bucket name is available to another account.

### 4. Pipeline configuration

Create a Jenkins Pipeline job using **Pipeline script from SCM** with the repository URL and `Jenkinsfile` as the script path. Configure `*/dev` for staging and `*/main` for production, using separate jobs or updating the selected branch in the lab. A webhook triggers eligible configured jobs; the branch guard determines which deployment path is allowed.

## CI/CD workflow

### Branch strategy

| Branch | CI checks | Deployment                         | Approval        |
| ------ | --------- | ---------------------------------- | --------------- |
| `dev`  | Automated | Staging, followed by smoke test    | Not required    |
| `main` | Automated | Production, followed by smoke test | Manual approval |

The checkout stage normalises Git branch references and verifies the checked-out commit against the selected remote branch. Unsupported branches fail closed. Concurrent builds are disabled for the configured Jenkins job to reduce the risk of overlapping deployments.

### Pipeline stages

|   # | Stage                         | Function                                                                |
| --: | ----------------------------- | ----------------------------------------------------------------------- |
|   1 | Checkout                      | Retrieve source and resolve the deployment branch                       |
|   2 | Secret Scanning               | Run TruffleHog with failure on findings                                 |
|   3 | Verify Application Secrets    | Verify authorised Secrets Manager access without printing secret values |
|   4 | Build                         | Create the Python virtual environment and install dependencies          |
|   5 | Unit Test                     | Run Pytest, produce coverage and JUnit XML, archive test evidence       |
|   6 | SonarQube Scan                | Analyse code and import the coverage report                             |
|   7 | SonarQube Quality Gate        | Block releases that fail the configured gate                            |
|   8 | Docker Build & Push           | Build and publish a versioned image to ECR                              |
|   9 | Prepare CodeDeploy Bundle     | Package AppSpec, scripts and image reference; upload to S3              |
|  10 | Deploy to Staging             | Start and monitor a CodeDeploy deployment for `dev`                     |
|  11 | Smoke Test (Staging)          | Validate the staging ALB health endpoint                                |
|  12 | Approve Production Deployment | Pause the `main` workflow for human approval                            |
|  13 | Deploy to Production          | Deploy to production, track the revision and handle failures            |
|  14 | Smoke Test (Production)       | Validate the externally reachable production health endpoint            |

Stages 10–11 and stages 12–14 are conditional paths, not a single sequential promotion within the same build. The production job currently rebuilds the image after the merge to `main`; promoting the exact staging-tested digest is a future improvement.

> **Screenshot to add:** successful staging pipeline (historical screenshot) and a production pipeline showing the manual approval and completed deployment.

<!-- ![Successful staging pipeline](docs/images/jenkins-staging-success.png) -->
<!-- ![Production approval](docs/images/jenkins-production-approval.png) -->
<!-- ![Successful production pipeline](docs/images/jenkins-production-success.png) -->

### Image versioning and deployment artifacts

Images are tagged with the Jenkins build number rather than relying on `latest`. Example tags from project builds include `23`, `24` and `27`.

```text
<account-id>.dkr.ecr.us-east-1.amazonaws.com/telecom-cicd-pipeline:<build-number>
```

Jenkins generates a deployment bundle with the following contents:

```text
deployment-bundle.zip
├── appspec.yml
├── deployment.env
└── scripts/
    ├── before_install.sh
    ├── after_install.sh
    └── validate_service.sh
```

The environment file contains the image URI and tag, not application secret values. Each revision is uploaded under `revisions/<branch>/<build-number>/deployment-bundle.zip` in S3. Keeping the previous bundle and its ECR image makes recovery reproducible.

> **Screenshot to add:** versioned ECR images and S3 deployment revision prefixes.

<!-- ![ECR versioned images](docs/images/ecr-images.png) -->
<!-- ![S3 deployment artifacts](docs/images/s3-revisions.png) -->

## Security and quality controls

### Testing and static analysis

Pytest covers the home, health, billing and version endpoints. Jenkins publishes JUnit results and coverage XML, and SonarQube imports the coverage report during its analysis. The configured quality gate is intended to enforce the following conditions:

| Quality metric             |       Target |
| -------------------------- | -----------: |
| Coverage                   | At least 80% |
| Duplicated lines           |   At most 3% |
| Security hotspots reviewed |         100% |
| Issues                     |            0 |

SonarQube blocks subsequent pipeline stages if the gate fails. Coverage must be generated fresh for each build: delete stale reports and use `--cov=app` for the actual package. A passing unit test suite alone does not prove that coverage data is valid.

> **Screenshot to add:** Pytest results with coverage, plus the SonarQube quality gate marked Passed.

<!-- ![Pytest test and coverage results](docs/images/pytest-coverage.png) -->
<!-- ![SonarQube quality gate](docs/images/sonarqube-dashboard.png) -->

### Identity and secrets

TruffleHog scans the Git repository for exposed secrets. Application configuration is managed in Secrets Manager (`telecom-cicd/app`), with keys including `DB_USERNAME`, `DB_PASSWORD` and `BILLING_API_KEY`. The pipeline verifies the secret resource is accessible; runtime secret retrieval should use an authorised application role. Never include actual secret values in deployment bundles, image layers, screenshots or console logs.

| Role                      | Intended responsibilities                                                                    |
| ------------------------- | -------------------------------------------------------------------------------------------- |
| Jenkins EC2 instance role | ECR publishing, S3 bundle upload, CodeDeploy API calls and authorised secret metadata access |
| Application EC2 role      | Pull ECR images, read deployment revisions and retrieve authorised runtime secrets           |
| CodeDeploy service role   | Coordinate EC2, ASG and ALB deployment operations                                            |

IAM roles provide temporary credentials for AWS service calls. The security objective is least privilege; policies should be scoped to the specific resources and actions required. This does not represent a formal IAM security audit.

## Deployment and rollback

### Deployment strategy

The application uses in-place rolling deployments on EC2 through AWS CodeDeploy. With the `OneAtATime` configuration and functioning load balancer integration, instances can be taken out of traffic, updated, validated and returned to service progressively. This reduces disruption when the remaining healthy capacity is sufficient.

| Lifecycle hook    | Responsibility                                              |
| ----------------- | ----------------------------------------------------------- |
| `BeforeInstall`   | Prepare the host for the incoming release                   |
| `AfterInstall`    | Retrieve the specified Docker image and start the container |
| `ValidateService` | Verify application health and reject an invalid release     |

CodeDeploy manages additional lifecycle events, including load balancer traffic transitions. After a successful deployment, Jenkins makes a separate HTTP smoke test against the ALB `/health` endpoint to validate the external request path.

### Production release procedure

1. Submit application changes to `dev` and validate the staging deployment when staging is available.
2. Review and merge changes into `main`.
3. Trigger the production pipeline and confirm all CI checks pass.
4. Review the release and approve the production deployment in Jenkins.
5. Inspect CodeDeploy lifecycle events and ensure the deployment succeeds.
6. Confirm both production instances run the expected image and the ALB returns HTTP 200.

```bash
curl -i "http://<production-alb-dns>/health"
curl -i "http://<production-alb-dns>/version"
```

> **Screenshot to add:** successful CodeDeploy lifecycle events and production health/version responses.

<!-- ![Successful CodeDeploy deployment](docs/images/codedeploy-production-success.png) -->
<!-- ![Production health and version verification](docs/images/production-health-version.png) -->

### Automated rollback mechanism

Before starting a production rollout, Jenkins obtains the last successful CodeDeploy revision as the recovery point. If the new deployment fails, CodeDeploy's native automatic rollback is the primary recovery mechanism. Jenkins checks the deployment and rollback IDs and can initiate a guarded fallback using the previous revision when no native rollback is present and no conflicting deployment is active.

```mermaid
flowchart TD
    A[Capture last successful revision] --> B[Start production deployment]
    B --> C{CodeDeploy outcome}
    C -->|Succeeded| D[Record successful revision]
    D --> E[External ALB smoke test]
    C -->|Failed or stopped| F{Native rollback created?}
    C -->|Still active after timeout| G[Fail monitoring step; do not start competing deployment]
    F -->|Yes| H[Monitor native rollback]
    F -->|No| I{Known-good revision and no active deployment?}
    I -->|Yes| J[Start guarded fallback deployment]
    I -->|No| K[Fail and investigate]
    H --> L[Report original release as failed]
    J --> L
```

The successful production revision and image tag are tracked in S3 under `rollback/last-successful-revision.txt` and `rollback/last-successful-image.txt`. The CodeDeploy deployment group also records the last successful deployment.

> [!IMPORTANT]
> A Jenkins timeout is not proof that an AWS deployment has failed. Check CodeDeploy's status before retrying or attempting recovery. The external production smoke test is separate from the CodeDeploy rollback handling in the available Jenkinsfile; a successful CodeDeploy deployment followed by a failed external smoke test does not automatically trigger rollback through that logic alone.

### Controlled rollback experiment

The recovery objective was to deliberately deploy a rejected release and restore the previous working version within three minutes.

The experiment was designed to pass CI checks, publish a new image and fail only during CodeDeploy's `ValidateService` hook. The known-good release was identified as version `1.1.0`, and the test release as `1.2.0`. An intentional non-zero exit in the validation script caused CodeDeploy to reject the release after installation.

Verification steps:

1. Establish a healthy baseline and record the previous image tag and S3 revision.
2. Run the intentionally failing release through the production pipeline.
3. Verify the failed lifecycle event and the automatically created rollback deployment.
4. Confirm the rollback succeeds and the original Jenkins release reports failure.
5. Check `/health`, `/version`, both running containers and the ALB target health.
6. Calculate recovery duration and compare it with the 180-second objective.
7. Revert the intentional fault in Git; CodeDeploy rollback does not change repository history.

**Recovery measurement:** use the rollback completion timestamp minus the original deployment failure completion timestamp. For a stricter measurement, use the first failed lifecycle event as the start. Record which definition is used and verify both instances are healthy. Sampled HTTP checks help assess disruption but do not prove absolute zero downtime.

The test was completed during the project. The exact measured recovery time and deployment IDs should be added from the AWS history before claiming the three-minute objective was achieved.

> **Screenshot to add:** failed `ValidateService` event, successful rollback deployment, restored `/version` response and recovery timing evidence.

<!-- ![Intentional deployment validation failure](docs/images/rollback-failed-deployment.png) -->
<!-- ![Successful automatic rollback](docs/images/rollback-success.png) -->
<!-- ![Recovery verification](docs/images/rollback-restored-version.png) -->

## Monitoring and alerting

The monitoring layer tracks infrastructure utilisation, application health and deployment outcomes independently of Jenkins.

```mermaid
flowchart LR
    EC[EC2 ASG] -->|CPUUtilization| CW[CloudWatch metrics]
    LB[Production ALB] -->|Requests, 5xx, latency| CW
    CD[CodeDeploy] -->|State-change events| EB[EventBridge]
    EB --> LG[CloudWatch Logs]
    LG -->|Metric filters| CW
    CW --> A[CloudWatch alarms]
    A --> S[SNS topic]
    S --> M[Email notifications]
    CW --> DB[CloudWatch dashboard]
```

### CloudWatch alarms

| Alarm                             | Metric                                           | Condition | Evaluation                 |
| --------------------------------- | ------------------------------------------------ | --------- | -------------------------- |
| `telecom-prod-high-cpu`           | `AWS/EC2` CPUUtilization, ASG dimension, Maximum | > 80%     | 2 of 2 five-minute periods |
| `telecom-prod-high-error-rate`    | ALB metric math                                  | > 1%      | 2 of 2 one-minute periods  |
| `telecom-prod-deployment-failure` | `Telecom/CICD` FailedDeployments, Sum            | >= 1      | One minute                 |

The CPU alarm uses an ASG dimension instead of fixed instance IDs so that instance replacements do not require reconfiguring the alarm.

The application error-rate alarm calculates:

```text
IF(requests > 0, 100 * errors / requests, 0)
```

Here, `errors` is `HTTPCode_Target_5XX_Count` and `requests` is `RequestCount`, both using the Sum statistic over the same period and load balancer dimension. ALB-generated errors such as 502/503/504 are monitored separately on the dashboard; they are not part of this target-generated error-rate formula.

### Deployment event monitoring

The EventBridge rule `telecom-prod-deployment-events` matches production CodeDeploy deployment state changes and forwards them to `/aws/events/telecom-cicd-deployments` in CloudWatch Logs. Metric filters publish counts in the `Telecom/CICD` namespace:

| Event state | Custom metric           |
| ----------- | ----------------------- |
| `SUCCESS`   | `SuccessfulDeployments` |
| `FAILURE`   | `FailedDeployments`     |
| `STOP`      | `StoppedDeployments`    |

Only new events after the rule and filters were created are reflected in these metrics. EventBridge service event delivery is best-effort; the counters are operational indicators, not a guaranteed deduplicated audit ledger.

### SNS notifications

The standard SNS topic `telecom-cicd-alerts` connects all three alarms to a confirmed email subscription. Notifications are sent on alarm state transitions; an alarm that remains in ALARM does not necessarily send a new email for each individual failure. A separate direct EventBridge-to-SNS rule could provide per-event alerts if required.

> **Screenshot to add:** the three CloudWatch alarms and an SNS alert email. Redact the subscriber address and account information if appropriate.

<!-- ![CloudWatch alarms](docs/images/cloudwatch-alarms.png) -->
<!-- ![SNS email alert](docs/images/sns-email-alert.png) -->

### CloudWatch dashboard

The `Telecom-CICD-Production-Dashboard` aggregates the following widgets:

| Widget                     | Measurement                                       |
| -------------------------- | ------------------------------------------------- |
| Deployment frequency       | Successful + failed + stopped deployments per day |
| Deployment success rate    | Successful / completed deployments x 100          |
| Deployment outcomes        | Successful, failed and stopped counts             |
| Application response time  | Average and p95 `TargetResponseTime` in seconds   |
| Infrastructure utilisation | Average and maximum EC2 CPU                       |
| Application error rate     | Target-generated HTTP 5xx percentage              |
| Traffic and ALB errors     | Request count and ALB-generated 5xx errors        |
| Alarm status               | Current state of the three alarms                 |

No-deployment periods have no meaningful success percentage. Successful rollback operations are included as separate successful CodeDeploy operations. As a result, this dashboard measures operational deployment success rather than formal DORA change failure rate. `TargetResponseTime` measures latency to target response headers, not the client's complete end-to-end response time.

> **Screenshot to add:** CloudWatch dashboard with deployment metrics and real application traffic populated. If necessary, use two screenshots to keep all widget labels legible.

<!-- ![CloudWatch production dashboard](docs/images/cloudwatch-dashboard.png) -->

## Validation and results

The project was implemented and tested in a controlled AWS environment. The following table separates validated functionality from quantitative claims that require retained evidence.

| Validation item                   | Outcome / evidence                                                                                          |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Staging release                   | Successful Jenkins build #23, including ALB smoke test                                                      |
| Test coverage                     | 95% observed in an earlier three-test run; use the latest valid report for final coverage                   |
| Production branch guard           | Verified main branch selected production and skipped staging stages                                         |
| Production rollout                | Successful production deployment and healthy ALB targets verified during implementation                     |
| Automatic rollback                | Controlled rollback testing completed; attach failure and recovery records                                  |
| Recovery within 180 seconds       | Exact measured duration not recorded in this README; attach timestamp evidence                              |
| Deployment speed under 10 minutes | Target; earlier production monitoring exceeded 10 minutes, so do not claim achievement without final timing |
| Monitoring                        | Alarms, SNS, deployment metrics and dashboard configured and testing completed                              |

### Test matrix

| Scenario                                      | Expected behaviour                                           |
| --------------------------------------------- | ------------------------------------------------------------ |
| Unit test or quality gate fails               | Release blocked before artifact deployment                   |
| Development branch build                      | Staging path runs; production stages skipped                 |
| Production branch build                       | Approval required before deployment                          |
| Successful deployment                         | Healthy target instances and HTTP 200 smoke test             |
| Deployment validation fails                   | CodeDeploy rollback restores previous working revision       |
| Deployment still active after Jenkins timeout | No competing rollback started                                |
| High CPU / elevated application errors        | Corresponding CloudWatch alarm enters ALARM and SNS notifies |
| Failed production deployment                  | EventBridge event produces a failure metric and alarm        |

Use `set-alarm-state` to test notification wiring without generating real faults; use separately controlled load or HTTP 500 tests to validate the actual metric thresholds. A forced alarm state alone is not proof of threshold detection.

<!-- Add actual final measurements here after retrieving the evidence:
- Latest successful production build number:
- Successful deployment duration (excluding manual approval):
- Failed deployment ID:
- Rollback deployment ID:
- Rollback start/failure timestamp:
- Recovery completion timestamp:
- Measured recovery duration (seconds):
- Latest verified coverage (%):
-->

## Troubleshooting and lessons learned

| Issue                                       | Investigation and resolution                                                                                                                                            | Engineering lesson                                                        |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Branch conditions skipped deployment stages | Dynamic environment variables in the Declarative environment block overrode runtime values. Initialised branch and deployment state inside checkout instead.            | Fail closed on unknown branches and validate the actual commit.           |
| HTTP 502 from production ALB                | Checked the container port mapping, target group port and health endpoint. The application listens on host port 5000 rather than 80.                                    | Trace requests through listener, target group, host port and container.   |
| Recreated ALB endpoint                      | Verified public HTTP 200 and updated the production smoke-test URL after the load balancer was recreated.                                                               | Resource names can survive recreation while DNS identifiers change.       |
| Jenkins timed out during CodeDeploy         | AWS still reported `InProgress`. The pipeline withheld fallback rather than triggering a competing deployment. Reviewed lifecycle events and load balancer timing.      | Orchestrator timeouts are not the same as underlying deployment failure.  |
| Invalid coverage report                     | Pytest targeted `main` instead of `app`, and an older report could mask the failure. Corrected the coverage target and recommended removing stale files before testing. | Validate fresh quality evidence rather than relying on exit status alone. |
| Staging deployment returned `NO_INSTANCES`  | The staging ASG had been intentionally deleted to control costs. Used the production-only branch path after earlier staging validation.                                 | Environment lifecycle and pipeline configuration must remain aligned.     |
| Rollback safety                             | Used the last successful revision and checked active deployment status before fallback.                                                                                 | Recovery automation must avoid conflicting changes.                       |

## Cost management

The staging environment was successfully validated and subsequently decommissioned to reduce ongoing AWS costs. The Jenkinsfile retains its staging deployment path for future recreation. This was a deliberate lab cost decision; in a real delivery environment, a persistent or on-demand pre-production validation environment should be maintained.

Additional measures include 30-day retention for deployment logs, reusing native EC2 and ALB metrics, limiting custom metrics to deployment outcomes, and consolidating alarms through one SNS topic and dashboard.

When finished with the lab, review EC2 instances, ASGs, ALBs, EBS volumes, ECR images, S3 artifacts, CloudWatch resources, Secrets Manager secrets and other billable resources. Preserve the known-good image and revision until rollback testing and documentation are complete. Do not delete shared or production resources without verifying their dependencies.

## Future improvements

- Provision infrastructure and observability resources with Terraform and remote state.
- Promote immutable image digests between staging and production instead of rebuilding.
- Use HTTPS with ACM, restrict access to management services and strengthen network isolation.
- Add ECR vulnerability scanning, image signing and automated supply-chain policy checks.
- Evaluate blue/green or canary releases to improve release isolation and rollback speed.
- Extend rollback to external smoke-test failures and make revision tracking conditional on full validation.
- Separate environments into AWS accounts and improve Jenkins controller resilience.
- Add structured application logs, distributed tracing and synthetic availability checks.
- Measure DORA metrics with release-level identifiers and deduplicated deployment records.
- Store reproducible acceptance-test measurements and evidence alongside release metadata.

---

## Author

**Kevin Nana Osei-Kwaku**  
Cloud & DevOps Engineering Portfolio  
[GitHub](https://github.com/knosei) · [Project repository](https://github.com/knosei/telecom-cicd-pipeline)

_Built as an independent learning and portfolio project to demonstrate AWS infrastructure, CI/CD automation, secure releases, recovery and observability._
