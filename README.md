<div align="center">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=26&duration=3000&pause=1000&color=00B4D8&center=true&vCenter=true&width=700&lines=Muhammad+Hamza;AI+Engineer;Agentic+Systems+%26+LLM+Applications;Python+%7C+TypeScript+%7C+Rust" alt="Typing SVG" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhammad-hamza-7239b9237)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:hamza.00dev1@gmail.com)
[![Medium](https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@hamza.00dev1)

</div>

---

AI engineer with 5+ years building production agentic systems, RAG pipelines and cloud-native AI backends on AWS and GCP. I design stateful multi-agent workflows (LangGraph, Model Context Protocol) and keep the critical logic deterministic, so the LLM handles language and the system handles the facts.

---

## 🤖 AI Engineering Projects

### Sproxil Verify TPI · AI Engineer @ Sproxil
> *Enterprise conversational AI agent serving 100,000+ monthly active users at 99.9% uptime*

Rebuilt a rigid WhatsApp menu bot into a closed-loop agent on LangGraph, with 12 deterministic tools so the LLM never invents product verification data. An LLM factory pattern switches between Gemini, Claude, ChatGPT and Grok, with Pydantic v2 guardrails validating every output. Redis session memory, under 500ms PIN verification, and an append-only audit log with PII encryption at rest. I also designed the evaluation system for the agent.

`LangGraph` `Pydantic v2` `Redis` `FastAPI` `MySQL` `WhatsApp Business API`

---

### Whatsella AI · Contract AI Engineer @ ReenEdge Solutions
> *WhatsApp-native commerce assistant with autonomous transactional flows*

ReAct-style LangGraph agent covering product discovery, vendor coordination with 30 minute SLA timeouts, payment escrow and delivery. Orchestrates 15+ tools through MCP across payment, delivery and WhatsApp APIs. RAG over Amazon OpenSearch for location-aware product matching, with vendor fallback and human escalation rules.

`LangGraph` `MCP` `Groq` `Amazon OpenSearch` `RAG`

---

### Daabo AI · Contract AI Software Engineer @ Daabo
> *AI insurance assistant grounded in policy documents*

Deployed on Google Cloud Run with Vertex AI for inference, a RAG retrieval layer over policy documents, and OAuth2 authentication. Observability through Cloud Monitoring and Logging, and CI/CD moved from Cloud Build to AWS.

`Vertex AI` `RAG` `FastAPI` `Cloud Run` `OAuth2`

---

### [Infernos](https://github.com/infernos-ai/infernos) · Creator
> *Permissionless open-model inference, paid in sats*

Turns any machine running open-weight models (Ollama or any OpenAI-compatible engine) into a paid inference endpoint. Agents pay per request with Lightning L402, so there are no accounts or API keys. Nodes are discovered over Nostr, callers get strict session budgets, and prompts are never logged. The OpenAI-compatible API works with existing agent frameworks.

`Rust` `Lightning` `L402` `Nostr` `Ollama` `Docker`

---

### OmniVax · AI & Full-Stack Engineer
> *Plant disease intelligence with real-time diagnostics*

Model-as-a-Service design that separates a visual inference layer (EfficientNet-B0 on PyTorch) from an LLM reasoning layer (Gemini 2.5 Flash). Live detection from WebRTC video frames, a universal adapter for PyTorch, TensorFlow/Keras and Scikit-Learn models, and a model registry tracking F1 and P50/P95 latency. JWT RS256 plus SHA-256 API key auth, pytest coverage, and a FastAPI, Next.js 14 and Supabase Postgres stack.

`PyTorch` `Gemini` `WebRTC` `FastAPI` `Next.js 14` `Supabase`

---

### VibeSynk · Founder @ PhorionAI
> *Agentic social media management platform (in development)*

One workflow layer across TikTok, Instagram and X, built on multi-agent pipelines for content scheduling, audience intelligence and cross-platform analytics.

`LangGraph` `FastAPI` `React` `PostgreSQL` `GCP`

---

## 🛠 Tech Stack

**AI and Orchestration**
![LangGraph](https://img.shields.io/badge/LangGraph-1C1C1C?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-121212?style=for-the-badge)
![Google ADK](https://img.shields.io/badge/Google_ADK-4285F4?style=for-the-badge&logo=google&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=google&logoColor=white)
![Vertex AI](https://img.shields.io/badge/Vertex_AI-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)

**Backend**
![Python](https://img.shields.io/badge/Python-14354C?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase_(RLS)-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

**Frontend**
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**ML**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

**Cloud and DevOps**
![GCP](https://img.shields.io/badge/GCP-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-0db7ed?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

**Also:** Rust, SQL, Bash, C, RAG, vector search (pgvector, OpenSearch), LLM evals, OAuth 2.0, JWT

---

## ₿ Open Source and Bitcoin

**BTrust Fellow** · Rust for Bitcoiners, top 19 of 51 developers with a perfect score (2026). Also completed the BTrust ₿OSS Challenge with Chaincode Labs (2026) and Python for Bitcoiners (2025).

| Project | What it is |
|---|---|
| [rust-lightning (LDK)](https://github.com/Hamza1610/rust-lightning) | Main open source focus. PR reviews and issue engagement on the Lightning Development Kit |
| [BDK](https://github.com/Hamza1610/bdk) | rust-bitcoin 1.0-rc migration research and findings |
| [Rust Bitcoin Capstone](https://github.com/Hamza1610/rust-capstone-project) | BTrust capstone: descriptor wallet logic and transaction construction (Rust, BDK) |

---

## 🏅 Certifications

- AI Agents & Agentic AI Systems Development, Meta AI Developer Academy (RAIN × Meta), 2025
- AWS AI & ML Scholars, AWS × Udacity, 2025
- Introducing Generative AI with AWS, Udacity (Accenture), 2025
- Google AI Startup School, Google, 2025
- ALX Software Engineering, Back-End, ALX / Holberton, 2023

---

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhammad-hamza-7239b9237)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:hamza.00dev1@gmail.com)
[![Medium](https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@hamza.00dev1)

</div>
