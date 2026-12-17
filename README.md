<p align="center">
  <img src="assets/profile.jpg" width="180" alt="Wasif Ul Islam Shah">
</p>

# 👋 Hi, I'm Wasif Ul Islam Shah

## 🧠 Senior AI Solutions Architect | Agentic AI | AI Governance | Technical Leadership | PMP® | PMI-CPMAI™

I'm a **Senior AI Solutions Architect** with **15+ years in software engineering**, including **5+ years in Rust and distributed systems**, building **secure, governed, production-ready agentic AI**.

I co-architected the agentic infrastructure behind **[myndlab.ai](https://myndlab.ai)** and architected its **mobile app generation module**, contributed to the **Java-to-Rust migration of Botim (150M+ users)**, cut website launch time **from 90 days to 3** at Intagent, and built two open-source platforms, **[WindOps AI](https://github.com/wasif1024/windops-ai)** and **[FacilityOps AI](https://github.com/wasif1024/facilityops)**.

I'm **PMP®** and **PMI-CPMAI™** certified, with **PgMP®** course training completed. Based in Pakistan and **open to relocation**.

---

## 🤖 Featured AI Projects

### 🌬️ **[WindOps AI](https://github.com/wasif1024/windops-ai)** — Multi-agent wind turbine maintenance platform (2026)
> An open-source, multi-tenant reference platform that detects turbine faults, investigates them with AI agents and drafts work orders for human approval, running on simulated turbine data

<p align="center">
  <img src="https://raw.githubusercontent.com/wasif1024/windops-ai/main/docs/assets/demo-video.gif" width="100%" alt="WindOps AI demo: the live turbine fleet and an alarm, the agent team investigating a gearbox fault with frozen evidence, the agent's draft work order and its policy check, a manager's approval, and the hash-chained audit trail.">
</p>
<p align="center"><sub>One gearbox fault in five steps: alarm, agent investigation, draft work order, a manager's decision and the audit trail (synthetic data).</sub></p>

- Designed a **supervisor and five specialist agents** on **Claude, LangGraph and Deep Agents**, with durable, resumable runs, allowlisted **MCP** tools and findings that must cite the evidence retrieved.
- Enforced **human approval at five independent layers**, so agents can draft but never submit or approve.
- Architected **23 Python microservices** with gRPC, mutual TLS, transactional outbox events and PostgreSQL row-level security, deployed to **AKS** from **Bicep** behind a WAF with signed images and Entra Workload ID.
- Planned and delivered it in **15 phases**, each closed by an exit gate, with a risk register and 67 decision records.
- Created **130 versioned agent evaluation scenarios** and **3,400+ automated tests**, and produced an **AI governance pack** (AI policy, impact assessments, system cards) mapped to **ISO/IEC 42001** and the **NIST AI RMF**.

---

### 🏢 **[FacilityOps AI](https://github.com/wasif1024/facilityops)** — Enterprise agentic AI on Microsoft Foundry
> A multimodal, trilingual maintenance-intake system with deterministic safety controls, PII protection and human-in-the-loop workflows

<p align="center">
  <img src="https://raw.githubusercontent.com/wasif1024/facilityops/main/docs/images/demo.gif" width="100%" alt="FacilityOps AI demo: a tenant's request is redacted, checked and classified into a work order; a facility manager reviews a cited AI incident plan, approval is blocked by an expired gas permit, and the decision trail shows every check, model call and decision.">
</p>
<p align="center"><sub>70-second walkthrough of the running app (synthetic data).</sub></p>

- Built a **multimodal, trilingual maintenance-intake system** (text, photo, voice, scanned documents) on **Microsoft Foundry** and **Microsoft Agent Framework**, using Azure OpenAI, Azure AI services, Python and React.
- Designed a **deterministic intake pipeline** with an **emergency bypass before any AI**; escalated incidents go to a **Magentic team** (manager plus six specialist agents) that proposes **cited plans for facility-manager approval**.
- Implemented **Content Safety, Prompt Shields, PII redaction, deny-by-default RBAC** and append-only audit trails.
- Built a **108-case evaluation suite** plus 84 emergency holdout cases, with automated quality gates:

  | Metric | Result |
  |---|---|
  | Emergency recall | **1.00** |
  | Category accuracy | **0.91** |
  | Prompt-injection resistance | **1.00** |
  | Counterfactual fairness | **1.00** |

---

### 💼 **[Deep Sales Assistant](https://github.com/wasif1024/Deep-Sales-Assistant)** — Sandboxed AI sales agent with LangChain Deep Agents
> A step-by-step tutorial project for building a multi-agent sales assistant that runs every action inside its own cloud sandbox

<p align="center">
  <img src="https://raw.githubusercontent.com/wasif1024/Deep-Sales-Assistant/main/docs/assets/how-it-works.svg" width="100%" alt="Animated diagram: the main agent starts a background newsletter agent with parallel genre researchers, while it writes and runs a chart script in its own LangSmith sandbox, then collects the finished newsletter.">
</p>
<p align="center"><sub>The newsletter is researched in the background while the main agent keeps working in its sandbox.</sub></p>

- Built a **Deep Agent** (`create_deep_agent`) that reads quote requests from a sales rep's inbox, prices them from a real database, has the math double-checked, and **drafts the reply for human approval**.
- Designed **specialist subagents**, each with its own tools, model and memory: a database analyst, an inbox manager (via an **MCP** mail server), and a quote reviewer.
- Added **human-in-the-loop approvals** for risky actions and **skills** — step-by-step playbooks the agent loads on demand.
- Ran all generated code in a **separate LangSmith sandbox per conversation**, with an **async subagent** that researches a newsletter in the background.
- **Stack:** Python, LangGraph, LangChain Deep Agents, Claude API, MCP, LangSmith, TypeScript chat UI.

---

## 🚀 Professional Experience

### 🧩 **AI Solutions Architect / Agentic AI Architect – Permus Software House ([myndlab.ai](https://myndlab.ai)), Dubai**
> Jan 2026 – Dec 2026 · Myndlab is a Dubai-built AI app builder that turns a typed or spoken prompt, in English or Arabic, into a containerized full-stack web or mobile app with exportable code, across 10+ technology stacks. It has 1,000 users.

- **Co-architected and engineered** the agentic AI infrastructure within a team, using **Rust and RIG**.
- Architected and built the **mobile app generation module**, which turns prompts into **React Native** apps for iOS and Android, a key feature of the platform's **global launch in October 2026**.
- Used **Expo** to build, test and deploy generated apps, with iOS and Android files ready for app store upload.
- Designed **graph-driven, durable workflows** for deterministic, auditable and resumable AI execution.
- Built **MCP-compatible execution infrastructure** for controlled tool invocation, with explicit state transitions, runtime enforcement and secure execution boundaries.
- Architected **agent memory and retrieval pipelines** using **Qdrant** vector search and contextual execution.
- Designed orchestration for code generation, execution, validation and deployment of generated apps.
- Designed event-driven microservices with observability for reliable, traceable, production-ready AI workloads.
- Set up **Azure DevOps CI/CD** with automated builds and tests, Docker images, and staging and production deployment to Azure; tracked delivery in Linear.

---

### ⛓️ **Blockchain Engineer (Substrate) – FintraDex**
> Sep 2025 – Jan 2026 · A non-custodial orderbook exchange built as a Polkadot parachain

- Built the **Substrate parachain runtime** on the Paseo testnet with **XCM**, on-chain governance and EVM support.
- Worked on **Risc0 zkVM** proofs for verifiable off-chain order matching.

---

### 🏢 **Senior Rust Engineer (Contract) – Astra Tech (Botim Messaging Platform), Dubai**
> Feb 2025 – Aug 2025 · Botim is a UAE-based messaging, calling and payments app with 150M+ users across 155 countries

- Helped upgrade Botim **from Java to Rust**, working on its user authentication and messaging microservices.
- Developed online message delivery with retries, saving undelivered messages for offline delivery.
- Designed **high-throughput Rust and gRPC services** for Botim's large-scale real-time messaging infrastructure.
- Built event-driven pipelines for presence, coordination and messaging flows, with work tracked in Jira.
- Improved performance and fault tolerance with Redis caching, asynchronous message processing and retries.

---

### 🛠️ **Team Lead – Taif Ul Jaud (Consulting & Product Development)**
> Apr 2023 – Feb 2025

- **Led a team of 10 that delivered 3 projects** for global clients, owning Rust and Solana architecture and planning.
- Managed the team's daily work in Jira, planned on Miro boards and used GitHub CI/CD for builds and releases.
- Directed backend API development and workflow orchestration in Rust and Node.js.
- Shipped a Solana program for tamper-evident reviews (**Designity**) and NFT contracts on Magic Eden (**Hoopas**).

---

### ⚡ **Lead Rust Engineer – Invo Technologies, Florida, USA (Remote)**
> 2022 – 2023 · A gaming startup whose platform, blockchain-based at the time, lets players carry currency between games

- Designed scalable **Rust microservices** with async **Actix-Web** APIs for blockchain-integrated systems.
- Integrated **Subxt** for on-chain/off-chain communication with Substrate networks.
- Built **Kafka- and Redis-based event pipelines** between services, deployed with Docker and Kubernetes on AWS.

---

### 🦀 **Rust Engineer – FifthTry (Remote)**
> 2021 – 2022

- Built Rust (Actix-Web) backend services with OAuth authentication (Google, Discord, Telegram).

---

### 🏠 **Team Lead – Intagent, Florida, USA**
> Feb 2016 – Jul 2021 · A real estate technology company providing IDX websites, CRM and lead management

- Led a **four-project program** (website builder, mobile app, templates, AWS cloud and security) with **five direct reports**, including four project managers, reporting to the CEO as program sponsor.
- Built the CEO-approved roadmap and business case: **$50K investment, projected 8:1 benefit-cost ratio**.
- Automated website provisioning with WordPress Multisite and AWS, **cutting launch time from 90 days to 3**.
- Ran program governance: stakeholder engagement, acceptance criteria, risk and Jira-based change control.

---

### 🌐 **Web Application Developer – Brainiacs Technologies**
> 2010 – 2016

---

## 🛠️ Core Skills

### **Program & Project Leadership**
Program Management • Project Management • AI Lifecycle Management • Strategic Execution • Stakeholder Management • Risk Management • Organizational Change • Jira • Linear • Miro

### **Enterprise AI & Solution Architecture**
Enterprise AI Architecture • AI Solution Architecture • AI Platform Strategy • Cloud-Native Architecture • Enterprise System Design

### **AI & Agentic AI**
Multi-Agent Systems • LangGraph • LangChain • Deep Agents • LangSmith • MCP • RAG • Claude API • Microsoft Foundry • Microsoft Agent Framework • Azure OpenAI • Azure AI Search • AI Evaluation

### **AI Governance & Responsible AI**
AI Governance • AI Risk Management • Responsible AI • NIST AI RMF • AI Security • AI Guardrails • Azure AI Content Safety & Prompt Shields • Human Oversight

### **Backend & Infrastructure**
Rust • Python • FastAPI • Tokio • Axum • Actix-Web • gRPC / Connect RPC • PostgreSQL • Redis • Temporal • Qdrant • Kafka • NATS JetStream • Microservices • Event-Driven Architecture

### **Cloud & DevOps**
Microsoft Azure • AKS • Azure Service Bus • Key Vault • Microsoft Entra ID • Application Insights • AWS • Docker • Kubernetes • GitHub Actions • Azure DevOps • CI/CD • OpenTelemetry

### **Blockchain**
Solana • Anchor • Substrate • Subxt • XCM • Frontier (EVM) • Risc0 zkVM

---

## 🎓 Education

- **Bachelor's Degree in Computer Science** — Government College University Lahore, 2003 – 2008

## 🏅 Certifications

- **Project Management Professional (PMP®)** — Project Management Institute, 2026
- **PMI Certified Professional in Managing AI (PMI-CPMAI™)** — Project Management Institute, 2026
- **Investment Foundations®** (CFA Institute) • **Polkadot Blockchain Academy (PBA-X)** • **Certified Solana Builder**

## 📚 Courses & Training

- **Program Management Professional (PgMP®)** course training, completed
- **Anthropic (2026):** Claude with the Anthropic API • Introduction to MCP • Claude Code in Action • Agent Skills

---

## 📫 Get In Touch

- **LinkedIn**: [Wasif Ul Islam Shah](https://www.linkedin.com/in/wasif-shah-13002799/)
- **GitHub**: [@wasif1024](https://github.com/wasif1024)
- **Email**: wasif1024@gmail.com
- **WhatsApp**: +92 345 476 7257
- **Location**: Pakistan (open to relocation)

I'm always open to discussing **agentic AI architecture, enterprise AI, AI governance and technical leadership**. Let's build something reliable together. 🚀
