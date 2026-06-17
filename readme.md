# VoyageAI

VoyageAI is an intelligent, AI-driven trip-planning backend architecture built using Spring Boot 3.x and Java 21. The platform leverages advanced Generative AI capabilities to orchestrate complex, multi-variable travel itineraries through semantic search and real-time data retrieval.

## Core Architectural Pillars

* **Spring AI & Advanced LLM Orchestration:** Built utilizing **Spring AI** to dynamically combine **Retrieval-Augmented Generation (RAG)** with LLM **Tool Calling (Function Calling)**. This enables the core system to seamlessly process complex user travel queries by deciding when to fetch internal knowledge or trigger external API tools.
* **Vector Search Infrastructure:** Integrated a **PostgreSQL (pgvector)** database layer to execute high-dimensional vector embeddings, delivering highly relevant semantic search capabilities over destination data.
* **Containerized Ecosystem:** Fully dockerized microservices architecture orchestrated via **Docker Compose**, effortlessly bundling the foundational Spring API, the vector database, and an **MCP (Model Context Protocol) server**.
* **Dynamic API Integrations:** Features dynamic, low-overhead REST clients for fetching real-time weather data and flight availability, establishing a robust human-in-the-loop execution flow while optimizing LLM token consumption.

---

## Technology Stack

* **Core Framework:** Java 21, Spring Boot 3.x, Spring AI
* **Database & Vector Store:** PostgreSQL, pgvector
* **Containerization:** Docker, Docker Compose
* **Build System:** Maven
* **Architectural Protocols:** Model Context Protocol (MCP), RESTful API Engineering

---

## Local Environment Prerequisites

* Java 21 or higher
* Apache Maven 3.x
* Docker Desktop / Docker Compose Engine
* OpenAI API Key (or alternative Spring AI supported LLM credentials)

---
