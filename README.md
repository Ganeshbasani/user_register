# AWS Serverless User Registration & Login

An early cloud engineering project demonstrating how a browser-based registration and login interface can communicate with Python AWS Lambda functions through Amazon API Gateway, with user records stored in DynamoDB.

> **Learning project — not production authentication.** The current handlers store and compare plaintext test passwords. Use synthetic credentials only. Before any real deployment, replace this mechanism with a managed identity provider or appropriate password hashing and session management. No production security or availability guarantee is claimed.

## Architecture

```mermaid
flowchart LR
    A[HTML / CSS / JavaScript] --> B[API Gateway REST API]
    B --> C[Register Lambda]
    B --> D[Login Lambda]
    C --> E[(DynamoDB Users)]
    D --> E
```

The frontend is designed for static hosting on Amazon S3. IAM roles grant the Lambdas access to DynamoDB.

## Features

- Browser-based registration and login forms
- Python Lambda handlers for registration and login
- API Gateway REST endpoints with CORS configuration
- DynamoDB username lookup and user registration
- Basic duplicate-user and invalid-login handling
- Infrastructure setup walkthroughs

## Screenshots

| Home | Registration | Login |
| --- | --- | --- |
| ![Home](screenshots/home.png) | ![Registration](screenshots/register.png) | ![Login](screenshots/login.png) |

## Repository structure

```text
user_register/
├── backend/
│   ├── register.py
│   └── login.py
├── frontend/
│   ├── register.html
│   ├── login.html
│   └── welcome.html
├── infrastructure/
│   ├── api-gateway-setup.md
│   ├── dynamodb-setup.md
│   └── iam-role-setup.md
├── screenshots/
└── index.html
```

## Setup (sandbox AWS account)

Clone the project:

```bash
git clone https://github.com/Ganeshbasani/user_register.git
cd user_register
```

Follow the infrastructure notes in order:

1. [DynamoDB table setup](infrastructure/dynamodb-setup.md)
2. [Lambda IAM role setup](infrastructure/iam-role-setup.md)
3. [API Gateway configuration](infrastructure/api-gateway-setup.md)

Deploy the Python handlers to Lambda, configure the frontend's API endpoint for your own sandbox environment, and test with fictional accounts. Remove any provisioned cloud resources after experimentation to avoid unnecessary costs.

## Technology stack

Python · AWS Lambda · Amazon API Gateway · DynamoDB · AWS IAM · HTML · CSS · JavaScript

## Learning outcomes

Serverless architecture, request/response handling, API integration, NoSQL persistence, cloud permissions and frontend-to-backend communication.

[Ganesh Basani — engineering portfolio](https://github.com/Ganeshbasani)
