# Spring E-commerce Microservices

An e-commerce backend split into three Spring Boot services: users, products and cart/orders. I started with a [monolith](https://github.com/Diogo-Sardagna/spring-ecommerce-monolith) and I'm now breaking the same domain into services to learn what changes along the way.

This is a work in progress. The services run independently and don't talk to each other yet, so the order service doesn't check whether a user or product exists, and cart items are saved with a fixed placeholder price.

## Services

| Service | Port | Database | What it does |
|---|---|---|---|
| `user` | 8082 | `userdb` | User registration and updates, with address |
| `product` | 8081 | `productdb` | Product catalog and search |
| `order` | 8083 | `orderdb` | Shopping cart and checkout |

Each one is a separate Maven project organized in controller, service and repository layers.

## Stack

Java 25, Spring Boot 4.1, Spring Data JPA, PostgreSQL, Lombok, Maven and Docker Compose (for PostgreSQL and pgAdmin).

## Running locally

You need JDK 25 and Docker.

```bash
git clone https://github.com/Diogo-Sardagna/spring-ecommerce-microservices.git
cd spring-ecommerce-microservices
docker compose up -d
```

The databases have to be created once:

```bash
docker compose exec postgres psql -U postgres -c "CREATE DATABASE userdb;"
docker compose exec postgres psql -U postgres -c "CREATE DATABASE productdb;"
docker compose exec postgres psql -U postgres -c "CREATE DATABASE orderdb;"
```

Then start each service in its own terminal, from the repository root:

```bash
cd user/user && sh mvnw spring-boot:run
```

```bash
cd product/product && sh mvnw spring-boot:run
```

```bash
cd order/order && sh mvnw spring-boot:run
```

On Windows, use `.\mvnw.cmd spring-boot:run` inside each service folder.

pgAdmin is available at http://localhost:5050. To connect it to the database, use host `postgres`, port `5432`, user `postgres` and password `1234` (local development only).

## Endpoints

### Users (`localhost:8082`)

| Method | Path | Description |
|---|---|---|
| POST | `/api/users` | Create a user |
| GET | `/api/users` | List users |
| GET | `/api/users/{id}` | Find a user by id |
| PUT | `/api/users/{id}` | Update a user |

```json
{
  "firstName": "Maria",
  "lastName": "Silva",
  "email": "maria@example.com",
  "phone": "47999990000",
  "address": {
    "street": "Rua XV de Novembro, 100",
    "city": "Rio do Sul",
    "state": "SC",
    "country": "Brazil",
    "zipcode": "89160-000"
  }
}
```

### Products (`localhost:8081`)

| Method | Path | Description |
|---|---|---|
| POST | `/api/products` | Create a product |
| GET | `/api/products` | List active products |
| GET | `/api/products/search?keyword=` | Search in-stock products by name |
| PUT | `/api/products/{id}` | Update a product |
| DELETE | `/api/products/{id}` | Deactivate a product (soft delete) |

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

### Cart and orders (`localhost:8083`)

The user is identified by the `X-User-ID` header.

| Method | Path | Description |
|---|---|---|
| POST | `/api/cart` | Add an item to the cart |
| GET | `/api/cart` | List cart items |
| DELETE | `/api/cart/items/{productId}` | Remove an item |
| POST | `/api/orders` | Create an order from the cart and clear it |

```bash
curl -X POST http://localhost:8083/api/cart \
  -H "Content-Type: application/json" \
  -H "X-User-ID: 1" \
  -d '{"productId": "1", "quantity": 2}'

curl -X POST http://localhost:8083/api/orders -H "X-User-ID: 1"
```

## Next steps

- Communication between services (validate user, product and stock)
- API Gateway and service discovery
- Input validation and error handling
- Authentication with Spring Security and JWT
- Messaging with RabbitMQ or Kafka
- Unit and integration tests
- Dockerfiles for the services and CI with GitHub Actions

## Author

Diogo Sardagna: [LinkedIn](https://www.linkedin.com/in/diogo-sardagna) · [GitHub](https://github.com/Diogo-Sardagna)
