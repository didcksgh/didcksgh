<p align="right">
  <b>한국어</b> | <a href="./README.en.md">English</a>
</p>

<div align="center">

<table width="100%">
<tr>
<td width="72%" valign="middle">

<p><sub>SOFTWARE DEVELOPMENT · didcksgh</sub></p>
<h1>양찬호 (Chanho Yang)</h1>
<h3>소프트웨어 개발자 | 백엔드 및 AI 응용 개발</h3>
<p>Iowa State University · 컴퓨터과학 학사 (B.S. in Computer Science)<br />2024년 12월 졸업</p>
<p>데이터 무결성, 안정적인 API 동작, 재현 가능한 테스트를 중시하며 백엔드 애플리케이션을 개발합니다. 분산 애플리케이션, 시스템 프로그래밍, AI 활용 소프트웨어에 관심이 있습니다.</p>

</td>
<td width="28%" valign="middle" align="center">
<img src="https://avatars.githubusercontent.com/u/85587825?v=4" width="160" alt="양찬호 GitHub 프로필 이미지" />
</td>
</tr>
</table>

</div>

## 핵심 역량

<table width="100%">
<tr>
<td width="33%" valign="top">
<h3>백엔드 개발</h3>
<p>REST API, 도메인 모델링, 관계형 데이터베이스 스키마 설계, 트랜잭션 관리, HTTP 클라이언트 연동</p>
</td>
<td width="33%" valign="top">
<h3>소프트웨어 안정성</h3>
<p>동시성 제어, 데이터베이스 제약 조건, 예외 처리, 자동화 테스트, 재현 가능한 로컬 실행 환경 구축</p>
</td>
<td width="33%" valign="top">
<h3>AI 및 컴퓨터과학</h3>
<p>시맨틱 캐싱, 벡터 유사도, 객체지향 설계, 자료구조 및 알고리즘, 상태 머신</p>
</td>
</tr>
</table>

## 주요 프로젝트

### [ParkFlow](https://github.com/didcksgh/ParkFlow) — 주차 공간 자동 배정 및 관리 시스템

**개인 프로젝트 · V3 개발 완료**

차량 입차 시 주차 공간을 자동으로 배정하고 입·출차, 주차 요금, 이용 이력을 관리하는 Java/Spring Boot 기반 백엔드 시스템입니다. 인메모리 콘솔 애플리케이션에서 MySQL과 트랜잭션을 기반으로 동작하는 REST API 서비스로 발전시켰습니다.

<table width="100%">
<tr>
<td width="25%" align="center"><h2>447</h2><sub>자동화 테스트</sub></td>
<td width="25%" align="center"><h2>61</h2><sub>MySQL 통합 테스트</sub></td>
<td width="25%" align="center"><h2>0</h2><sub>테스트 실패 및 오류</sub></td>
<td width="25%" align="center"><h2>45</h2><sub>설정된 주차 공간</sub></td>
</tr>
</table>

**주요 구현 및 기술적 성과**

- 층과 주차면 번호의 우선순위에 따라 주차 공간을 일관되게 배정하고, 별도의 점유 상태를 저장하지 않고 주차 세션을 기준으로 이용 가능 여부를 판단하도록 설계했습니다.
- 주차장 단위의 비관적 락(Pessimistic Lock)과 서비스 계층의 트랜잭션을 적용하여 동시 요청에 따른 배정 충돌을 방지하고, 생성 컬럼(Generated Column)과 UNIQUE 제약 조건으로 데이터 일관성을 보장하도록 설계했습니다.
- 운전자 및 관리자용 REST API, 공유 키 기반 접근 제어, 일관된 오류 응답을 구현했으며, 상태 변경 요청의 처리 결과가 불명확한 경우 HTTP 클라이언트의 복구 동작을 제한하도록 설계했습니다.
- JPA와 Flyway를 활용하여 MySQL 영속성 계층을 구축하고, 재시작 후 데이터 유지, 트랜잭션 롤백, 동시 요청 처리 및 컨테이너 기반 로컬 실행을 검증했습니다.
- 재현 가능한 시뮬레이션으로 주차 공간 탐색 방식을 분석했습니다. 점유율 80%에서 기존 순차 탐색 방식은 차량당 평균 3.60회의 실패한 주차면 탐색을 기록했습니다. 해당 수치는 시뮬레이션 결과이며 실제 주차장 혼잡도 감소를 측정한 결과는 아닙니다.

**기술 스택:** Java 21 · Spring Boot · Spring Data JPA · MySQL · Flyway · JUnit · Testcontainers · Docker Compose

[저장소](https://github.com/didcksgh/ParkFlow) · [API 명세서](https://github.com/didcksgh/ParkFlow/blob/main/docs/api/api-contract.md) · [배정 시뮬레이션](https://github.com/didcksgh/ParkFlow/blob/main/docs/analysis/allocation-simulation.md) · [Docker 실행 가이드](https://github.com/didcksgh/ParkFlow/blob/main/docs/deployment/docker.md)

<sub>테스트 결과 기준: 2026년 12월 24일. MySQL 통합 테스트 61개는 전체 테스트 447개에 포함됩니다. ParkFlow는 로컬 환경에서 실행되는 프로토타입으로, 실제 주차장 운영 환경에 배포되거나 하드웨어와 연동된 시스템은 아닙니다.</sub>

---

<table width="100%">
<tr>
<td width="50%" valign="top">
<h3>MedLib — LLM 캐싱 시스템</h3>
<p><strong>기업 연계 산학협력 캡스톤 · 팀 프로젝트</strong></p>
<p>동일하거나 의미적으로 유사한 질의의 기존 응답을 재사용하여 불필요한 LLM API 호출을 줄이기 위한 캐싱 서비스입니다.</p>
<ul>
<li>완전 일치(Exact Cache) 및 의미적 유사도(Semantic Cache)를 활용한 백엔드 캐싱 기능 개발에 참여했습니다.</li>
<li>벡터 임베딩과 ChromaDB를 활용한 유사 질의 검색 기능 개발에 참여했습니다.</li>
<li>FastAPI 기반 캐시 API 구현 및 지속적 통합(CI) 환경 구축에 기여했습니다.</li>
</ul>
<p><sub>Python · FastAPI · ChromaDB · Sentence Transformers · GitHub Actions</sub></p>
<p><em>프로젝트 완료 · 소스 코드 비공개</em></p>
</td>
<td width="50%" valign="top">
<h3>MatchLens — 축구 데이터 백엔드</h3>
<p><strong>개인 프로젝트 · Phase 1–2 완료</strong></p>
<p>외부 축구 경기 데이터를 수집하고 자체 통계 산출을 지원하도록 설계한 백엔드 프로젝트입니다.</p>
<ul>
<li>데이터 무결성 제약 조건을 포함한 정규화된 PostgreSQL 스키마를 설계하고 Flyway 마이그레이션을 구성했습니다.</li>
<li>인증, DTO, 예외 처리, 요청 빈도 제한(Rate Limiting)을 포함한 외부 API 클라이언트를 구현했습니다.</li>
<li>HTTP 오류와 동시 요청 환경의 요청 빈도 제한 동작을 검증하는 자동화 테스트를 작성했습니다.</li>
</ul>
<p><sub>Java 21 · Spring Boot · JPA · PostgreSQL · Flyway · JUnit · Docker Compose</sub></p>
<p><em>개발 중 · 데이터 동기화 및 통계 API 구현 예정 · 비공개 저장소</em></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/didcksgh/KONNECT">KONNECT</a> — 실시간 소셜 네트워킹 애플리케이션</h3>
<p><strong>학부 팀 프로젝트 · Android 클라이언트 개발</strong></p>
<p>Android 클라이언트와 Spring Boot 백엔드로 구성된 관심사 기반 소셜 네트워킹 애플리케이션입니다.</p>
<ul>
<li>Android 클라이언트 구조를 설계하고 REST API 및 WebSocket 연동을 구현했습니다.</li>
<li>실시간 메시징을 위한 공유 WebSocket 연결과 비동기 UI 갱신을 구현했습니다.</li>
<li>사용자 매칭, 친구 요청, 프로필 및 채팅 기능을 구현하고 백엔드 사용자 API 개발에 협업했습니다.</li>
</ul>
<p><sub>Java · Android · Volley · WebSocket · Spring Boot · MySQL</sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/didcksgh/Nigorea">Nigorea</a> — 소매점 운영 관리 시스템</h3>
<p><strong>학부 팀 프로젝트 · 백엔드 개발 및 팀 일정 조율</strong></p>
<p>고객 구매, 매장 운영 및 사용자 역할별 업무를 모델링한 터미널 기반 Java 애플리케이션입니다.</p>
<ul>
<li>주문 이력 관리와 매출 및 재고 보고 기능을 구현했습니다.</li>
<li>직원 계약 관리 및 업무 실적 보고 기능을 개발했습니다.</li>
<li>팀 회의와 개발 진행 상황을 조율하고 담당 기능의 테스트 및 최종 시연을 수행했습니다.</li>
</ul>
<p><sub>Java · OOP · File I/O · Team Development</sub></p>
</td>
</tr>
</table>

## 기타 프로젝트

<table width="100%">
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/didcksgh/Smart_Washer">SmartWash</a> — 임베디드 제어 시뮬레이션</h3>
<p>결정적 유한 상태 머신(FSM), 가상 센서 및 액추에이터, 타임아웃 검사와 장애 발생 시 복구 로직을 활용한 세탁기 제어 시뮬레이션입니다.</p>
<p><sub>C++ · State Machines · Hardware Abstraction · Diagnostic Logging</sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/didcksgh/coms327">Pokémon World Simulation Engine</a></h3>
<p>절차적 지형 생성, 다익스트라 최단 경로 탐색, 최소 힙 기반 턴 스케줄링 및 데이터 기반 엔티티 처리를 구현한 터미널 게임 시뮬레이션입니다.</p>
<p><sub>C · C++ · Algorithms · Priority Queues · Systems Programming</sub></p>
</td>
</tr>
</table>

## 기술 스택

**주력 기술**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)
![JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat-square)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)

**기타 사용 경험이 있는 언어 및 프레임워크**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F61?style=flat-square)

**테스트 · 빌드 · 개발 환경**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-2496ED?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=flat-square&logo=androidstudio&logoColor=white)

## 현재 학습 및 개발 방향

- 안정적인 Java 백엔드 서비스 개발과 데이터베이스 및 동시성 제어에 대한 이해 심화
- 컴퓨터 네트워크, 운영체제 및 안전한 애플리케이션 설계에 대한 기초 역량 강화
- 시맨틱 검색 및 지능형 데이터 서비스를 포함한 실용적인 AI 활용 기술 탐구

---

<table width="100%">
<tr>
<td width="60%" valign="middle">
<h2>연락처</h2>
<p>신입 소프트웨어 개발 직무, 개발자 교류 및 협업 프로젝트에 관심이 있습니다.</p>
</td>
<td width="40%" valign="middle" align="center">
<a href="https://www.linkedin.com/in/chanho-yang-120b312a0/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:chanho.yang1226@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://github.com/didcksgh"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</td>
</tr>
</table>

<p align="center"><sub>레이아웃은 <a href="https://www.gitskins.com">GitSkins</a>의 <a href="https://www.gitskins.com/templates/recruiter">Recruiter-ready 템플릿</a>을 기반으로 구성했습니다.</sub></p>
