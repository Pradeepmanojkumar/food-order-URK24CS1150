# Monolithic vs Microservices Architecture

| Criteria | Monolithic | Microservices |
|---|---|---|
| Structure | One integrated application | Independent services |
| Deployment | Deploy the application as one unit | Services can be deployed independently |
| Scaling | Often scale the application as a whole | Scale selected services |
| Fault isolation | A failure may affect more of the application | Can isolate failures when designed well |
| Development complexity | Often simpler to start | More distributed-system complexity |
| Technology flexibility | Usually more uniform | Services can use different technologies |

## Recommendation
I would choose **microservices** for this platform. Food ordering has parts with very different load (menu browsing and order placement spike at meal times, while profile updates are rare), so scaling only the busy services saves resources, and a failure in a service such as Notification will not stop customers from ordering. Independent deployment also fits DevOps, because each service can have its own CI/CD pipeline and be released frequently with low risk. A small team could still start with a monolith and split it into services as the platform grows.
