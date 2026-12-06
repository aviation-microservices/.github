# Aviation Microservices

A modular airline ticket-purchase project composed of separate repositories for the web application, backend services, architecture documentation, airline data collection, and load testing.

The project explores event sourcing, CQRS, microservices, distributed messaging, container orchestration, observability, and integration testing under high request volume.

## Team

- [Joanna Symczyk (@cariotic)](https://github.com/cariotic)
- [Jakub Buczkowski (@kubix23)](https://github.com/kubix23)
- [KubaKon (@kubson0226)](https://github.com/kubson0226)
- [mikibak (@mikibak)](https://github.com/mikibak)

## Repository map

| Repository | Purpose | Main technology |
| --- | --- | --- |
| [ticket-purchase-frontend](https://github.com/aviation-microservices/ticket-purchase-frontend) | Angular web application for browsing flights and purchasing tickets | Angular 18, TypeScript |
| [ticket-purchase-backend](https://github.com/aviation-microservices/ticket-purchase-backend) | Users, flights, airplanes, reservations, passengers, and infrastructure services | .NET 9, ASP.NET Core, Aspire |
| [ticket-purchase-backend-docs](https://github.com/aviation-microservices/ticket-purchase-backend-docs) | Domain and API documentation expressed as Mermaid diagrams | Mermaid |
| [ryanair-flights-scraper](https://github.com/aviation-microservices/ryanair-flights-scraper) (private) | Flight-data source for Ryanair | Python |
| [swiss-flights-scraper](https://github.com/aviation-microservices/swiss-flights-scraper) (private) | Flight-data source for Swiss International Air Lines | Python |
| [finnair-flights-scraper](https://github.com/aviation-microservices/finnair-flights-scraper) (private) | Flight-data source for Finnair | Python |
| [chaos-generator](https://github.com/aviation-microservices/chaos-generator) | Sends a large number of requests to verify that the application remains available under load | Python |

## System overview

The frontend provides the customer-facing experience. The backend exposes HTTP APIs for account, flight, passenger, reservation, order, and ticket operations. Scrapers supply flight inventory data, while the documentation repository describes the domain model and service contracts.

```mermaid
flowchart LR
    Frontend[Angular frontend] --> Backend[ASP.NET Core backend]
    Backend --> PostgreSQL[(PostgreSQL)]
    Backend --> RabbitMQ[(RabbitMQ)]
    Scrapers[Airline flight scrapers] --> Backend
    Chaos[Chaos/load generator] --> Frontend
    Chaos --> Backend
    Docs[Mermaid architecture docs] -. documents .-> Backend
```

## Purchase flow

The intended end-to-end flow is:

1. A user registers or signs in.
2. The frontend searches available flights collected by the airline scrapers.
3. The backend returns flight and pricing information.
4. The user provides passenger information and creates a reservation.
5. The reservation progresses through a saga and is confirmed or canceled.
6. Payment processing creates an order and, when successful, creates a ticket.
7. The ticket can subsequently be queried, validated, or canceled.

The order and ticket portions are documented as domain concepts in the backend documentation repository. Availability of those services in the implementation may differ as the project evolves.

## Backend

The backend is organized into independent modules:

- **Users** — registration, sign-in/sign-out, and user removal.
- **Flights** — flight and airplane management.
- **Reservations** — passenger management and reservation creation/finalization.

It uses .NET 9, ASP.NET Core, Marten, PostgreSQL, MassTransit, RabbitMQ, and .NET Aspire. The AppHost starts the APIs and infrastructure locally, including PostgreSQL, RabbitMQ, pgweb/pgAdmin, health checks, and OpenTelemetry configuration.

For API details, see the [backend README](https://github.com/aviation-microservices/ticket-purchase-backend).

## Frontend

The frontend is an Angular 18 application generated with Angular CLI.

For generated Angular commands and existing frontend instructions, see the [frontend README](https://github.com/aviation-microservices/ticket-purchase-frontend).

## Flight scrapers

Three Python repositories collect flight data from different airline sources:

- [Ryanair scraper](https://github.com/aviation-microservices/ryanair-flights-scraper)
- [Swiss scraper](https://github.com/aviation-microservices/swiss-flights-scraper)
- [Finnair scraper](https://github.com/aviation-microservices/finnair-flights-scraper)

Each repository defines its own dependencies and execution instructions.

## Architecture documentation

The [ticket-purchase-backend-docs](https://github.com/aviation-microservices/ticket-purchase-backend-docs) repository contains Mermaid `classDiagram` files for:

- Users
- Flights and airplanes
- Reservations and passengers
- Orders
- Tickets

It also documents domain events, commands, handlers, projections, sagas, controllers, request types, and API dependencies.

## Load and resilience testing

The [chaos-generator](https://github.com/aviation-microservices/chaos-generator) sends a high volume of requests to test whether the application remains responsive and does not fail under load.

## Technology overview

- **Frontend:** Angular, TypeScript
- **Backend:** .NET 9, ASP.NET Core
- **Domain infrastructure:** Marten, event sourcing, CQRS
- **Messaging:** RabbitMQ, MassTransit
- **Persistence:** PostgreSQL
- **Local orchestration:** .NET Aspire
- **Observability:** OpenTelemetry
- **Documentation:** Mermaid
- **Data collection:** Python
- **Load testing:** Python HTTP request generator
- **Packaging:** Docker and Docker Compose

## License

Repositories include their own MIT license. Refer to the license file in each repository for repository-specific terms.
