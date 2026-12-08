# Michal Kožuch
**Senior Data & AI Engineer** (Big Data, Backend, LLM Applications)

📧 [{{email}}](mailto:{{email}}) | 📱 [SK {{phone}}](tel:{{phone_tel}}){{phone_cz}}\
🔗 [linkedin.com/in/michal-kozuch](https://www.linkedin.com/in/michal-kozuch/) | 💻 [github.com/koyuch](https://github.com/koyuch)  
📄 [github.com/koyuch/cv/blob/main/kozuch_cv.md](https://github.com/koyuch/cv/blob/main/kozuch_cv.md)  
📍 Bratislava / Klokočov, Slovakia / Frýdlant nad Ostravicí, Czechia (primarily seeking remote opportunities)

---

## Summary
Data and Backend Engineer with over 13 years of professional programming expertise, moving towards AI/ML engineering. Builds production data and AI systems: stream and batch processing in Java, Scala, and Python, cloud platforms (AWS, Azure, Kubernetes, Terraform), and backend services. Recent AI work includes an LLM-based chatbot platform for a major European bank (semantic routing, PII anonymization with NER models and Azure OpenAI). Academic background in artificial intelligence and optimization (genetic programming, particle swarm optimization, multi-robot control). Strong background in full-stack development and SQL & NoSQL databases.

---

## Technical Skills

### Programming Languages
- **Primary**: Java, Scala, Python
- **Secondary**: C/C++, C#, PHP, Kotlin, JavaScript
- **Scripting**: Bash, MATLAB, SQL (various dialects like PostgreSQL, MySQL, HiveQL)

### Big Data & Stream Processing
- **Frameworks**: Apache Flink, Kafka Streams, Apache NiFi, Apache Spark
- **Databases**: PostgreSQL, MySQL/MariaDB, Hive, HBase, Redis, SQLite
- **Ecosystem**: Hadoop (HDFS), extensive SQL dialects

### Cloud & Infrastructure
- **Cloud Platforms**: AWS (Terraform, Kinesis, Athena, Lambda, EKS, ECS, EC2, S3, CloudWatch, ...), Azure (AKS)
- **Containerization**: Docker, Kubernetes, Helm
- **CI/CD**: Jenkins, GitHub Actions, GitLab, SonarQube
- **Other**: HashiCorp Vault, Apache Avro, Confluent Schema Registry

### Web Development
- **Backend**: FastAPI, Spring Boot, Flask, Nette, Laravel, Lumen, REST APIs
- **Frontend**: Vue.js, React, HTML5, CSS3 (LESS/SASS), JavaScript/TypeScript, jQuery, PWAs
- **ORMs**: SQLAlchemy, SQLModel, Doctrine ORM

### AI/ML & Data Processing
- **LLM applications**: RAG (LangChain), OpenAI API integration (including Azure OpenAI), semantic routing, LLM-based PII anonymization
- **NLP**: Named Entity Recognition (spaCy, Stanza, HuggingFace Transformers)
- **Data science**: Pandas, NumPy, SciPy
- **Optimization / AI**: Particle Swarm Optimization, genetic programming, evolutionary algorithms
- **MLOps-relevant**: CI/CD, Docker, Kubernetes, Terraform, streaming data pipelines (Flink, Kafka)

### Hardware & Embedded Systems
- Raspberry Pi development, OpenWRT
- Audio hardware integration

### Software Design & Methodologies
- Object-Oriented Programming, Functional Programming
- Stream-based Architecture, Microservices, Domain-Driven Design (DDD)

### Tools & Operating Systems
- **Version Control**: Git
- **Operating Systems**: Linux (Ubuntu, Debian, Arch Linux, Fedora, Amazon Linux, Gentoo, NixOS)

### Networking
- Network design & setup (OSI, TCP/IP)
- Cisco CCNA (previously earned)

---

## Experience

**Key Engineer** | EPAM Systems
(Sep 2025 - Sep 2026) | Remote

*   **Project:** Discovery and Migration for AWS ProServe project for the end client Mimecast (client: Amazon Web Services UK).
*   Designed and implemented automated Python migration solutions for content objects, databases, and metadata during an Azure-to-AWS platform transition.
*   Prepared and maintained infrastructure for the migration platforms (Azure/AWS) using Terraform.
*   Developed and managed Jenkins CI pipelines: Terraform deployments, SonarQube quality checks, linters (ruff, mypy), Terraform validations (fmt, validate, tflint, checkov), testing, Docker image builds, artifact releases, and deployments to AKS, ECS, and Lambda using Terraform and Helm.
*   Implemented error handling, data integrity validation, and monitoring/logging; performed unit testing, performance tuning, and integrity checks.
*   Executed proof-of-concept migrations of small customer datasets (~1 million objects), performed performance testing, and refined processes based on results.
*   Authored migration documentation, runbooks, and knowledge transfer materials; ran knowledge transfer sessions with customer teams.
*   Provided technical support for migrations of up to five customers.

---

**Big Data Developer / Key Engineer** | triviadata
(Sep 2019 - Aug 2025) | Bratislava, Slovakia (Remote)

*   Small big data company focused on stream processing and backend systems; engaged with clients in the telecom, fintech, insurance, banking, and public sectors, utilizing various technology stacks.
*   **Languages & Data Processing:**
    *   Developed solutions using Scala, Java, Python, and various SQL dialects.
    *   Implemented stream processing with Apache Flink, Kafka Streams, and Apache NiFi.
    *   Executed batch processing tasks using Apache Spark.
    *   Managed and queried data in PostgreSQL, Hive, and HBase within Hadoop environments.
    *   Worked in on-premises and cloud environments, primarily AWS (EC2, EKS, Lambda) and Kubernetes on Azure; monitored services via AWS CloudWatch.
*   **Project: Fraud Detection (State Treasury of Slovakia, Jan 2023 - Aug 2025):**
    *   Built a system identifying suspicious companies from public data; incoming transactions are evaluated and flagged into one of 20 predefined risk types.
    *   **Stack:** PostgreSQL, Apache NiFi (API data retrieval and storage), API server for transaction input, computing engine for risk assessment, shared storage for flagged transaction files.
    *   Designed the platform: database architecture, tables, indexes, triggers, and functions; ACID SQL queries; duplicity elimination and table partitioning.
    *   Developed and optimized NiFi pipelines; deployed to the client's production and maintained it, resolving pipeline bugs.
*   **Project: Cloud Data Pipelines POC (Major Local Bank, Jan 2025 - Aug 2025):**
    *   Demo/POC of cloud-based data pipelines, user-friendly for non-technical staff, with encrypted fields.
    *   **Stack:** Kubernetes on AWS EKS, Helm, Kafka, Confluent Schema Registry (Avro), NiFi, Flink (Flink Kubernetes Operator), Java 17, Gradle.
    *   Built Flink jobs: field encryption via HashiCorp Vault, anti-money laundering detection, blocking transactions to receivers on a PostgreSQL blacklist, and per-country transaction aggregation.
    *   Used Flink SQL client/server; set up the build/deploy environment and Kubernetes operator tooling.
*   **Project Highlight (Raiffeisen Bank, Major European Bank - AI Chatbot Development & Deployment, Jan 2024 - Dec 2024):**
    *   **Data Processing & Anonymization:** Engineered logging and PII anonymization pipelines for chatbot data using AWS Kinesis, Athena (with Lambda User Defined Functions).
        *   Initial anonymization employed Named Entity Recognition models (spaCy, Stanza, Huggingface).
        *   Second iteration utilized Azure's OpenAI API for enhanced anonymization.
    *   **Semantic routing & RAG:** Built on top of an existing LangChain-based RAG chatbot; enhanced semantic routing to intelligently invoke internal microservices via API.
    *   **Microservices:** Developed and integrated a FastAPI-based microservice (Python, SQLModel, SQLite) for chatbot backend support.
    *   **Infrastructure:** Managed AWS resources using Terraform, Kubernetes; implemented CI/CD pipelines with GitHub Actions.

---

**IT Consultation & Full-Stack Development** | Freelance
(Mar 2018 - Sep 2019) | Remote, Slovakia

*   Delivered solutions for various web-based projects.
*   **Sample Project:** Developed a product catalog for manufacturers, suppliers & buyers in the electric engineering sector.
    *   Audited existing codebase and project architecture.
    *   Set up a new server and migrated the project.
    *   Utilized PHP 7.1, Lumen, Laravel Framework, MySQL, Vue.js.
    *   Added missing functionality and implemented new features, including migration to Progressive Web Apps (PWA).

---

**Web Developer** | Rapid Data
(Nov 2017 - Aug 2019) | Bratislava, Slovakia (Remote)

*   Full-stack web development using Python 3.7 with the Flask framework.
*   **Technologies:** Flask, MySQL, SQLAlchemy (declarative), Alembic (migrations), NumPy, Pandas, SciPy, RESTful APIs (including RESTless), Marshmallow (serialization), WTForms.
*   Established Docker-based deployment, local, and test environments.
*   Ported R-code base using rpy2; implemented jQuery and SASS on the front-end.
*   Led significant parts of application development from inception, including a major refactor and setting application architecture.
*   Implemented financial analysis algorithms into a functional web application.
*   Mentored junior developers and established common code standards.

---

**Software Engineer** | gde.su (Personal Project Initiative)
(Sep 2016 - Oct 2017)

*   Developed a mobile application for hikers to share their location with family or friends.
*   **Technologies:** Full-stack Kotlin, Android (client), Spring Boot (REST backend).

---

**Backend Web Developer** | odbav.to / Entrydo
(Feb 2017 - Aug 2017) | Ostrava, Czechia (Remote from Slovakia)

*   Contributed to an emerging startup in event management and ticketing systems.
*   Developed the MVP backend (REST API).
*   **Technologies:** PHP 7.1 (with Nette components), Doctrine ORM, MySQL (MariaDB), RabbitMQ (queues), PHPUnit.
*   Utilized GitLab for SW lifecycle management and Heroku/Docker for deployment.
*   Applied principles of Domain-Driven Design (DDD).

---

**Software Developer** | Heureka.cz
(Nov 2012 - Jul 2016) | Liberec, Czechia

*   Full-stack web development for the largest Czech & Slovak e-commerce comparison and marketplace platform.
*   Developed new features and maintained sustainable code, focusing on object-oriented PHP and clean code principles.
*   Extensive work on creating & maintaining REST APIs (e.g., shopping cart API, mobile app support).
*   Implemented user-facing features such as cross-sell, shops nearby, and search by location.
*   Integrated 3rd party APIs: Google Maps, Geocoding services, Facebook API, OpenStreetMap.
*   Worked on a customized LAMP stack (PHP with Nette framework), MySQL, Redis.
*   Migrated JavaScript codebase from Prototype to jQuery.
*   Conducted software testing using PHPUnit (unit, database, HTTP tests).

---

**Customer Fulfillment Administrator** | IBM
(May 2006 - Sep 2011) | Bratislava, Slovakia
*   Provided administrative support for the department.

**Catering Staff** | Flounders House
(Apr 2007 - Oct 2007) | Pensacola Beach, USA

## Education

**Doctor of Philosophy (PhD) in Artificial Intelligence and Biocybernetics** (Not Finished)
Czech Technical University | Prague, Czechia
(2010 - 2012)
*   Projects included: Control of multiple robots in C++, PSO for robot route planning with graphical simulation.

---

**Master of Science (Mgr.) in Computer Science**
Faculty of Mathematics, Physics & Informatics, Comenius University | Bratislava, Slovakia
(2008 - 2011)
*   Thesis: *Use of genetic programming algorithm to design boolean functions* (algorithm programmed in Java).
*   Major: Theory of Information (coding, cryptography, calculus).

---

**Bachelor (Bc.) in Informatics**
Faculty of Informatics & Information Technologies, Slovak Technical University | Bratislava, Slovakia
(2005 - 2009)
*   Thesis: *Minimization of logic gates with use of Particle Swarm Optimization* (algorithm programmed in MatLab).
*   Learned multiple programming paradigms (procedural, OOP, logical, functional).
*   Completed projects in C/C++, C#, Java, SQL.

---

**High School Diploma (Class Specialization in Mathematics)**
Gymnasium Grösslingová 18 | Bratislava, Slovakia
(2001 - 2006)

## Personal Projects

*   **AI development "factory" (in progress):** Self-hosted setup on a Raspberry Pi: Forgejo issue tracker triggers automated AI coding agents (custom Python orchestration) to work on tickets. (Python, Forgejo, LLM agents, Raspberry Pi)
*   **CV Project:** Source code and build system for this curriculum vitae. Uses Pandoc & LaTeX with GitHub Actions to generate a PDF from Markdown.
    *   [github.com/koyuch/cv](https://github.com/koyuch/cv)
*   **think-nix:** Advanced NixOS configurations and utilities for local PC "deployment". (Nix)
    *   [github.com/koyuch/think-nix](https://github.com/koyuch/think-nix)
*   **alsa-relay-bridge:** Integration for Raspberry Pi with Allo Relay Attenuator for ALSA volume control. Enables hardware volume adjustments reflecting in software mixers. (Python, ALSA, Raspberry Pi)
    *   [github.com/koyuch/alsa-relay-bridge](https://github.com/koyuch/alsa-relay-bridge)

## Languages

*   **Slovak:** Native
*   **English:** C1 (Listening, Reading), B2 (Speaking, Writing)
*   **German:** A2 (Listening, Reading), A1 (Speaking, Writing)

## Certifications

**Functional Programming Principles in Scala** - Coursera
(Completed Sep 2019)
*   [Share Link](https://coursera.org/share/ddd0fe923acff2adc808ed2a4f9b0104)
*   [Verify Link](https://www.coursera.org/account/accomplishments/verify/T3QUXJ8K8TUT)

## Driving Licenses

*   B, B1

## Interests & Other

*   Wide mathematical knowledge with strong logical and analytical thinking.
*   Hobbies: Hiking, Barefoot Running, Rock Climbing, Cross-country Skiing, Cycling, Scootering, Asian Martial Arts.
*   Effective communication and interpersonal skills, enhanced by experiences travelling & hiking abroad (USA, Ireland, various European countries).
