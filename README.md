<div align="center">

<table width="100%">
<tr>
<td width="72%" valign="middle">

<p><sub>SOFTWARE DEVELOPMENT · didcksgh</sub></p>
<h1>Chanho Yang</h1>
<h3>Software Developer | Backend &amp; AI Applications</h3>
<p>B.S. in Computer Science<br />Iowa State University · December 2024</p>
<p>I build backend applications with a focus on data integrity, reliable API behavior, and reproducible testing. I am particularly interested in distributed applications, systems programming, and AI-enabled software.</p>

</td>
<td width="28%" valign="middle" align="center">
<img src="https://avatars.githubusercontent.com/u/85587825?v=4" width="160" alt="Chanho Yang GitHub avatar" />
</td>
</tr>
</table>

</div>

## Core Competencies

<table width="100%">
<tr>
<td width="33%" valign="top">
<h3>Backend Engineering</h3>
<p>REST APIs, domain modeling, relational schema design, transaction management, and HTTP client integration.</p>
</td>
<td width="33%" valign="top">
<h3>Software Reliability</h3>
<p>Concurrency control, database constraints, error handling, automated testing, and reproducible local environments.</p>
</td>
<td width="33%" valign="top">
<h3>AI &amp; Computer Science</h3>
<p>Semantic caching, vector similarity, object-oriented design, data structures, algorithms, and state machines.</p>
</td>
</tr>
</table>

## Featured Projects

### [ParkFlow](https://github.com/didcksgh/ParkFlow) — Parking Space Allocation & Management

**Independent project · V3 completed**

A Java/Spring Boot backend that automatically assigns parking spaces and manages vehicle entry, exit, fees, and session history. Evolved from an in-memory console application into a transactional REST service backed by MySQL.

<table width="100%">
<tr>
<td width="25%" align="center"><h2>447</h2><sub>Automated tests</sub></td>
<td width="25%" align="center"><h2>61</h2><sub>MySQL integration tests</sub></td>
<td width="25%" align="center"><h2>0</h2><sub>Test failures / errors</sub></td>
<td width="25%" align="center"><h2>45</h2><sub>Configured parking spaces</sub></td>
</tr>
</table>

**Engineering highlights**

- Implemented deterministic floor- and space-priority allocation, with session-derived availability rather than a separately stored occupancy flag.
- Used lot-level pessimistic locking and transactional service operations to prevent conflicting allocations; reinforced consistency with generated columns and database uniqueness constraints.
- Implemented driver and administrator REST APIs, shared-key access control, structured errors, and bounded HTTP client recovery for ambiguous mutation failures.
- Built a MySQL persistence layer with JPA and Flyway, and verified restart persistence, rollback, competing requests, and containerized local execution.
- Evaluated allocation behavior using a reproducible simulation: at 80% occupancy, the sequential-search baseline averaged 3.60 unsuccessful inspections per arrival. This is a model-based result, not measured real-world congestion reduction.

**Stack:** Java 21 · Spring Boot · Spring Data JPA · MySQL · Flyway · JUnit · Testcontainers · Docker Compose

[Repository](https://github.com/didcksgh/ParkFlow) · [API Contract](https://github.com/didcksgh/ParkFlow/blob/main/docs/api/api-contract.md) · [Allocation Simulation](https://github.com/didcksgh/ParkFlow/blob/main/docs/analysis/allocation-simulation.md) · [Docker Guide](https://github.com/didcksgh/ParkFlow/blob/main/docs/deployment/docker.md)

<sub>Recorded regression result: December 24, 2026. The 61 integration tests are included in the 447 total tests. ParkFlow is a locally deployed prototype, not a production parking or hardware-integrated system.</sub>

---

<table width="100%">
<tr>
<td width="50%" valign="top">
<h3>MedLib — Semantic Cache</h3>
<p><strong>Industry-sponsored academic capstone · Team project</strong></p>
<p>A caching service designed to reduce redundant LLM calls by reusing responses to identical or semantically similar queries.</p>
<ul>
<li>Developed backend caching functionality using exact matching and semantic similarity.</li>
<li>Worked with vector embeddings and ChromaDB to retrieve similar queries.</li>
<li>Exposed cache operations through FastAPI and contributed to continuous integration.</li>
</ul>
<p><sub>Python · FastAPI · ChromaDB · Sentence Transformers · GitHub Actions</sub></p>
<p><em>Completed capstone · Source not publicly available</em></p>
</td>
<td width="50%" valign="top">
<h3>MatchLens — Football Data Backend</h3>
<p><strong>Independent project · Phases 1–2 completed</strong></p>
<p>A backend project designed to ingest football match data and support locally computed statistics.</p>
<ul>
<li>Designed a normalized PostgreSQL schema with data integrity constraints and Flyway migrations.</li>
<li>Implemented an authenticated external API client with DTOs, error handling, and request rate limiting.</li>
<li>Added automated tests for HTTP errors and concurrent rate-limit behavior.</li>
</ul>
<p><sub>Java 21 · Spring Boot · JPA · PostgreSQL · Flyway · JUnit · Docker Compose</sub></p>
<p><em>In development · Data synchronization and statistics endpoints are planned · Private repository</em></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/didcksgh/KONNECT">KONNECT</a> — Real-Time Social Networking</h3>
<p><strong>Academic team project · Android client development</strong></p>
<p>An interest-based social networking application with an Android client and Spring Boot backend.</p>
<ul>
<li>Designed Android client architecture and implemented REST and WebSocket integration.</li>
<li>Managed shared WebSocket connections and asynchronous UI updates for messaging.</li>
<li>Implemented matching, friend requests, profile and chat workflows; collaborated on backend user APIs.</li>
</ul>
<p><sub>Java · Android · Volley · WebSocket · Spring Boot · MySQL</sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/didcksgh/Nigorea">Nigorea</a> — Retail Management System</h3>
<p><strong>Academic team project · Backend development &amp; team coordination</strong></p>
<p>A terminal-based Java application modeling customer purchases, retail operations, and role-specific workflows.</p>
<ul>
<li>Implemented order-history management and sales and inventory reporting.</li>
<li>Developed worker-contract and performance-reporting components.</li>
<li>Coordinated meetings, tracked progress, tested assigned components, and delivered the final demonstration.</li>
</ul>
<p><sub>Java · OOP · File I/O · Team Development</sub></p>
</td>
</tr>
</table>

## Additional Projects

<table width="100%">
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/didcksgh/Smart_Washer">SmartWash</a> — Embedded Control Simulation</h3>
<p>A washing-machine control simulation using a deterministic finite-state machine, simulated sensors and actuators, timeout checks, and fault-aware recovery.</p>
<p><sub>C++ · State Machines · Hardware Abstraction · Diagnostic Logging</sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/didcksgh/coms327">Pokémon World Simulation Engine</a></h3>
<p>A terminal-based game simulation with procedural terrain, Dijkstra pathfinding, min-heap turn scheduling, and data-driven entities.</p>
<p><sub>C · C++ · Algorithms · Priority Queues · Systems Programming</sub></p>
</td>
</tr>
</table>

## Technical Toolkit

**Primary stack**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)
![JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat-square)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)

**Additional languages & frameworks**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F61?style=flat-square)

**Testing, build & infrastructure**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-2496ED?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=flat-square&logo=androidstudio&logoColor=white)

## Current Focus

- Building reliable Java backend services and strengthening database and concurrency fundamentals.
- Improving my understanding of computer networks, operating systems, and secure application design.
- Exploring practical applications of AI, including semantic retrieval and intelligent data services.

---

<table width="100%">
<tr>
<td width="60%" valign="middle">
<h2>Let's Connect</h2>
<p>Open to entry-level software engineering opportunities, professional connections, and collaborative projects.</p>
</td>
<td width="40%" valign="middle" align="center">
<a href="https://www.linkedin.com/in/chanho-yang-120b312a0/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:chanho.yang1226@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://github.com/didcksgh"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</td>
</tr>
</table>

<p align="center"><sub>Layout adapted from the <a href="https://www.gitskins.com/templates/recruiter">Recruiter-ready template</a> by <a href="https://www.gitskins.com">GitSkins</a>.</sub></p>
