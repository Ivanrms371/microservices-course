# Introduction to Microservices

> An overview of monolithic, service-oriented, and microservices architectures, 
> their trade-offs, and their key differences.

---

## 1. Monolithic Architecture

### Definition

A monolithic architecture is one where all of an application's components and functionality are developed, deployed, and maintained as a **single unit**. Everything lives and ships together.

### Advantages

It's simple, and that's not a small thing: components talk to each other through normal **in-process calls** instead of over the network, so there's no network latency or serialization overhead to worry about. **Cross-cutting** concerns like logging, security, and monitoring need to be set up once, in one place, instead of being repeated across multiple services.

This approach is genuinely the right choice for a small team building a small app.

### Disadvantages

The problems with this approach show up as the app grows. Every component shares the **same technology stack**, so adopting something new means potentially changing the whole app, not just one piece. As more features are added, our codebase gets harder to reason about, and because everything is interconnected, a bug or crash in one component can take down the entire application.

Deployment is another weakness: the **entire monolith needs to be redeployed**, even if only one component has changed. This makes deployments less flexible and can require downtime while the new version is being deployed.

---

## 2. Service-Oriented Architecture (SOA)

### Definition

SOA was an earlier attempt to solve the monolith's scaling and agility problems by splitting the application into **loosely coupled**, interoperable services that can be developed, deployed, and managed **independently**.

### Enterprise Service Bus (ESB)

What distinguishes SOA is the **Enterprise Service Bus (ESB)**, which is a middleware layer that every request passes through first. The ESB is responsible for deciding where to route each request based on the target service. This **centralizes communication** instead of having services call each other directly.

### Advantages

Splitting the monolith into independent services already solves a lot: **a failure in one service doesn't necessarily bring down the others**, teams can **build their pieces in parallel** instead of stepping on each other's toes, and each service is free to use whatever tech stack fits it best instead of being locked into one for the whole system.

### Disadvantages

The ESB, which is SOA's main strength, is also its **biggest weakness**. Setting it up is expensive. It requires a big investment in middleware and integration tools. It also adds real overhead, since every request has to pass through it first.

The ESB becomes a **single point of failure**: if it goes down, communication between all services goes down with it. As more services are added, managing all the integrations and protocols flowing through that one central point gets more and more complicated.

---

## Microservices Architecture

### Definition

Microservices Architecture structures an application as a collection of small, **independently deployable services**, each modeled around a specific **business domain**. Unlike SOA, there's no central ESB; **services talk to each other directly** through lightweight mechanisms like REST APIs or messages.

### Advantages

Each service has **technological independence**, so teams can choose different programming languages, frameworks, databases, and infrastructure based on their specific requirements. Each service can also **scale independently** based on its own load, instead of having to scale the entire application to handle traffic for one busy part of it. Because each service maps to a specific business capability, responsibilities are clearer and services tend to be **less coupled** to each other than in SOA. Teams can develop, test, and release their services on their own schedule; a change to loans doesn't require redeploying accounts or cards.

### Disadvantages

**Complexity** goes up a lot: instead of one thing to run and monitor, there are now N independent applications, each with its own lifecycle, logs, and failure modes; debugging a request that touches three services is harder than debugging one monolith. **Infrastructure overhead** is related to this: things that didn't exist in a monolith suddenly become mandatory; a way for services to find each other **(Service Discovery)**, a way to manage config across all of them without redeploying each one **(Configuration Management)**, and a single entry point to avoid exposing every microservice directly **(API Gateway)**. Security gets harder too: there's more network surface between microservices than inside a single process, so authenticating and authorizing service-to-service calls (not just the end user) becomes something you have to design for explicitly, instead of getting it automatically from being in one process.

---

## 4. Architectural Comparison

This section summarizes the main differences between monolithic, service-oriented, and microservices architectures.

### Key Differences

| Feature | Monolithic | SOA | Microservices |
| --- | --- | --- | --- |
| Parallel Development | Limited due to tight coupling. | Possible, but coordination is often needed. | High independence between teams. |
| Agility | Changes may affect the entire application. | Services can evolve independently, but integrations add coordination. | Teams can introduce changes and deploy services independently. |
| Scalability | The entire application usually scales together. | Services can scale independently. | Fine-grained, independent scaling. |
| Communication | In-process calls (no network latency). | Often centralized through an ESB. | Direct communication through APIs or messaging. |
| Client Interaction | Clients typically interact with a single application. | Clients may interact through an ESB or an API layer. | Clients typically interact through an API Gateway. |
| Deployment | The entire application is usually deployed as a single unit. | Services can be deployed independently. | Services are independently deployable. |
| Technology Flexibility | Usually a single technology stack. | Different services can use different technology stacks. | Each service can choose its own technology stack. |
| Data Management | Commonly uses a shared database. | May use shared or service-specific databases. | Each service preferably owns its own data and database. |
| Complexity | Low operational complexity, but codebase complexity can grow over time. | Higher complexity due to the ESB and service integrations. | High operational complexity due to distributed infrastructure. |
| Security & Performance | Fewer network-related concerns; in-process communication is generally faster. | Centralized security, but the ESB introduces additional network overhead. | More network exposure; service-to-service security and network latency must be considered. |

### Key Takeaways

- **Monolithic:** Simpler to develop, deploy, and maintain initially, especially for small teams and applications.
- **SOA:** Promotes service reuse and integration across enterprise systems, often relying on centralized middleware.
- **Microservices:** Provides greater independence, flexibility, and scalability at the cost of increased operational complexity.