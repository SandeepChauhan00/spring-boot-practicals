# Spring Boot Practicals

This repository has the small projects and practice work I did while learning Spring Boot. It is not one big project. Each folder is a separate topic I practised, and I have marked clearly which ones are finished and which ones are only set up so far.

My main projects are in their own repositories: [DocMind](https://github.com/SandeepChauhan00/docmind-rag) (document chat using Spring AI and pgvector) and [QRDine](https://github.com/SandeepChauhan00/QRDine) (restaurant QR menu system).

## What is in each folder

**01-spring-ai-multi-model — finished**
A small Spring Boot app that sends the same question to three different AI models: OpenAI, Anthropic Claude, and Ollama running locally (DeepSeek). It has three REST controllers, one for each model, and a React page where you can compare the answers side by side. This was my first hands-on work with Spring AI.

**02-ecommerce — frontend finished, backend only set up**
The frontend is a React app for a small shop: product list, add and update product, cart and a checkout popup. It is the final version of a frontend I built in five steps, so only the final one is kept here. The backend folder has the project set up with Spring Data JPA and H2, but the product APIs are not written yet. The frontend expects them at `localhost:8080/api`, and finishing this backend is next on my list.

**03-react-mongodb-ui — frontend only**
A React interface with create, feed and dashboard pages, made to go with a MongoDB backend. Only the frontend is in this set, so that is all that is here.

**04-quiz-microservices — only set up**
A quiz application split into services: a quiz service, a question service, a Eureka server for service discovery, and an API gateway. The four projects are created with the right dependencies (OpenFeign for calling between services, Eureka client, Spring Cloud Gateway), but the business code is not written yet. I kept it because the structure shows how I am learning microservices.

**05-security — only set up**
Two small projects: one for Spring Security basics and one for login with OAuth2. Both are at the setup stage.

**06-data — only set up**
A Spring JDBC project with MySQL, at the setup stage.

**07-kafka — only set up**
A Kafka producer project using Spring Kafka, at the setup stage.

## Why some folders say "only set up"

When I start learning a topic, I first create the project and add the dependencies. Some topics I finished, some I am still on. I would rather mark that honestly here than leave it unclear.

## Run the finished one

```bash
cd 01-spring-ai-multi-model
# add the API keys you have in src/main/resources/application.properties
# Ollama needs no key, it runs locally (model: deepseek-r1:14b)
./mvnw spring-boot:run
```

## About me

Sandeep Kumar, final-year B.Tech CSE student (2027), learning Java backend development and looking for an internship.
GitHub: [@SandeepChauhan00](https://github.com/SandeepChauhan00)
