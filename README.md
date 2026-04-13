# ScreenMatch Frases

Companion microservice for the ScreenMatch platform. Exposes a single endpoint that returns a random quote from a movie or series, designed to feed a quote widget on the ScreenMatch frontend.

---

## Technologies

| Technology | Version |
|---|---|
| Java | 17 |
| Spring Boot | — |
| Spring Web | — |
| Spring Data JPA | — |
| PostgreSQL | — |

---

## Project Structure

```
src/main/
├── java/com/aluracursos/screenmatch_frases/
│   ├── ScreenmatchFrasesApplication.java
│   ├── model/
│   │   ├── Frase.java
│   │   └── FraseDTO.java
│   ├── repository/
│   │   └── FraseRepository.java
│   ├── service/
│   │   └── FraseService.java
│   ├── controller/
│   │   └── FraseController.java
│   └── config/
│       └── CorsConfiguration.java
└── resources/
    └── application.properties
```

---

## REST Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/series/frases` | Returns a random quote from the database |

---

## Getting Started

### Prerequisites

- Java 17
- PostgreSQL running locally
- Maven

### Environment Variables

```bash
export DB_HOST=localhost
export DB_USER=your_user
export DB_PSSWD=your_password
```

### Run

```bash
./mvnw spring-boot:run
```

> This service is designed to run alongside the main ScreenMatch API. Both share the same frontend (CORS configured for `http://127.0.0.1:5500`).

---

## Author

**C4mb3r0s** — [github.com/C4mb3r0s](https://github.com/C4mb3r0s)
