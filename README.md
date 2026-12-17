# restfull-web-services

A **Spring Boot REST API** for an e-commerce catalogue's **products** and **prices**, built in clean layers (controller → service → DAO) with validation, HATEOAS links, consistent error responses and unit tests.

## Endpoints

| Method | Path | What it does |
|---|---|---|
| GET | `/products` | List all products |
| GET | `/products/{id}` | One product, with a HATEOAS link to the full list |
| POST | `/products` | Create a product (returns `201 Created` with its location) |
| PUT | `/products/{id}` | Update a product |
| DELETE | `/products/{id}` | Delete a product |
| GET | `/products/prices` | List all prices |
| GET | `/products/price/{id}` | One product's price range |
| POST | `/products/prices` | Create a price |
| PUT | `/products/price/{id}` | Update a price |
| DELETE | `/products/price/{id}` | Delete a price |

## What it shows

- **Layered design:** controllers, service interfaces and implementations, and a DAO layer (in-memory, seeded with sample products).
- **Bean Validation** on the models (`@NotNull`, `@NotBlank`, `@Size`) with clear messages.
- **Central error handling:** a `@ControllerAdvice` turns errors such as `ProductNotFoundException` into a consistent JSON error body with a timestamp, message and details.
- **HATEOAS:** responses link to related resources.
- **Tests:** JUnit 5 and Mockito tests for controllers (MockMvc) and services.

## Run it

Requirements: Java 8+.

```bash
./mvnw spring-boot:run
curl http://localhost:8080/products
```

Run the tests with `./mvnw test`.

## Tech

Java · Spring Boot · Spring Web · Spring HATEOAS · Bean Validation · JUnit 5 · Mockito · Maven

## Author

**Akshaya Kumar Behera**, Agentic Commerce & AI/ML Architect. [GitHub](https://github.com/AkshayaKumarBehera) · [LinkedIn](https://www.linkedin.com/in/akshaya-kumar-behera/)

## License

Released under the [MIT License](LICENSE).
