# Automated CI/CD Pipeline for a Telecom Application on AWS

## Project Overview

This project demonstrates the design and implementation of a **fully automated CI/CD pipeline** for a telecom web application hosted on AWS. It is inspired by a real-world telecommunications use case similar to environments like **MTN Ghana**, where customer-facing systems such as billing portals, self-care apps, and service APIs must be deployed frequently with **minimal downtime**, **strong quality controls**, and **automatic rollback** on failure.

The pipeline automates the full software delivery lifecycle:

- source code checkout
- secret scanning
- dependency installation
- unit testing
- code quality analysis with SonarQube
- Docker image build and push to Amazon ECR
- rolling deployment with AWS CodeDeploy
- smoke testing
- production approval gate
- automatic rollback validation
- monitoring and alerting with CloudWatch and SNS

The application used in this project is a lightweight **Telecom Billing API** built with **Python/Flask**, containerised with Docker, and deployed to **EC2 instances in an Auto Scaling Group behind an Application Load Balancer**.

---

## Business Problem

Manual deployments in telecom environments introduce several operational risks:

- inconsistent releases across environments
- long downtime windows
- slow recovery from failed changes
- weak change control
- exposure of secrets during manual handling
- difficulty enforcing quality checks consistently

This project addresses those issues by implementing a pipeline that supports:

- **faster releases**
- **repeatable deployments**
- **automated testing and quality gates**
- **controlled production promotion**
- **automatic rollback**
- **centralised monitoring and alerting**

---

## Objectives

The core goals of this project were to:

1. Build a **working CI/CD pipeline** using Jenkins on AWS.
2. Deploy a telecom application through **staging and production workflows**.
3. Enforce **unit testing**, **coverage checks**, and **SonarQube quality gates**.
4. Store container images in **Amazon ECR**.
5. Use **AWS CodeDeploy** and an **Auto Scaling Group** for rolling deployments.
6. Implement **automatic rollback** on failed deployment validation.
7. Configure **CloudWatch alarms**, **SNS notifications**, and a **dashboard** for operational monitoring.
8. Document the full architecture and implementation as a portfolio-ready DevOps project.

---

## Solution Architecture

> **Insert Architecture Diagram Here**  
> Use the final architecture diagram image here.  
> It should follow the same **white background, icon-based AWS architecture style, arrows, and layout style** as the reference image provided.

```md
[Architecture Diagram Placeholder]

High-Level Flow
1. A developer pushes code to GitHub.
2. Jenkins is triggered through a webhook.
3. Jenkins performs:
   - checkout
   - secret scanning
   - build
   - unit tests
   - SonarQube scan
   - quality gate validation
4. Jenkins builds a Docker image and pushes it to Amazon ECR.
5. Jenkins prepares a CodeDeploy deployment bundle and uploads it to Amazon S3.
6. Depending on the branch:
   - dev branch deploys to staging
   - main branch deploys to production after manual approval
7. CodeDeploy performs a rolling deployment to EC2 instances in an Auto Scaling Group.
8. ALB health checks and validation hooks verify application health.
9. If deployment validation fails, CodeDeploy triggers automatic rollback.
10. CloudWatch, SNS, and dashboards provide observability and alerting.
Architecture Components
CI/CD and Source Control
- GitHub – source control and branch strategy
- GitHub Webhook – triggers Jenkins automatically
- Jenkins – orchestrates the CI/CD pipeline
- SonarQube – static code analysis and quality gates
- TruffleHog – secret scanning
- Docker – containerisation
- Amazon ECR – Docker image registry
Deployment and Runtime
- AWS CodeDeploy – rolling deployment orchestration
- Amazon EC2 – application hosts
- Auto Scaling Group – high availability and managed instance group
- Application Load Balancer (ALB) – traffic distribution and health checking
- Amazon S3 – deployment bundle storage
Security and Secrets
- AWS Secrets Manager – runtime secret storage
- IAM Roles – secure service-to-service access
Monitoring and Operations
- Amazon CloudWatch – metrics, alarms, dashboards
- Amazon SNS – email notifications for incidents
- EventBridge + CloudWatch Logs/metrics – deployment event monitoring
Project Features
- Jenkins declarative pipeline
- automated build/test/deploy workflow
- SonarQube quality gate enforcement
- TruffleHog secret scanning
- Docker image versioning using Jenkins build numbers
- Amazon ECR image publishing
- CodeDeploy rolling deployment
- production manual approval gate
- staging and production smoke tests
- automatic rollback on failed deployment validation
- CloudWatch operational monitoring
- SNS alert notifications
- CloudWatch dashboard for deployment and application visibility
Tech Stack
Category	Tools / Services
Programming Language	Python
Framework	Flask
Testing	Pytest, pytest-cov
CI/CD	Jenkins
Code Quality	SonarQube
Secret Scanning	TruffleHog
Containerisation	Docker
Container Registry	Amazon ECR
Deployment	AWS CodeDeploy
Compute	Amazon EC2
Load Balancing	Application Load Balancer
Scaling	Auto Scaling Group
Secrets Management	AWS Secrets Manager
Monitoring	Amazon CloudWatch
Alerting	Amazon SNS
Source Control	GitHub


Repository Structure
.
├── app/
│   ├── __init__.py
│   └── main.py
├── tests/
│   └── test_main.py
├── scripts/
│   ├── before_install.sh
│   ├── after_install.sh
│   └── validate_service.sh
├── appspec.yml
├── Dockerfile
├── Jenkinsfile
├── requirements.txt
├── sonar-project.properties
└── README.md

deployment.env is generated dynamically by Jenkins during deployment bundle creation and is not intended to be committed to source control.

Application Overview
The sample application is a simple Telecom Billing API with endpoints such as:
- / – basic application route
- /health – health endpoint used by ALB and smoke tests
- /billing/<id> – sample telecom billing route
- /version – version endpoint used to confirm successful deployments
Example response from /health
{"status":"healthy"}

Example response from /version
{
  "application": "Telecom Billing API",
  "version": "1.1.0",
  "release": "Production CI/CD validation"
}

Branch Strategy
This project follows a multi-branch workflow aligned with controlled software promotion.
Branch	Purpose
dev	Active development and staging deployment
staging	Reserved branch for environment separation if needed
main	Production-ready code


Deployment Behaviour
- Push to dev
  - runs CI checks
  - builds Docker image
  - pushes image to ECR
  - deploys to staging
  - runs staging smoke test
- Push or merge to main
  - runs CI checks
  - builds Docker image
  - pushes image to ECR
  - prepares production deployment bundle
  - pauses for manual approval
  - deploys to production
  - runs production smoke test
In the final cost-optimised state of the project, the staging infrastructure was removed after validation to reduce AWS charges.
The pipeline logic for staging remains in the Jenkinsfile and can be reused by recreating the staging environment.

CI/CD Pipeline Stages
The Jenkins pipeline includes the following stages:
1. Checkout
Pulls the latest code from GitHub and determines which branch is being built.
2. Secret Scanning
Runs TruffleHog to identify any exposed credentials or secrets in the repository.
3. Verify Application Secrets
Confirms Jenkins can access AWS Secrets Manager without exposing secret values in logs.
4. Build
Creates a Python virtual environment and installs all project dependencies.
5. Unit Test
Runs automated tests with pytest, generates:
- JUnit test results
- coverage report
6. SonarQube Scan
Scans the codebase for:
- bugs
- vulnerabilities
- code smells
- coverage results
7. SonarQube Quality Gate
Blocks the pipeline if quality gate requirements are not met.
8. Docker Build & Push
Builds the Docker image and pushes it to Amazon ECR using the Jenkins build number as the image tag.
9. Prepare CodeDeploy Bundle
Creates a deployment package containing:
- appspec.yml
- lifecycle hook scripts
- deployment environment file with the Docker image reference
10. Deploy to Staging
Runs only for the staging flow.
11. Smoke Test (Staging)
Calls the staging ALB /health endpoint and expects HTTP 200.
12. Approve Production Deployment
Manual gate before production deployment.
13. Deploy to Production
Triggers an AWS CodeDeploy deployment to the production Auto Scaling Group.
14. Smoke Test (Production)
Calls the production ALB /health endpoint and confirms successful deployment.
Jenkinsfile Logic Summary
The pipeline uses branch-aware logic:
- dev → staging deployment path
- main → production deployment path
- manual approval required before production deployment
- rollback protection prevents Jenkins from starting conflicting recovery deployments while CodeDeploy is still active
The production deployment stage also:
- retrieves the last successful deployment revision
- stores rollback context
- waits for CodeDeploy completion
- supports fallback behaviour if automatic rollback does not complete successfully
Deployment Strategy
Deployment Type
- In-place deployment
- Rolling deployment
- CodeDeploy with load balancer integration
Production Deployment Group
- Auto Scaling Group-backed
- integrated with production ALB target group
- automatic rollback enabled
CodeDeploy Hooks
The appspec.yml file references lifecycle hooks such as:
- BeforeInstall
- AfterInstall
- ValidateService
Hook Scripts
- before_install.sh – pre-deployment setup
- after_install.sh – pulls the new Docker image and starts the application
- validate_service.sh – verifies the application is healthy
Secrets Management
Secrets are stored in AWS Secrets Manager and are not hardcoded in the repository or Jenkinsfile.
Example secret types
- database credentials
- API keys
- application config values
Jenkins only verifies access to the secret store and avoids printing secret values to logs.
Quality and Security Controls
This project includes several controls to improve delivery confidence.
Secret Scanning
- TruffleHog scans the repository during each pipeline run.
Automated Testing
- Pytest validates application routes and behaviour.
- Coverage enforcement ensures minimum test quality.
SonarQube Quality Gate
- static code analysis
- minimum code quality threshold
- pipeline fails if the gate is not passed
Controlled Production Promotion
- manual approval before production deployment
Deployment Health Validation
- post-deployment validation using validate_service.sh
- ALB health checks
- smoke testing
Automatic Rollback Testing
A key objective of this project was to validate the following scenario:
Deliberately deploy a broken release and verify that the pipeline automatically reverts to the previous working version.

Rollback Test Approach
A controlled failure was introduced in validate_service.sh to intentionally fail the deployment after installation.

This ensured:
- the CI stages still passed
- Docker image was built and deployed
- CodeDeploy initiated the production rollout
- validation failed during deployment
- CodeDeploy automatic rollback was triggered
Rollback Validation
Rollback success was verified by checking:
- CodeDeploy deployment history
- rollback deployment ID
- restored healthy application state
- working /health endpoint
- restored /version response
- recovered Docker image on EC2 instances
Monitoring and Alerting
Operational monitoring was implemented with CloudWatch, SNS, and EventBridge.
CloudWatch Alarms Configured
1. High CPU Alarm
- Metric: EC2 CPUUtilization
- Threshold: >80%
- Scope: Auto Scaling Group
2. Application Error Rate Alarm
- Metric math based on:
  - HTTPCode_Target_5XX_Count
  - RequestCount
- Threshold: >1%
3. Deployment Failure Alarm
- Triggered from CodeDeploy deployment events
- Uses CloudWatch custom metrics derived from EventBridge / log metric filters
SNS Notifications
A single SNS topic was configured to send email alerts for:
- high CPU
- high error rate
- deployment failure
CloudWatch Dashboard
A dashboard was created to display:
- deployment frequency
- deployment success rate
- deployment outcomes
- application response time
- EC2 CPU usage
- application error rate
- ALB traffic and errors
- alarm state summary
AWS Resources Used
Core Infrastructure
- VPC
- subnets
- security groups
- EC2 instances
- Auto Scaling Group
- Application Load Balancer
- target groups
CI/CD
- Jenkins EC2 instance
- SonarQube EC2 instance
- Amazon ECR
- Amazon S3
- AWS CodeDeploy
Security and Secrets
- IAM roles
- AWS Secrets Manager
Monitoring
- CloudWatch alarms
- CloudWatch dashboard
- CloudWatch Logs
- EventBridge rule
- SNS topic and subscription
Setup and Deployment Guide
1. Clone the Repository
git clone https://github.com/knosei/telecom-cicd-pipeline.git
cd telecom-cicd-pipeline

2. Run the Application Locally
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app/main.py

3. Run Tests Locally
pytest tests/ -v --cov=app --cov-report=term-missing

4. Build Docker Image Locally
docker build -t telecom-cicd-pipeline:local .
docker run -p 5000:5000 telecom-cicd-pipeline:local

5. Access Local Endpoints
curl http://localhost:5000/health
curl http://localhost:5000/version

Deployment Workflow
Staging
1. Push changes to dev
2. Jenkins runs CI checks
3. Docker image is built and pushed to ECR
4. Deployment bundle is created and uploaded to S3
5. CodeDeploy deploys to staging
6. Staging smoke test runs against the staging ALB
Production
1. Merge approved changes into main
2. Jenkins runs full CI checks
3. Docker image is pushed to ECR
4. Deployment bundle is uploaded to S3
5. Jenkins pauses for manual approval
6. CodeDeploy deploys to production
7. Production smoke test runs against the production ALB
Example Endpoints
Health Check
curl http://<alb-dns-name>/health

Version Check
curl http://<alb-dns-name>/version

Billing Check
curl http://<alb-dns-name>/billing/12345

Key Outcomes
This project demonstrates the ability to:
- design a real-world AWS CI/CD solution
- implement Jenkins-based automation
- containerise and deploy a Python application
- enforce CI quality checks
- securely manage secrets
- deploy with CodeDeploy and rolling updates
- perform controlled production releases
- validate automatic rollback
- monitor application and deployment health
Challenges Faced and Lessons Learned
1. Branch Detection and Deployment Control
Early Jenkins runs needed improved branch handling to prevent non-production branches from triggering production deployment.

Lesson learned:
Always make branch-aware pipeline logic explicit and test it carefully.
2. CodeDeploy Timeouts
CodeDeploy deployments sometimes continued successfully after Jenkins timed out while waiting.

Lesson learned:
Jenkins timeouts should allow for realistic deployment durations, especially when load balancer deregistration and health checks are involved.
3. Coverage Reporting
There was a stage where the pipeline attempted to measure the wrong Python module for coverage.

Lesson learned:
Coverage configuration must match the real package structure to avoid false confidence in the CI results.
4. Rollback Safety
The pipeline needed to avoid triggering a second rollback deployment while CodeDeploy was still actively managing the first deployment.

Lesson learned:
Jenkins fallback logic must respect CodeDeploy’s actual deployment state to avoid competing recovery actions.
5. Cost Optimisation
The staging environment was removed after successful validation to reduce AWS spend.

Lesson learned:
Cloud projects should be designed with both engineering goals and cost awareness in mind.