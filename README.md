# hf-ml-platform.sqs

![CI](https://github.com/mohamed-ahmed-58059/hf-ml-platform.sqs/actions/workflows/ci.yml/badge.svg)

SQS queue for the [hf-ml-platform](https://github.com/mohamed-ahmed-58059) cache invalidation pipeline. Part of a production-style ML Inference Platform built on AWS.

## Purpose

When the Auth Service changes a client's rate limit tier or revokes an API key, it publishes an event to an SNS topic. This queue subscribes to that topic and delivers the event to the Rate Limiter, which evicts the stale policy from its in-memory and Redis caches.

This is the event-driven half of a **data plane / control plane separation** pattern:

- The Rate Limiter (data plane) never calls the Auth Service on the hot path — it reads from a local cache
- The Auth Service (control plane) publishes change events asynchronously
- The queue decouples the two services and ensures cache consistency without introducing a synchronous dependency

## Message Format

```json
{
  "clientType": "api_key",
  "clientId": "some-api-key-string",
  "newVersion": 3
}
```

When delivered via SNS, the message is wrapped in an SNS envelope. The Rate Limiter handles both formats.

## Infrastructure

A single CloudFormation stack (`hf-ml-platform-sqs`) containing:

| Resource | Name | Notes |
|---|---|---|
| SQS Queue | `hf-ml-platform-cache-invalidation` | 1-hour message retention |
| SSM Parameter | `/hf-ml-platform/sqs/cache-invalidation/url` | Queue URL for producers and consumers |
| SSM Parameter | `/hf-ml-platform/sqs/cache-invalidation/arn` | Queue ARN for SNS subscription |

## Workflows

| Workflow | Trigger | Description |
|---|---|---|
| `ci.yml` | Push / PR | Validates the CloudFormation template via AWS CLI |
| `deploy.yml` | Manual | Deploys the CloudFormation stack |
| `destroy.yml` | Manual | Deletes the stack and all resources |

## Related Repos

| Repo | Role |
|---|---|
| [hf-ml-platform.rate-limiter](https://github.com/mohamed-ahmed-58059/hf-ml-platform.rate-limiter) | Consumes messages — evicts stale rate limit policies |
| hf-ml-platform.auth (coming soon) | Produces messages — publishes tier/key change events |
