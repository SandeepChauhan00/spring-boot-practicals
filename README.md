# Spring Boot Backend Practicals — Sandeep Kumar

Hands-on Spring Boot practical work, organised by topic. This is a **learning / practicals repository** — each folder is labelled honestly as Complete, Frontend complete, or Scaffold (project set up, dependencies configured, implementation in progress). My production-style projects are separate:

- **QRDine** — full restaurant QR-menu platform (Spring Boot, JPA, JWT Security, MySQL) — separate repository, my college project
- **Library Management System** — Spring Boot + Spring Security + JWT + MySQL — separate repository

## Skills map — where each skill is shown

| Skill | Folder | Status |
|---|---|---|
| Spring AI — OpenAI, Anthropic, Ollama (local DeepSeek) via ChatClient | `01-spring-ai-multi-model/` | ✅ Complete — 3 REST controllers + React comparison UI |
| REST + React frontend (Axios, cart, checkout, CRUD screens) | `02-ecommerce/frontend-final/` | ✅ Frontend complete — talks to `localhost:8080/api` |
| Spring Data JPA + H2 + Lombok (e-commerce backend) | `02-ecommerce/backend-scaffold/` | 🟡 Scaffold — pom + app class only |
| React UI for a MongoDB-backed app (Create / Feed / Dashboard) | `03-react-mongodb-ui/` | ✅ Frontend complete — backend not in this set |
| Microservices — Eureka Server, Eureka Client, OpenFeign, API Gateway | `04-quiz-microservices/` | 🟡 Scaffold — all 4 services set up (quiz, question, gateway, registry) |
| Spring Security | `05-security/spring-security-ex/` | 🟡 Scaffold |
| OAuth2 Client login | `05-security/spring-oauth2-demo/` | 🟡 Scaffold |
| Spring JDBC + MySQL | `06-data/spring-jdbc-demo/` | 🟡 Scaffold |
| Spring Kafka — producer | `07-kafka/kafka-producer/` | 🟡 Scaffold |

> "Scaffold" means exactly that: the Spring Initializr project with the correct dependencies in `pom.xml` and the main application class. No controllers/services are claimed where there are none yet.

## Best pieces to look at first

1. **`01-spring-ai-multi-model`** — real working code. `OpenAIController`, `AnthropicController` and `OllamaController` each expose `GET /api/<provider>/{message}`, built on Spring AI's `ChatClient`. The React UI in `src/main/llm-comparison-ui/` compares the model answers side by side.
2. **`02-ecommerce/frontend-final`** — the final version of a 5-step frontend build (earlier steps are not included — only the finished one). Product listing, add/update product, cart and checkout popup, React Context + Axios.
3. **`04-quiz-microservices`** — the architecture is the point here: a quiz app split into `quiz-service` + `question-service` communicating over OpenFeign, registered with Eureka, routed through a Spring Cloud Gateway.

## Tech

Java · Spring Boot · Spring AI · Spring Data JPA / JDBC · Spring Security / OAuth2 · Spring Cloud (Eureka, OpenFeign, Gateway) · Kafka · MySQL / PostgreSQL / H2 · React + Vite

## Run the Spring AI demo

```bash
cd 01-spring-ai-multi-model
# set the provider keys you have in src/main/resources/application.properties
# Ollama works locally with no key (model: deepseek-r1:14b)
./mvnw spring-boot:run
```

## Author

**Sandeep Kumar** — Final-year B.Tech CSE (2027), Java Backend Developer Intern seeker.
