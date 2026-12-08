# Spring E-commerce Microservices

E-commerce platform split into independent **Spring Boot** microservices: users, product catalog, and cart/orders. This project is the architectural evolution of my [monolithic version](https://github.com/Diogo-Sardagna/spring-ecommerce-monolith), built to study how the same domain changes when it is broken into services.

> **Status: work in progress.** The three services run independently and expose their REST APIs. Communication between services, a Docker setup and a gateway are the next steps (see the [Roadmap](#roadmap)).

## Architecture

```
┌────────────────┐   ┌────────────────┐   ┌────────────────┐
│  user-service  │   │ product-service│   │ order-service  │
│    :8082       │   │     :8081      │   │     :8083      │
│                │   │                │   │                │
│ users          │   │ products       │   │ cart + orders  │
│ addresses      │   │ search         │   │                │
└───────┬────────┘   └───────┬────────┘   └───────┬────────┘
        │                    │                    │
   H2 (in-memory)       H2 (in-memory)       H2 (in-memory)
```

Each service is its own Maven project, with its own database and its own port. Services do not share code or tables.

| Service | Port | Responsibility |
|---|---|---|
| `user` | 8082 | User registration, lookup and update, with address |
| `product` | 8081 | Product catalog: CRUD and keyword search |
| `order` | 8083 | Shopping cart and order creation |

## Tech stack

- **Java 25**
- **Spring Boot 4.1** (Spring Web MVC, Spring Data JPA)
- **H2** in-memory database (one per service)
- **Lombok**
- **Maven** (with Maven Wrapper)
- **JUnit** (Spring Boot test starters)

## Project structure

```
spring-ecommerce-microservices/
├── user/user/        # user-service
├── product/product/  # product-service
└── order/order/      # order-service
```

Each service follows a layered structure: `controller` → `service` → `repository`, with `dto` and `model` packages.

## Getting started

### Prerequisites

- JDK 25
- Git

Maven is not required, since each service ships with the Maven Wrapper.

### Running

Start each service in its own terminal:

```bash
git clone https://github.com/Diogo-Sardagna/spring-ecommerce-microservices.git
cd spring-ecommerce-microservices

# Product service (http://localhost:8081)
cd product/product && ./mvnw spring-boot:run

# User service (http://localhost:8082)
cd user/user && ./mvnw spring-boot:run

# Order service (http://localhost:8083)
cd order/order && ./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd` instead of `./mvnw`.

### H2 console

Each service exposes the H2 console at `/h2-console` on its own port (for example `http://localhost:8081/h2-console`), with JDBC URL `jdbc:h2:mem:test`. Data is lost when a service restarts.

## API reference

### Product service (`:8081`)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/products` | Create a product |
| `GET` | `/api/products` | List all products |
| `GET` | `/api/products/search?keyword=` | Search products by keyword |
| `PUT` | `/api/products/{id}` | Update a product |
| `DELETE` | `/api/products/{id}` | Delete a product |

Request body (`POST` / `PUT`):

```json
{
  "name": "Mechanical Keyboard",
  "description": "75% layout, hot-swappable",
  "price": 349.90,
  "stockQuantity": 25,
  "category": "Peripherals",
  "imageUrl": "https://example.com/keyboard.png"
}
```

### User service (`:8082`)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/users` | Create a user |
| `GET` | `/api/users` | List all users |
| `GET` | `/api/users/{id}` | Get a user by id |
| `PUT` | `/api/users/{id}` | Update a user |

### Order service (`:8083`)

The user is identified by the `X-User-ID` request header.

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/cart` | Add an item to the cart |
| `GET` | `/api/cart` | List the cart items |
| `DELETE` | `/api/cart/items/{productId}` | Remove an item from the cart |
| `POST` | `/api/orders` | Create an order from the current cart |

Add an item to the cart:

```bash
curl -X POST http://localhost:8083/api/cart \
  -H "Content-Type: application/json" \
  -H "X-User-ID: 1" \
  -d '{"productId": "1", "quantity": 2}'
```

Create an order from that cart (the cart is cleared afterwards):

```bash
curl -X POST http://localhost:8083/api/orders -H "X-User-ID: 1"
```

Order statuses: `PENDING`, `CONFIRMED`, `SHIPPED`, `DELIVERED`, `CANCELLED`.

## Monolith vs. microservices

| | [Monolith](https://github.com/Diogo-Sardagna/spring-ecommerce-monolith) | Microservices (this repo) |
|---|---|---|
| Deployment | One application | One application per service |
| Database | Single PostgreSQL | One database per service |
| Cart/order validation | Direct repository access to users and products | Needs calls between services |
| Failure isolation | A failure can bring down everything | A failure stays inside one service |

Splitting the domain removed the direct access the monolith had to users and products, so the order service can no longer validate stock, price or user by itself. That is the main problem the next steps address.

## Roadmap

- [ ] Communication between services (order → product for price and stock, order → user for validation)
- [ ] Remove the temporary fixed price in the cart and use the real product price
- [ ] Docker and Docker Compose, with PostgreSQL per service
- [ ] API Gateway and service discovery
- [ ] Validation and centralized error handling
- [ ] Authentication with Spring Security and JWT
- [ ] Asynchronous communication with RabbitMQ or Kafka (stock update after an order)
- [ ] Unit and integration tests
- [ ] CI with GitHub Actions

## Author

**Diogo Sardagna**
[LinkedIn](https://www.linkedin.com/in/diogo-sardagna) · [GitHub](https://github.com/Diogo-Sardagna)
