# Monalisa Kairine Pereira

Backend developer working with TypeScript, Node.js and NestJS.

## Stack

- **Languages:** TypeScript, JavaScript, Python
- **Backend:** Node.js, NestJS, Express, REST APIs, PostgreSQL
- **AI:** LLM workflows with the Claude API, retrieval and citation checks
- **Messaging:** Apache Kafka
- **Cloud and tools:** AWS, Docker
- **Front end:** React
- **Scientific computing:** NumPy, SciPy, Matplotlib, Jupyter, Mathematica

## Projects

### [questionnaire-answering-service](https://github.com/Monakairine/questionnaire-answering-service)

**A RAG service that answers customer security questionnaires and backs every answer with a verified quote.**

- **Problem:** Companies answer long Excel questionnaires about security and data handling by searching internal docs, one question at a time. An LLM can draft the answers, but it can also make them up.
- **Solution:** You upload the workbook. A worker retrieves evidence with BM25 from a versioned knowledge base, Claude drafts each answer with quotes, and code checks that every quote really appears in the cited section. An answer without full evidence goes to review instead of being guessed. The result is the completed workbook, an Answer review sheet and a JSON trace.
- **Engineering:** A PostgreSQL job queue with per-question checkpoints lets a failed job resume where it stopped. 252 tests, including integration tests against PostgreSQL, run in CI.
- **Stack:** TypeScript · NestJS · PostgreSQL · Claude API · BM25 · Docker

### [kafka-study](https://github.com/Monakairine/kafka-study)

**Event-driven microservices with Apache Kafka.**

- **Problem:** An HTTP API should accept a request and answer at once, while the slower work happens somewhere else.
- **Solution:** An Express service publishes each request to a Kafka topic and returns a request ID. A NestJS microservice subscribes to the topic in its own consumer group. The full Kafka stack (broker, Schema Registry, REST Proxy and Kafka UI) runs in Docker Compose.
- **Stack:** TypeScript · Node.js · Express · NestJS · Apache Kafka · Docker Compose

### [TwoDipoles](https://github.com/Monakairine/TwoDipoles)

**PhD research in physics at UFMG: reading details below the diffraction limit with near-field light.**

- **Problem:** A conventional optical microscope cannot resolve details smaller than about half the wavelength of light. Many material properties are correlated over much shorter distances, tens of nanometres.
- **Solution:** A model of the light field above a nanoscale source, split into propagating and evanescent waves with the Weyl expansion and solved numerically. It shows that measuring closer than half a wavelength reveals correlation lengths below the diffraction limit.
- **Stack:** Python · NumPy · SciPy · Matplotlib · Fourier analysis · Mathematica

### [Astromatch](https://github.com/Monakairine/Astromatch)

**A swipe-style matching app, built in 2021.**

- Like or dislike profile cards, then see your matches. The React front end talks to a REST API through axios.
- **Stack:** JavaScript · React · styled-components · axios
