# What is Sentential?

### This, for AWS Lambda...
```mermaid
flowchart TD
     src[./src] --> build
     build --> verify --> publish --> deploy --> build
```
## Requirements
- Local aws credentials with permissions to...
  - ECR (r/w), Lambda (r/w), KMS (r), SSM (r/w)
  - Optional: self-assume, or federated-token generation access
- AWS Cli
- Python 3
- Docker

