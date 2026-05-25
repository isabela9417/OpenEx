# OpenEx Crypto Exchange Backend

## Week 1 – Backend Setup & Core API Development

### Project Overview

OpenEx is a cryptocurrency exchange simulation backend developed using Spring Boot and PostgreSQL. During Week 1, the main focus was on building the core backend architecture, implementing RESTful APIs for essential exchange operations, setting up database persistence with Spring Data JPA and Hibernate, and enabling real-time communication through WebSocket/STOMP integration. Redis caching support was also introduced into the codebase, although a local Redis server is still required for full runtime functionality.

### Technologies Used

* Java 17
* Spring Boot
* Spring Data JPA
* PostgreSQL
* Hibernate
* Spring WebSocket
* Maven
* Lombok
* Thunder Client

### Implemented Features

* REST APIs for user, wallet, and order management
* PostgreSQL database connectivity
* DTO-based request and response handling
* Input validation
* Layered backend architecture
* WebSocket and STOMP messaging support
* Real-time market and order event broadcasting
* Redis-based caching configuration for service-layer reads

### Application Architecture

The backend follows a standard layered architecture under the package:

`com.openex.backend`

Main modules include:

* `controller` – Handles API requests and responses
* `service` – Contains business logic
* `repository` – Manages database access
* `model` – Defines entity classes
* `dto` – Handles data transfer objects
* `config` – Stores application configuration classes

### REST API Endpoints

The application currently supports the following endpoints:

#### User Endpoints

* `GET /api/users`
* `POST /api/users`
* `GET /api/users/{id}`
* `PUT /api/users/{id}`
* `DELETE /api/users/{id}`

#### Wallet Endpoints

* `GET /api/wallets`
* `POST /api/wallets`
* `GET /api/wallets/{id}`
* `PUT /api/wallets/{id}`
* `DELETE /api/wallets/{id}`

#### Order Endpoints

* `GET /api/orders`
* `POST /api/orders`
* `GET /api/orders/{id}`
* `PUT /api/orders/{id}`
* `DELETE /api/orders/{id}`

### Database Configuration

PostgreSQL is configured as the primary relational database using Spring Data JPA and Hibernate.

Example datasource configuration:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/openex
```

The project currently includes the following entities:

* `User`
* `Wallet`
* `Order`

Hibernate automatically manages schema updates during development through:

```properties
spring.jpa.hibernate.ddl-auto=update
```

### WebSocket & STOMP Messaging

The backend includes real-time messaging support using Spring WebSocket with STOMP and SockJS.

#### Configuration Details

* WebSocket endpoint: `/ws`
* STOMP messaging enabled
* SockJS fallback support enabled
* Broker destinations:

  * `/topic`
  * `/queue`
* Application prefix:

  * `/app`

#### Implemented Message Handlers

* `@MessageMapping("/market.broadcast")`

  * Broadcasts messages to `/topic/market`

* `@MessageMapping("/orders.broadcast")`

  * Broadcasts messages to `/topic/orders`

* `@MessageMapping("/ping")`

  * Sends responses to `/user/queue/status`

In addition, order and wallet service operations publish events to broker destinations after successful REST actions.

### Redis Caching

Redis caching has been integrated into the backend configuration and service layer.

#### Redis Integration Includes

* `spring-boot-starter-data-redis`
* `spring-boot-starter-cache`
* Spring cache configuration through `RedisConfig`
* Cache annotations in service classes
* Redis properties in `application.properties`

#### Current Status

The Redis server was not active on `localhost:6379` during testing, meaning caching functionality is configured but not fully operational until Redis is running locally.

Cached service methods currently include:

* `UserService#getAllUsers`
* `UserService#getUserById`
* `WalletService#getAllWallets`
* `WalletService#getWalletById`
* `OrderService#getAllOrders`
* `OrderService#getOrderById`

### ER Diagram

The Week 1 entity relationship diagram is available in:

```text
docs/week1-er-diagram.md
```

## Screenshots

### POST `/api/orders`

![POST Orders](backend/post%20orders.png)

### GET `/api/wallets`

![GET Wallets](backend/get%20wallets.png)

### GET `/api/users`

![GET Users](backend/get%20users.png)

### GET `/api/orders`

![GET Orders](backend/get%20orders.png)

## Conclusion

Week 1 focused on establishing the foundational backend infrastructure for the OpenEx cryptocurrency exchange simulation platform. The system now includes fully functional domain entities, repositories, service layers, REST APIs, PostgreSQL persistence, DTO-based communication, and real-time messaging support through WebSocket/STOMP. Redis caching support has also been incorporated into the codebase and can be activated once a local Redis instance is running successfully.
