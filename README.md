# E-commerce Marketplace

## Version 1.0

### Functional Requirement
- Create CRUD Operation for Products, 
- and there should be 5 endpoints
  - GET /products
  - GET /products/{productid}
  - POST /products -> {Product body}
  - PUT /products -> {Product body}
  - DELETE /products/{productid} ->

### Non-Functional requirement
- Consistency: e.g. stock must never go negative
- Performance: e.g. product listing must be paginated
- Maintainability: It should follow the Oops concept and SOLID Principle
- Atleast it can handle 100 request per second

### Entities and relationship
- Product
  - id
  - name
  - description
  - category
  - price

### 8. Tech Stack
Java 21, Spring Boot 4.2, PostgreSQL 17,