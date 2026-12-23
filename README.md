# Spring E-commerce Microservices

Backend de e-commerce dividido em três serviços Spring Boot: usuários, produtos e carrinho/pedidos. Comecei com um [monolito](https://github.com/Diogo-Sardagna/spring-ecommerce-monolith) e agora estou separando o mesmo domínio em serviços para aprender o que muda no caminho.

O projeto ainda está em desenvolvimento. Os serviços rodam de forma independente e não se comunicam, então o serviço de pedidos não verifica se o usuário ou o produto existem, e os itens do carrinho são salvos com um preço fixo provisório.

## Serviços

| Serviço | Porta | Banco | O que faz |
|---|---|---|---|
| `user` | 8082 | `userdb` | Cadastro e atualização de usuários, com endereço |
| `product` | 8081 | `productdb` | Catálogo e busca de produtos |
| `order` | 8083 | `orderdb` | Carrinho e fechamento de pedidos |

Cada um é um projeto Maven separado, organizado em controller, service e repository.

Usei Java 25, Spring Boot 4.1, Spring Data JPA, PostgreSQL, Lombok, Maven e Docker Compose (para o PostgreSQL e o pgAdmin).

## Como rodar

Você precisa do JDK 25 e do Docker.

```bash
git clone https://github.com/Diogo-Sardagna/spring-ecommerce-microservices.git
cd spring-ecommerce-microservices
docker compose up -d
```

Na primeira vez, crie os bancos:

```bash
docker compose exec postgres psql -U postgres -c "CREATE DATABASE userdb;"
docker compose exec postgres psql -U postgres -c "CREATE DATABASE productdb;"
docker compose exec postgres psql -U postgres -c "CREATE DATABASE orderdb;"
```

Depois suba cada serviço em um terminal, a partir da raiz do repositório:

```bash
cd user/user && sh mvnw spring-boot:run
```

```bash
cd product/product && sh mvnw spring-boot:run
```

```bash
cd order/order && sh mvnw spring-boot:run
```

No Windows, use `.\mvnw.cmd spring-boot:run` dentro da pasta de cada serviço.

O pgAdmin fica em `http://localhost:5050` (para conectar: host `postgres`, usuário `postgres`, senha `1234`, apenas para desenvolvimento local).

## Endpoints

### Usuários (`localhost:8082`)

| Método | Rota | O que faz |
|---|---|---|
| POST | `/api/users` | Cria um usuário |
| GET | `/api/users` | Lista os usuários |
| GET | `/api/users/{id}` | Busca um usuário |
| PUT | `/api/users/{id}` | Atualiza um usuário |

```json
{
  "firstName": "Ana",
  "lastName": "Silva",
  "email": "ana@email.com",
  "phone": "47999999999",
  "address": {
    "street": "Rua XV de Novembro, 100",
    "city": "Rio do Sul",
    "state": "SC",
    "country": "Brasil",
    "zipcode": "89160-000"
  }
}
```

### Produtos (`localhost:8081`)

| Método | Rota | O que faz |
|---|---|---|
| POST | `/api/products` | Cria um produto |
| GET | `/api/products` | Lista os produtos ativos |
| GET | `/api/products/search?keyword=` | Busca por nome entre os ativos com estoque |
| PUT | `/api/products/{id}` | Atualiza um produto |
| DELETE | `/api/products/{id}` | Desativa um produto |

```json
{
  "name": "Camiseta Básica",
  "description": "100% algodão",
  "price": 59.90,
  "stockQuantity": 20,
  "category": "Vestuário",
  "imageUrl": "https://exemplo.com/camiseta.png"
}
```

### Carrinho e pedidos (`localhost:8083`)

O usuário é informado no header `X-User-ID`.

| Método | Rota | O que faz |
|---|---|---|
| POST | `/api/cart` | Adiciona um item ao carrinho |
| GET | `/api/cart` | Lista o carrinho |
| DELETE | `/api/cart/items/{productId}` | Remove um item |
| POST | `/api/orders` | Fecha o pedido e esvazia o carrinho |

```bash
curl -X POST http://localhost:8083/api/cart \
  -H "Content-Type: application/json" \
  -H "X-User-ID: 1" \
  -d '{"productId": "1", "quantity": 2}'

curl -X POST http://localhost:8083/api/orders -H "X-User-ID: 1"
```

## O que falta

- Comunicação entre os serviços (validar usuário, produto e estoque)
- API Gateway e service discovery
- Validação de entrada e tratamento de erros
- Autenticação com Spring Security e JWT
- Mensageria com RabbitMQ ou Kafka
- Testes unitários e de integração
- Dockerfiles para os serviços e CI com GitHub Actions

## Autor

Diogo Sardagna: [LinkedIn](https://www.linkedin.com/in/diogo-sardagna) · [GitHub](https://github.com/Diogo-Sardagna)
