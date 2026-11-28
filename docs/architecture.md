# CI/CD Pipeline Architecture

```mermaid
flowchart TD
    A[Developer Pushes Code to GitHub] --> B[GitHub Actions]

    B --> C[Website Validation]
    B --> D[Security Checks]

    C --> E[Docker Build and Push]
    D --> E

    E --> F[Docker Hub]

    E --> G[GitHub Actions OIDC]
    G --> H[AWS IAM Role]
    H --> I[AWS Systems Manager]

    I --> J[AWS EC2 Instance]
    F --> J

    J --> K[Docker Container]
    K --> L[Deployed Website]
    L --> M[User Browser]
```
