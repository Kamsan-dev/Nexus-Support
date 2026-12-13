# Nexus Support

**Nexus Support** is a web-based support ticket management application designed to streamline interactions between users and technical support teams.

The application provides a centralized workspace to manage support requests, track their resolution progress, collaborate through comments and tasks, and communicate through an integrated messaging system.

The project follows a microservices architecture, with a focus on security, maintainability and separation of responsibilities.

## Features

### Dashboard

A centralized overview of support activity, providing key indicators and visual statistics to monitor tickets and their progress.

![Dashboard](docs/images/dashboard.jpg)

### Ticket Management

- Create, view and manage support tickets.
- Filter tickets by status, type and text.
- Assign tickets to support team members.
- Track ticket progress throughout its lifecycle.
- Manage resolution tasks associated with each ticket.
- Add comments to facilitate collaboration between users and support agents.

![Tickets page](docs/images/tickets-page.jpg)

![Ticket details](docs/images/ticket-details.jpg)

### Reports & PDF Export

A dedicated reporting interface allowing users to monitor and review their support tickets through advanced filtering capabilities.

- Display tickets in a centralized reporting view.
- Filter tickets by type, status and priority.
- Search tickets by title using text-based filtering.
- Filter tickets by creation date using a date range.
- Export the reporting page as a PDF document, including the selected filters and corresponding ticket results.

![Ticket reports](docs/images/reports.jpg)

![Ticket reports-2](docs/images/reports-2.jpg)

### Internal Messaging

An integrated messaging system allowing users and support team members to communicate directly.

- Manage individual conversations.
- Display the latest message in each conversation.
- Track unread messages.
- Automatically mark messages as read when opening a conversation.

![Messaging interface](docs/images/messenger-1.jpg)

![Conversation view](docs/images/messenger-2.jpg)

### User Management

User profiles provide access to personal information and account settings.

![User profile](docs/images/user-profile-1.jpg)

![User profile settings](docs/images/user-profile-2.jpg)

## Technical Stack

| Layer          | Technologies                                                   |
| -------------- | -------------------------------------------------------------- |
| Backend        | Java 24, Spring Boot 4                                         |
| Architecture   | Microservices, Spring Cloud, Eureka                            |
| Security       | Spring Authorization Server, OAuth2, OpenID Connect, JWT, PKCE |
| Data access    | Spring Data JPA, JdbcClient                                    |
| Database       | PostgreSQL                                                     |
| Frontend       | Angular 21, TypeScript                                         |
| UI             | Tailwind CSS                                                   |
| Communication  | REST APIs, Apache Kafka                                        |
| Infrastructure | Docker, Docker Compose                                         |

## Architecture

Nexus Support follows a microservices architecture, separating authentication, user management, ticket management and notification responsibilities.

The API Gateway acts as the entry point for frontend requests and routes them to the appropriate services. Service discovery is handled by Eureka.

![Application architecture](docs/images/Application_architecture_diagram.png)

## Technical Highlights & Design Decisions

### Authentication and Security

- Implementation of an OAuth2 / OpenID Connect authentication flow using Authorization Code with PKCE.
- JWT-based authentication and authorization.
- Refresh token management.
- Multi-factor authentication (MFA).
- Role-based access control (RBAC), with dedicated permissions for users, technical support agents, managers and administrators.
- Account lockout after repeated failed authentication attempts.

### Microservices Architecture

- Separation of application responsibilities into independent services.
- Centralized request routing through an API Gateway.
- Service discovery and registration using Eureka.
- Inter-service communication through REST APIs & Kafka.

### Database and Performance

- PostgreSQL relational data model.
- Pagination and filtering implemented at the backend level.
- Use of Spring's JdbcClient and SQL Common Table Expressions (CTEs) for queries requiring custom data aggregation.
- Separation between data retrieval and business logic.

## Project Goals

This project was an opportunity to put into practice backend and frontend development concepts while exploring the design of a secure, modular and maintainable application.

Particular attention was given to authentication flows, microservices communication, database queries, and the implementation of real-world support workflows.
