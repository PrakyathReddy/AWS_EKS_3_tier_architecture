# AWS EKS 3 tier architecture

Frontend UI + Backend logic + Database storage layer

User flow <br>
User (Registration & login) -> Catalogue (items) -> Rating -> Cart -> Payment -> Shipping -> Order complete -> Order ID

Microservices architecture utilized. Each of these components have different APIs. Can be independently deployed. 

UI (Presentation layer) developed using Angular JS <br>
Microservices: <br>
- cart -> In-memory Data Store (Redis) -> deployed as stateful set in k8s
- catalog -> mysql DB
- payments
- shipping
- user -> MongoDB
