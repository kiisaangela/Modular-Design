# How Netflix Uses Microservices

After a massive database corruption in 2008, Netflix realized a single monolith couldn't handle their growth. 
Now, they manage over 1,000 microservices that handle everything from movie recommendations to payment processing.

### Failure as a Feature: 

They use "Chaos Engineering" (notably a tool called Chaos Monkey) to randomly shut down services in production. This forces engineers to build services that are resilient; if the "search" service goes down, the "video playback" service should keep working.

### The API Gateway: 

Since there are thousands of tiny services, Netflix uses a centralized API Gateway (Zuul) to route requests, ensuring security and load balancing without the user ever knowing they are talking to hundreds of different "mini-apps."

### Data Autonomy: 

Each service owns its own data. There is no "giant database" in the middle. If the Billing service needs data from the User service, it must ask via an API.

# 2 Companies Winning with Microservices

### Uber: Domain-Driven Design

Uber initially had a single monolith for everything (the "Dispatch" service). As they expanded to food delivery (UberEats) and freight, the monolith became a bottleneck.

**How it's working:** Uber uses DOMA (Domain-Oriented Microservice Architecture). Instead of thousands of random services, they group them into "domains" (like Rider, Payment, or Map). This keeps the system organized and allows teams to scale specific parts, like increasing Map capacity during rush hour, without touching the Payment code.

### eBay: Event-Driven Scaling

eBay shifted to microservices to handle billions of daily transactions.

**How it's working:** They use an event-driven model. When you place a bid, that "event" is sent to a message queue. Multiple microservices (the auction service, notification service, and billing service) listen for that event and act independently. This keeps the site incredibly fast even during high-traffic auctions.

# 2 Companies That Changed Their Mind Back to Monolith

While microservices help with scale, they add a "network tax" and massive complexity. Some companies found that the overhead was more expensive than the benefits.

### Amazon Prime Video

**Why They Switched Back;**

Their monitoring service used AWS Step Functions and Lambda (microservices/serverless). Passing high volumes of video data between these parts caused massive network lag and high costs.

**The Result;**

They moved to a "Modular Monolith." By putting the components in one process, they cut infrastructure costs by 90%.

### Segment

**Why They Switched Back;**

Managing 140+ microservices for their "Destinations" product became a nightmare. A single bug in a shared library required updating and deploying over 100 individual services.

**The Result;**

They collapsed the services back into a single unit. This restored developer velocity and solved "head-of-line blocking" where one slow service could stall the entire queue.
