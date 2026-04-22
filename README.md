# hf-ml-platform.sqs
Receives cache invalidation events from the Auth Service via SNS when an API key's tier changes or is revoked. Consumed by the rate limiter to evict stale policies from its in-memory and Redis caches. 
