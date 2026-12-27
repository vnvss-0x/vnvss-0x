<div align="center">

# Anass Makhlouk

**AI / MLOps & Backend Engineer** · Casablanca, Morocco  
Final-Year Master's Student in Distributed Systems & AI (ENSET Mohammedia)

<p>
  <a href="https://www.linkedin.com/in/anass-makhlouk/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:anass.makhlouk@outlook.com">
    <img src="https://img.shields.io/badge/Email-1F4E79?style=flat-square&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

</div>

---

```yaml
# whoami.yml
status: Final-year Master's student (Distributed Systems & AI, ENSET Mohammedia)
focus:
  - Applied AI (Hybrid RAG, LangGraph, Multi-Agent Systems, LLM Security)
  - MLOps & Observability (MLflow, CML, A/B Testing, Prometheus, Grafana)
  - Backend & Distributed Systems (Java Spring Boot, FastAPI, Kafka, Redis, Keycloak)
seeking: 4–6 month PFE internship (February 2027)
location: Casablanca, Morocco
```

---

## How I Think About Systems

I don't treat AI models as standalone notebooks. Every system I build connects three layers:

```mermaid
flowchart LR
    A["Applied AI & Agents<br/>Hybrid RAG · LangGraph · Security"] --> B["Backend & Distributed Core<br/>Spring Boot · FastAPI · Kafka · Keycloak"]
    B --> C["MLOps & Reliability<br/>Docker · CI/CD · MLflow · Prometheus"]
```

---

## Core Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,python,fastapi,postgres,redis,kafka,docker,githubactions,prometheus,grafana" alt="Tech Stack"/>
</div>

<br/>

| Layer | Technologies |
| :--- | :--- |
| **AI, NLP & Agents** | Python, Scikit-learn, PyTorch, Hybrid RAG (BM25 + vector), LangChain, LangGraph, pgvector, ChromaDB |
| **MLOps & DevOps** | Docker, Docker Compose, GitHub Actions, CML, MLflow, Prometheus, Grafana, SonarQube, Trivy |
| **Backend & Security** | Java 21, Spring Boot (Data JPA, Security), FastAPI, REST APIs, Apache Kafka, Redis, PostgreSQL, Keycloak (OAuth2/OIDC, RBAC), k6 |

---

## Selected Projects

| Project | Domain | Focus |
| :--- | :--- | :--- |
| **RAG Agent Defense Benchmark** | AI Security | Evaluating defenses against indirect prompt injection |
| **RecSys & A/B Platform** | MLOps | Multi-model serving, traffic splitting & auto-promotion |
| **Multi-Agent RFP Analyzer** | Agentic AI | Public tender parsing with Human-in-the-Loop review |

<details>
<summary><b>01. Defense Evaluation Against Indirect Prompt Injection (Tool-Using RAG Agent)</b></summary>
<br/>

- **Setup:** Simulated tool-using RAG agent evaluated against a contaminated document corpus alongside legitimate tasks (direct and adaptive attacks).
- **Defenses compared (isolated & combined):** input filtering, instruction/data channel separation, and output validation.
- **Evaluation:** Measured security vs. utility trade-offs across 4 metrics — attack success rate, false positives on legitimate content, task degradation, and latency overhead.
- **Stack:** `Python` · `LangGraph` · `FastAPI` · `pgvector / ChromaDB` · `Docker`

</details>

<details>
<summary><b>02. Recommendation Engine & A/B Testing Platform</b></summary>
<br/>

- **Modeling & Serving:** Compared 3 algorithms (collaborative, content-based, hybrid) tracked in MLflow and served simultaneously via containerized FastAPI.
- **Experimentation:** Dynamic traffic-splitting A/B test (simulated environment) with automated model promotion driven by CTR/conversion metrics.
- **Industrialization:** CI/CD via GitHub Actions + CML, automated PyTest suite, and real-time latency / HTTP error monitoring with Prometheus & Grafana.
- **Stack:** `Python` · `Scikit-learn` · `FastAPI` · `Docker` · `MLflow` · `CML` · `PyTest` · `GitHub Actions` · `Prometheus` · `Grafana`

</details>

<details>
<summary><b>03. Multi-Agent RFP / Technical Specification Analyzer</b></summary>
<br/>

- **Workflow:** Orchestrated specialized agents for requirement extraction, coverage verification via RAG (ChromaDB), and risk/blocker synthesis on public tender documents.
- **Governance:** Integrated a Human-in-the-Loop validation step prior to exporting the compliance matrix.
- **Stack:** `Python` · `LangGraph` · `FastAPI` · `ChromaDB` · `React.js` · `Docker Compose`

</details>

---

## Certifications

<p align="left">
  <img src="https://badgen.net/badge/Oracle/Java%20SE%2021%20Developer%20OCP/ED8B00" alt="Oracle Java SE 21 Developer OCP"/>
  <img src="https://badgen.net/badge/OCI/Generative%20AI%20Professional%20(In%20Progress)/F80000" alt="OCI Generative AI Professional"/>
  <img src="https://badgen.net/badge/Cisco/Linux%20Essentials/1BA0D7" alt="Cisco Linux Essentials"/>
  <img src="https://badgen.net/badge/Cisco/Python%20Essentials%201%20%26%202/1BA0D7" alt="Cisco Python Essentials"/>
</p>

- **Oracle Certified Professional — Java SE 21 Developer**
- **OCI Generative AI Professional** — Oracle *(in progress)*
- **Linux Essentials & Linux Unhatched** — Cisco
- **Python Essentials 1 & 2** — Cisco

---

<sub>Open to PFE opportunities in AI, MLOps, or Backend Engineering · <a href="mailto:anass.makhlouk@outlook.com">anass.makhlouk@outlook.com</a> · <a href="https://www.linkedin.com/in/anass-makhlouk/">LinkedIn</a></sub>
