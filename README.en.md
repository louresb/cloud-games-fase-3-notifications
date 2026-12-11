# FIAP Cloud Games - Notifications (Phase 3)

Event-driven notifications microservice, implemented as a serverless processor in AWS Lambda.

This service does not expose a public API. It reacts to events published by other domains in the FIAP Cloud Games ecosystem, consumes messages through Amazon SQS, processes the event, and dispatches notifications to channels such as email and SMS.

## AWS Architecture (Phase 3)

This repository’s architecture focuses on on-demand execution and messaging-based decoupling.

- Main runtime: AWS Lambda
- Event source: Amazon SQS
- Observability: Amazon CloudWatch
- Infrastructure provisioning: Terraform
- Packaging and publishing: AWS flow for serverless runtime artifacts

This design reinforces a serverless event-driven model:

- No dedicated server running continuously
- No business HTTP endpoint
- Automatic scaling by message volume
- Asynchronous processing with low coupling between producers and the consumer

## Architecture Diagram

```mermaid
flowchart TB
    subgraph Producers[Event Producers]
        P[Payments Domain]
        C[Catalog Domain]
    end

    subgraph Messaging[Messaging Layer]
        Q[(Amazon SQS Queue)]
    end

    subgraph Processing[Serverless Processing]
        L[AWS Lambda Function\nNotifications Processor\nStateless]
    end

    subgraph Channels[Notification Channels]
        E[Email Channel]
        S[SMS Channel]
    end

    O[(Amazon CloudWatch)]

    P -->|Publish Event| Q
    C -->|Publish Event| Q
    Q -->|Trigger| L
    L -->|Dispatch Notification| E
    L -->|Dispatch Notification| S
    L -->|Execution Logs and Metrics| O
```

## Event Processing Flow

```mermaid
sequenceDiagram
    participant Payments as Payments Producer
    participant Catalog as Catalog Producer
    participant SQS as Amazon SQS
    participant Lambda as Notifications Lambda
    participant Channel as Notification Channel
    participant CW as CloudWatch

    Payments->>SQS: Publish event
    Catalog->>SQS: Publish event
    SQS->>Lambda: Trigger
    Lambda->>Lambda: Consume Message
    Lambda->>Lambda: Process Event
    Lambda->>Channel: Dispatch Notification
    Lambda->>CW: Log execution
```

## Responsibilities

- Consume asynchronous events from the notifications SQS queue
- Normalize and deserialize event payloads
- Resolve the event type and execute the corresponding handler
- Dispatch notifications to the supported channels
- Record logs, failures, and processing context in CloudWatch
- Apply a per-message failure strategy to allow retries according to queue policy

## Processing Pipeline

Internal Lambda function pipeline for each invocation:

1. Trigger from a batch of messages received from the SQS queue.
2. Read messages and parse the event envelope.
3. Validate the minimum structure: event type and payload.
4. Route to the event dispatcher.
5. Execute the domain-specific handler.
6. Dispatch Notification to the appropriate channel.
7. Emit technical and business logs to CloudWatch.
8. On error, mark the failure for reprocessing according to queue policy.

Runtime operational characteristics:

- Stateless per invocation
- Event-driven by design
- No public API
- Automatic horizontal scaling by message volume

## Local Execution

Local execution applies to code validation and processing tests with simulated events.

Prerequisites:

- .NET 10 SDK
- AWS Toolkit for Lambda CLI, where applicable
- Valid AWS credentials for resources used in integration

Useful commands:

```bash
dotnet restore
dotnet build cloud-games-fase-3-notifications.sln
```

For local function testing, use simulated SQS events and run Lambda with AWS development tools compatible with the project.

## AWS Deployment

Recommended deployment flow:

1. Build the function project in Release mode.
2. Package the Lambda artifact.
3. Provision or update infrastructure through Terraform.
4. Publish the function and associate the SQS queue as a trigger.
5. Validate after deployment in CloudWatch Logs.

Deployment guidelines:

- Ensure IAM permissions for consuming the queue and writing logs
- Configure timeout and memory according to the load profile
- Validate retry and dead-letter queue policies in the environment

## Folder Structure

```text
.
├── functions/
│   └── NotificationLambda/
│       ├── Function.cs
│       ├── aws-lambda-tools-defaults.json
│       ├── Handlers/
│       ├── Messages/
│       └── Services/
├── src/
│   ├── Fiap.CloudGames.Application/
│   ├── Fiap.CloudGames.Domain/
│   ├── Fiap.CloudGames.Infrastructure/
│   └── Fiap.CloudGames.Worker/
├── tests/
│   └── Fiap.CloudGames.Tests/
├── cloud-games-fase-3-notifications.sln
├── Dockerfile
└── README.md
```

## Technologies

- .NET 10
- AWS Lambda
- Amazon SQS
- Amazon CloudWatch
- AWS SDK for .NET
- Serilog
- Terraform

## Environment Variables

Recommended variables for execution and deployment:

| Variable | Required | Description |
|---|---|---|
| MAIN_SQS_QUEUE_URL | Yes | URL of the SQS queue consumed by the function |
| AWS_REGION | Yes | AWS region where resources run |
| AWS_ACCESS_KEY_ID | Conditional | Credential for execution outside an environment with an attached role |
| AWS_SECRET_ACCESS_KEY | Conditional | Associated credential secret |
| AWS_SESSION_TOKEN | Conditional | Temporary token when using session credentials |
| ASPNETCORE_ENVIRONMENT | No | Application runtime environment |

Notes:

- In AWS environments with a function role, prefer managed credentials over static variables.
- Define least-privilege access policies for SQS and CloudWatch.

## Related Repositories

- Phase 3 orchestration and infrastructure
  - https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-orchestration-aws
- Users service
  - https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-users
- Catalog service
  - https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-catalog
- Payments service
  - https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-payments
