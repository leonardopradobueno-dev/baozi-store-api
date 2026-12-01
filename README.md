# Baozi Store API

API REST desenvolvida em **Java** com **Spring Boot 3**, **Spring Data JPA** e banco de dados em memória **H2** para gerenciamento de clientes, produtos e pedidos da **Baozi Store**.

## Tecnologias Utilizadas
- Java 17+
- Spring Boot 3.x
- Spring Web (REST API)
- Spring Data JPA
- Banco de dados H2 (em memória)
- Maven

## Endpoints Principais

### Clientes (`/clientes`)
- `POST /clientes` — Cadastra um novo cliente (`201 Created`)
- `GET /clientes` — Lista todos os clientes cadastrados (`200 OK`)
- `GET /clientes/{id}` — Consulta um cliente por ID (`200 OK`)
- `DELETE /clientes/{id}` — Remove um cliente por ID (`204 No Content`)

### Produtos (`/produtos`)
- `POST /produtos` — Cadastra um novo produto (`201 Created`)
- `GET /produtos` — Lista todos os produtos cadastrados (`200 OK`)
- `GET /produtos/{id}` — Consulta um produto por ID (`200 OK`)
- `DELETE /produtos/{id}` — Remove um produto por ID (`204 No Content`)

### Pedidos (`/pedidos`)
- `POST /pedidos` — Registra um novo pedido (`201 Created`)
- `GET /pedidos` — Lista todos os pedidos registrados (`200 OK`)
- `GET /pedidos/{id}` — Consulta um pedido por ID (`200 OK`)
- `DELETE /pedidos/{id}` — Remove um pedido por ID (`204 No Content`)

## Como Executar
1. Clone o repositório ou baixe os arquivos do projeto.
2. Execute a aplicação via Maven (`./mvnw spring-boot:run`) ou pela sua IDE na classe principal `*Application.java`.
3. Acesse os endpoints via Postman ou navegador em `http://localhost:8080`.
