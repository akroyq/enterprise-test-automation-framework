# Enterprise CI/CD Quality Architecture & Standard Operating Procedure (SOP)
## Multi-Stage Jenkins CI/CD, Controlled Render Deployments & Automated Quality Gates

---

## 1. 🏛️ Executive Summary & Architecture Principles

In modern enterprise financial and insurance systems, automated testing acts as a **continuous, non-negotiable quality gate** embedded directly within the developer's commit, Pull Request, and release lifecycle.

This document outlines the standard **Jenkins CI/CD architecture**, controlled deployment hooks, and operational SOPs governing the **Enterprise Insurance Claims Platform**.

### Core Architecture Tenets:
1. **Shift-Left Quality Enforcement**: Catch syntax, dependency, schema, and calculation defects within seconds of commit via Maven compile + fast unit tests (`pytest` & `TestNG`).
2. **Controlled Cloud Deployments (`Auto-Deploy = Off`)**: Render services never auto-deploy untested code; **Jenkins triggers Render Deploy Hooks only after upstream quality gates pass**.
3. **Strict Gating Hierarchy**: Fast unit tests execute first; REST Assured API contract/calculation tests run before heavier Selenium Headless Chrome E2E tests.
4. **Zero-Defect Release Gate for P0**: Zero tolerance for calculation regressions, financial discrepancies, or boundary assertion failures.
5. **Human-Gated Production Promotion**: Production releases require explicit human sign-off in Jenkins (`Approve & Deploy`) followed by an automated post-deploy Smoke Sanity Gate.
6. **Stakeholder & Executive Transparency**: Every Jenkins build archives JUnit XML results, interactive ExtentReports 5.x Spark HTML dashboards, and failure screenshots.

---

## 2. 🔀 Branching Strategy & Git Workflow Governance

The repository follows the industry-standard **Environment Branching Strategy** (`feature/*` ➔ `qa` ➔ `main` ➔ `v*` Tag):

```
feature/* ───► PR into 'qa' ───► [Jenkins: enterprise-claims-ci] ───► Unit Pass ───► Deploy QA ───► API + UI Gates
                                                                                                         │
                                                                                              [QA Lead Sign-Off]
                                                                                                         │
                                                                                                         ▼
                                  Merge 'qa' into 'main' ───► Tag 'v*.*.*' ───► [Jenkins: enterprise-claims-prod]
                                                                                 (Pre-Flight ➔ Human Gate ➔ Prod ➔ Smoke)
```

### Branch & Tag Roles:
| Ref / Branch | Role | Target Environment | Triggered Jenkins Job |
| :--- | :--- | :--- | :--- |
| `feature/*`, `bugfix/*` | Developer feature work (branched from `qa`) | Local (`http://127.0.0.1:8000`) | None (local pre-flight) |
| `qa` | Integration & QA testing branch | `https://insurance-claims-demo.onrender.com` | `enterprise-claims-ci` (GitHub Webhook) |
| `main` | Release-ready trunk | Production candidate | Promoted via SemVer tags |
| `refs/tags/v*` | Versioned Production release (e.g., `v1.3.0`) | `https://insurance-claims-prod.onrender.com` | `enterprise-claims-prod` (GitHub Webhook) |

### Commit Message Standard:
* Adhere to Conventional Commits: `feat:`, `fix:`, `test:`, `refactor:`, `chore:`, `ci:`.

---

## 3. 🔄 Jenkins CI/CD Pipeline Architecture (3 Dedicated Jobs)

All CI/CD automation runs on a dedicated **Jenkins Controller on AWS EC2** (`t3.micro`, Ubuntu 24.04 LTS, Nginx + Let's Encrypt HTTPS, OpenJDK 21, Maven 3.8.7, Python 3.12, Headless Chrome), triggered automatically by GitHub Webhooks (`/github-webhook/`).

```mermaid
flowchart TD
    subgraph CI ["🧪 Job 1: enterprise-claims-ci (Jenkinsfile | Branch: */qa)"]
        A[Push / Merge to 'qa'] --> B[Stage 1: Maven Build & Compile]
        B --> C[Stage 2: Fast Unit Tests - pytest + TestNG]
        C -->|Pass| D[Stage 3: Trigger RENDER_QA_DEPLOY_HOOK & Poll /docs]
        D --> E[Stage 4: REST Assured API Suite on Live QA]
        E --> F[Stage 5: Headless Chrome UI Suite on Live QA]
        F --> G[Post: Archive ExtentReports & JUnit XML]
    end

    subgraph PROD ["🚀 Job 2: enterprise-claims-prod (Jenkinsfile.prod | Tags: refs/tags/v*)"]
        P1[Push Release Tag v*.*.*] --> P2[Stage 1: Verify Build & Compile]
        P2 --> P3[Stage 2: QA Pre-Flight API Verification]
        P3 --> P4[Stage 3: 🛑 Human Approval Gate - sumansingh]
        P4 -->|Approved| P5[Stage 4: Trigger RENDER_PROD_DEPLOY_HOOK & Poll /docs]
        P5 --> P6[Stage 5: Production Smoke Sanity Gate - API & UI]
    end

    subgraph NIGHTLY ["🌙 Job 3: enterprise-claims-nightly (Jenkinsfile.nightly | Cron: 0 0 * * *)"]
        N1[Daily 00:00 UTC / 05:30 IST] --> N2[Stage 1: Poll Live QA /docs]
        N2 --> N3[Stage 2: Nightly API Regression]
        N3 --> N4[Stage 3: Nightly Headless Chrome UI Regression]
    end
```

### 3.1 Job 1: `enterprise-claims-ci` ([`Jenkinsfile`](Jenkinsfile))
* **Branch Specifier**: `*/qa` (triggered via GitHub Webhook).
* **Stages**:
  1. **Checkout & Build Modules**: `mvn clean test-compile -B -f automation/pom.xml` across `automation-core`, `api-restassured`, and `ui-selenium`.
  2. **Unit Tests (Python & Java Core)**: Runs `pytest demo-app/test_app_unit.py -v` inside `.venv` and `mvn test -B -f automation/pom.xml -pl automation-core`.
  3. **Deploy & Verify QA Environment**: Triggers `RENDER_QA_DEPLOY_HOOK` (if configured in Jenkins Credentials) only after Stage 2 passes, waits 15s, and polls `/docs` up to 180s.
  4. **REST Assured API Suite (QA)**: Executes full API regression against `TARGET_QA_URL`.
  5. **Selenium UI Suite (QA Headless Chrome)**: Executes E2E UI tests in Headless Chrome (controlled by `RUN_UI_TESTS` parameter).

### 3.2 Job 2: `enterprise-claims-prod` ([`Jenkinsfile.prod`](Jenkinsfile.prod))
* **Branch / Tag Specifier**: `refs/tags/v*` (with **Lightweight checkout** disabled so tag refs resolve cleanly).
* **Stages**:
  1. **Verify Build & Compile**: Clean Maven test-compile for the tagged release.
  2. **QA Pre-Flight Verification**: Executes `api-restassured` against QA (skippable via `RUN_QA_PREFLIGHT` for emergency rollbacks).
  3. **Human Approval Gate**: Pauses up to 24 hours via Jenkins `input` step; restricted to `submitter: 'sumansingh'` (`Approve & Deploy`).
  4. **Production Deploy & Health Check**: Triggers `RENDER_PROD_DEPLOY_HOOK` via Jenkins Credentials and polls Production `/docs` up to 180s.
  5. **Production Smoke Sanity Gate**: Runs `testng-smoke.xml` for both `api-restassured` and `ui-selenium` against live Production.

### 3.3 Job 3: `enterprise-claims-nightly` ([`Jenkinsfile.nightly`](Jenkinsfile.nightly))
* **Schedule**: Automated daily at `00:00 UTC` (`05:30 AM IST`) via `cron('0 0 * * *')`.
* **Stages**:
  1. **Resolve QA Environment**: Wakes up and polls Render QA `/docs` up to 90s.
  2. **Nightly API Regression**: Runs `api-restassured` (`testng.xml` or `testng-smoke.xml`).
  3. **Nightly UI Regression (Chrome Headless)**: Runs `ui-selenium` in Headless Chrome.

---

## 4. 🎯 Quality Gates & SLA Benchmarks

| Quality Gate | Measurement / Rule | Target SLA |
| :--- | :--- | :--- |
| **1. Build & Unit Gate** | Maven compile + Python `pytest` + Java Core `TestNG` | 100% Pass (< 30s unit execution) |
| **2. API Calculation SLA** | REST Assured settlement & boundary tests | 100% Pass (0 calculation defects) |
| **3. UI E2E Journey SLA** | Selenium Headless Chrome regression | 0 P0/P1 failures |
| **4. Flakiness Mitigation** | `IRetryAnalyzer` + `IAnnotationTransformer` | Up to 2 automatic retries |
| **5. Build Retention** | Jenkins `buildDiscarder` (`numToKeepStr: '10'`) | Last 10 builds + ExtentReports archived |

---

## 5. ☁️ Cloud Environments & Render Integration

The application (`demo-app/app.py`, FastAPI + Uvicorn + SQLite `claims.db`) runs across two isolated **Render.com** services:

| Environment | Service Name | Base URL | Swagger Docs | Deploy Control |
| :--- | :--- | :--- | :--- | :--- |
| **QA / Testing** | `insurance-claims-demo` | `https://insurance-claims-demo.onrender.com` | `/docs` | `Auto-Deploy = Off` ➔ Triggered by `RENDER_QA_DEPLOY_HOOK` |
| **Production** | `insurance-claims-prod` | `https://insurance-claims-prod.onrender.com` | `/docs` | `Auto-Deploy = Off` ➔ Triggered by `RENDER_PROD_DEPLOY_HOOK` after Human Approval |

### Required Jenkins Credentials (`Manage Jenkins ➔ Credentials ➔ Global`):
* `RENDER_QA_DEPLOY_HOOK` (**Secret text**): Render Deploy Hook URL for `insurance-claims-demo`.
* `RENDER_PROD_DEPLOY_HOOK` (**Secret text**): Render Deploy Hook URL for `insurance-claims-prod`.

---

## 6. 🛠️ Standard Operating Procedures (SOP)

### SOP-01: Local Pre-Flight Check (Before Pushing)
```powershell
# 1. Run Python FastAPI unit tests
python -m pytest demo-app/test_app_unit.py -v

# 2. Verify Maven compilation across all Java modules
mvn clean test-compile -f automation/pom.xml

# 3. Run API tests locally (with demo-app running on port 8000)
mvn test -f automation/pom.xml -pl api-restassured -am
```

### SOP-02: Investigating a Jenkins Build Failure
1. Open the failed build in Jenkins (`https://jenkins-tavo.duckdns.org/`).
2. Inspect **Console Output** or **Pipeline Overview / Stages** to identify the failing stage.
3. Open **Build Artifacts** to inspect `ExtentReport.html`, Surefire XML/logs, and failure screenshots.

### SOP-03: Releasing & Rolling Back Production
* **New Release**:
  ```powershell
  git checkout main
  git pull origin main
  git tag -a v1.3.1 -m "Release v1.3.1"
  git push origin v1.3.1
  ```
  Approve Stage 3 (`Approve & Deploy`) in `enterprise-claims-prod`.
* **Fast Rollback**:
  * Push or re-run `enterprise-claims-prod` on the previous known-good tag (e.g., `v1.3.0`), or use **Rollback** in the Render Dashboard.

---

## 7. 📂 Key Files & Repository Reference

| File Path | Description |
| :--- | :--- |
| [`Jenkinsfile`](Jenkinsfile) | Main CI/QA pipeline (`enterprise-claims-ci`): Build, Unit Tests, Controlled QA Deploy, API & UI Gates. |
| [`Jenkinsfile.prod`](Jenkinsfile.prod) | Production Release pipeline (`enterprise-claims-prod`): QA Pre-Flight, Human Approval, Prod Deploy & Smoke Gate. |
| [`Jenkinsfile.nightly`](Jenkinsfile.nightly) | Scheduled Nightly regression (`enterprise-claims-nightly`): API + Headless Chrome UI. |
| [`demo-app/app.py`](demo-app/app.py) | FastAPI microservice + Web UI with SQLite (`claims.db`) persistence. |
| [`demo-app/test_app_unit.py`](demo-app/test_app_unit.py) | Fast Python `pytest` unit test suite. |
| [`automation/pom.xml`](automation/pom.xml) | Parent Maven aggregator POM (`automation-core`, `api-restassured`, `ui-selenium`). |
| [`README.md`](README.md) | Project overview and local test execution guide. |
| [`STRATEGY_DOCUMENT.md`](STRATEGY_DOCUMENT.md) | Enterprise quality strategy, risk matrix, and governance model. |
