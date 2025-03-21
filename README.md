```ts
          ┌───────────────┐
Client →  │ API Gateway   │ ──> /public  ──> Microservice A (e.g., public data)
          │ (Fastify +    │
          │ k-fastify-    │ ──> /admin   ──> Microservice B (e.g., admin panel)
          │ gateway)      │
          │               │ ──> /user    ──> Microservice C (e.g., user data)
          └───────────────┘

```
