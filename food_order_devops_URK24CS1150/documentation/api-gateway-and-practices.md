# API Gateway and Microservices Best Practices

## What does an API Gateway do?
An API Gateway is the **single entry point** between clients (web and mobile apps) and the backend microservices.

- **One entry point for clients** - clients call one address instead of knowing every service's location.
- **Request routing** - it forwards each request to the correct service.
- **Authentication and rate limiting** - it can verify tokens/identity and limit excessive requests before they reach the services.

**Example:** when a customer taps *Place Order*, the app sends `POST /orders` to the API Gateway. The gateway checks the user's token and routes the request to the **Order Service**. The Order Service may then call the Payment and Delivery services.

```
Customer App --> API Gateway --POST /orders--> Order Service
                      |--> /users --> User Service
                      |--> /menu  --> Menu Service
                      |--> /pay   --> Payment Service
```

## Five microservices best practices
1. **Single responsibility** - each service does one business job (e.g. the Payment Service only handles payments).
2. **Loose coupling** - services communicate only through well-defined APIs or messages, so changing one does not break others.
3. **Independent deployment** - each service has its own build/release pipeline and can be deployed without redeploying the rest.
4. **Fault isolation** - a failure in one service (e.g. Notification) must not bring down the whole app; use timeouts and retries.
5. **Independent scaling** - scale only the busy services (e.g. Order and Menu at lunch time) instead of the entire application.
