# Hi, I'm Taha İlhan 👋

Final-year **Software Engineering** student at **İstanbul Nişantaşı University** (100% English, GPA **3.45/4.00**), building reliable backend APIs, full-stack web & mobile applications, ML microservices, and observable CI/CD infrastructure.

- 🎯 **Seeking a full-time Software Engineering Internship** from **January 25 to May 7, 2027** (14 weeks, university-insured) — open to Backend, Full-Stack, General Software Engineering, Cloud/DevOps, and Data/ML roles.
- 🏗️ Comfortable across **Java 17**, **Python (FastAPI / scikit-learn)**, **PHP (Laravel)**, **JavaScript (React / React Native)**, **PostgreSQL / MySQL**, **Docker**, and **GitHub Actions + Prometheus / Grafana / Loki**.
- 🌍 **Languages:** Turkish (Native) · English (Professional Working Proficiency)
- 📍 **Location:** Istanbul, Türkiye

---

## Tech Stack

**Languages & Backend**  
![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Python](https://img.shields.io/badge/Python_3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PHP](https://img.shields.io/badge/PHP_8.4-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel_13-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)

**Frontend, Mobile & ML**  
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native_Expo-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

**Databases, DevOps & Observability**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

## Featured Projects

### 1. [FinSight & BankPilot](https://github.com/saadi-chehd/FinSight) — Polyglot SME Cash-Flow & Financial Intelligence Platform
*Graduation project (co-developed equally with a teammate; 18/25 commits authored)*
- **Architecture:** 4 runtime subsystems across 224 files — **Java 17 REST APIs & JDBC engine** with **PostgreSQL 18.6** and **Flyway (`V1`–`V6`)**, **Python 3.14 / FastAPI / scikit-learn** ML forecasting microservice, **React 19 (Vite)** web dashboard, and **React Native (Expo)** mobile companion.
- **ML Forecasting Impact:** Causal invoice-aware ensemble (`ensemble_ml`) with 80%/95% split-conformal prediction intervals reduced MAE vs. naive baseline by **33.95% at 7d** and **52.32% at 30d** on canonical `FS1-20261018` (`N = 1,008` SME-origin pairs).
- **Financial & Security Engineering:** Exact 2-decimal monetary arithmetic across all stacks (`NUMERIC(19,2)`, `BigDecimal`, `BigInt`, `Decimal`), row-locked idempotent payments (`SELECT ... FOR UPDATE`), `REPEATABLE_READ` what-if scenario simulations, deny-by-default auth (BCrypt + SHA-256 Bearer sessions), multi-tenant RBAC (`SME_OWNER` / `BANK_ANALYST`), and an evidence-grounded **BankPilot AI Analyst Copilot**.
- **Verification:** **327/327 passing automated tests** (161 Java/PostgreSQL, 61 Python/FastAPI/ML, 55 React/Vitest, 50 React Native/Jest) plus a live multi-service end-to-end smoke check.

### 2. [Laravel E-Commerce Observability & CI/CD Stack](https://github.com/tahailhan/esof401-laravel-ecommerce)
*Individual DevOps, containerization, and observability engineering project*
- **Containerization:** Multi-stage **3-stage `Dockerfile`** (`node:22-alpine` -> `php:8.4-cli` -> `php:8.4-apache` with `HEALTHCHECK`) and **6-service Docker Compose** stack (App, MySQL, Prometheus, Loki, Promtail, Grafana).
- **CI/CD Automation:** **3-stage GitHub Actions** pipeline (build assets -> Pest automated tests -> Buildx container publish to **GHCR**) with **5/5 green runs**.
- **Monitoring & Logging:** Custom `GET /metrics` Prometheus exporter (5s scrape), **3 Prometheus alert rules** (`LaravelAppDown`, 5xx error rate, P95 latency > 250ms), auto-provisioned **9-panel Grafana dashboard**, and structured JSON logs shipped via **Promtail** into **Grafana Loki 3.x**.

### 3. [Laravel MVC E-Commerce Platform](https://github.com/tahailhan/laravel_project)
*Individual full-stack PHP/Laravel & MySQL application*
- **Backend & Data Model:** Designed **7 Eloquent models** (`User`, `Role`, `Category`, `Product`, `Cart`, `Order`, `OrderItem`) and **12 relational migrations** with foreign-key constraints in **Laravel 13** and **MySQL**.
- **Access Control & Checkout:** Built custom `RoleMiddleware` (`role:admin`) protecting full admin CRUD & order management workflows, plus storefront cart and real-time stock-validated checkout.

---

## Connect

- **LinkedIn:** [linkedin.com/in/taha-ilhan](https://www.linkedin.com/in/taha-ilhan)
- **Email:** tahailhan201@gmail.com
