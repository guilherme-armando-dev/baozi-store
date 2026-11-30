# Baozi Store – API REST

Trabalho de Desenvolvimento Web Back-End (UNINTER).
Aluno: Guilherme Armando Santos Gonçalves – RU 5194958

API REST em **Java 17 + Spring Boot 3 + Spring Data JPA** para controlar clientes, produtos e pedidos da Baozi Store.

## Como rodar

Requisito: **JDK 17 ou superior** (ex.: Temurin 17 em https://adoptium.net). Não precisa instalar o Maven: o projeto traz o Maven Wrapper.

macOS / Linux:

```bash
cd baozi-store
chmod +x mvnw   # só na primeira vez
./mvnw spring-boot:run
```

Windows:

```bat
mvnw.cmd spring-boot:run
```

A API sobe em `http://localhost:8080`. Por padrão usa **H2** (arquivo em `./data`), sem precisar instalar nada.
Console do banco: `http://localhost:8080/h2-console` (JDBC URL `jdbc:h2:file:./data/baozidb`, usuário `sa`, senha vazia).

Para começar com o banco zerado (ids voltando a 1), pare a API e apague a pasta `data`.

### Usando MySQL

1. Ajuste usuário/senha em `src/main/resources/application-mysql.properties`.
2. Rode: `./mvnw spring-boot:run -Dspring-boot.run.profiles=mysql`

## Endpoints

Para cada recurso (`/clientes`, `/produtos`, `/pedidos`):

| Método | Rota        | Descrição            | Status  |
|--------|-------------|----------------------|---------|
| POST   | `/recurso`      | Criar                | 201     |
| GET    | `/recurso/{id}` | Consultar por ID     | 200/404 |
| GET    | `/recurso`      | Listar todos         | 200     |
| PUT    | `/recurso/{id}` | Atualizar (opcional) | 200/404 |
| DELETE | `/recurso/{id}` | Apagar               | 204/404 |

Exemplos de corpo (JSON):

```json
POST /clientes  { "nome": "Guilherme5194958", "clienteDesde": "2026-11-30" }
POST /produtos  { "nome": "Baozi de Carne", "preco": 8.50, "estoque": true }
POST /pedidos   { "clienteId": 1, "produtoId": 1, "quantidade": 3 }
```

Regras: o pedido exige cliente e produto existentes e quantidade > 0 (senão 400); cliente/produto com pedidos não podem ser apagados (409).

## Postman

Importe `postman/BaoziStore.postman_collection.json` e execute as requisições na ordem numerada.

## Estrutura

```
com.baozistore
├── model        Cliente, Produto, Pedido
├── repository   ClienteRepository, ProdutoRepository, PedidoRepository
└── controller   ClienteController, ProdutoController, PedidoController
```
