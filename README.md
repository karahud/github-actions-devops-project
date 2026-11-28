# GitHub Actions CI/CD Pipeline with AWS

An end-to-end DevOps project demonstrating automated CI/CD using GitHub Actions, Docker, Docker Hub, and AWS EC2.

The pipeline automatically validates application files, performs basic security checks, builds and pushes a Docker image, and deploys the application to an EC2 instance using AWS Systems Manager.

## Project Overview

This project demonstrates how to automate application deployment using modern DevOps tools and cloud services.

Whenever code is pushed to the main branch:

1. GitHub Actions triggers the workflow.
2. Website files are validated.
3. Basic security checks are performed.
4. A Docker image is built and pushed to Docker Hub.
5. GitHub Actions authenticates with AWS using OIDC.
6. AWS Systems Manager sends deployment commands to EC2.
7. The Docker container is deployed and the website becomes accessible.

## Technologies Used

- Git and GitHub
- GitHub Actions
- Docker
- Docker Hub
- AWS EC2
- AWS IAM
- OpenID Connect (OIDC)
- AWS Systems Manager (SSM)
- Linux (Amazon Linux 2023)
- YAML
- HTML

## Architecture

View the [CI/CD Architecture Diagram](docs/architecture.md).

See the [Architecture Documentation](docs/architecture.md).

## Project Screenshots

### GitHub Actions Workflow

![Successful GitHub Actions Pipeline](screenshots/github-actions-success.png)

### Docker Hub Repository

![Docker Hub Image](screenshots/dockerhub-image.png)

### Deployed Application on AWS EC2

![Deployed Website](screenshots/deployed-website.png)

## GitHub Actions Workflow

The workflow is defined in:

`.github/workflows/ci.yml`

It contains four jobs:

### 1. Validate Website
- Checks whether the HTML file exists.
- Validates expected website content.
- Verifies the configured GitHub secret.
- Uploads the website as a workflow artifact.

### 2. Basic Security Check
- Checks the repository for common private key filenames.
- Fails the job if matching private key files are detected.

### 3. Build and Push Docker Image
- Builds the Docker image.
- Authenticates with Docker Hub.
- Pushes the `v1` and `latest` image tags.

### 4. Automated Deployment to EC2
- Authenticates with AWS using GitHub Actions OIDC.
- Assumes an IAM role without storing long-lived AWS access keys in GitHub.
- Uses AWS Systems Manager to send deployment commands.
- Pulls the latest Docker image on EC2.
- Recreates and starts the application container.


## Project Structure

```text
github-actions-devops-project/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── website/
│   └── index.html
│
├── screenshots/
│   ├── github-actions-success.png
│   ├── dockerhub-image.png
│   └── deployed-website.png
│
├── docs/
│   └── architecture.md
│
├── Dockerfile
└── README.md

```
## Key DevOps Concepts Practiced

- Continuous Integration and Continuous Deployment (CI/CD)
- GitHub Actions multi-job workflows
- Job dependencies using `needs`
- Conditional workflow execution
- GitHub Secrets and Variables
- Docker image building and publishing
- AWS IAM role-based authentication
- GitHub Actions OIDC integration
- AWS Systems Manager remote command execution
- Automated deployment to EC2
- Linux server and Docker container management

## Future Improvements

- Application health checks
- Automated rollback on deployment failure
- Deployment notifications
- Container and dependency vulnerability scanning
- Production deployment approvals

## Author

**Samir Rahood**

DevOps | Cloud Engineering

GitHub: [@karahud](https://github.com/karahud)


