# Hi, I'm Naga Sai Paraksh 👋

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:0d9488,50:0f766e,100:134e4a&text=Naga%20Sai%20Paraksh&fontColor=ffffff&fontSize=42&fontAlignY=38&animation=fadeIn&desc=CSE%20Undergraduate%20%7C%20AI%20Applications%20%7C%20Backend%20Engineering&descAlignY=60&descSize=16" width="100%" alt="Profile banner" />

<a href="https://linkedin.com/in/nagasaiparaksh">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="mailto:nagasaiparaksh@gmail.com">
  <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email" />
</a>
<a href="https://github.com/nagasaiparaksh">
  <img src="https://img.shields.io/badge/GitHub-Profile-181717?style=flat&logo=github&logoColor=white" alt="GitHub" />
</a>

</div>

---

## About Me

I'm a Computer Science undergraduate at **SRM Institute of Science and Technology**, interested in building practical AI applications and understanding the engineering behind them.

- 🎓 B.Tech in Computer Science and Engineering
- 📊 CGPA: 9.4/10
- 📅 Expected graduation: May 2027
- 💼 Previously worked as an AI Intern at UPSTA Analytics and an ML Research Intern at IIIT Allahabad.
- 🔬 Working on research in terrain-robust camouflaged object detection.
- 🏆 IEEE Vortex Hackathon finalist (200+ teams).

My current focus is on Python development, LLM-powered applications, retrieval systems, agent workflows, and computer vision.

I prefer building systems where the implementation can be examined, tested, and explained—not just applications that wrap an API.

## Experience

### AI Intern — UPSTA Analytics
*July 2026 – October 2026*

Worked on AI-driven workflows for accounts receivable reconciliation and cash-flow forecasting.

- Worked with invoice and bank-statement processing workflows.
- Worked on transaction matching across `1:1`, `1:N`, `N:1`, and `N:N` cases.
- Explored confidence scoring and discrepancy detection for financial reconciliation.
- Contributed to LLM-driven workflows for finance-related tasks.

### ML Research Intern — IIIT Allahabad
*May 2025 – July 2025*

Worked on multimodal fake-news detection using PyTorch.

- Worked on data preprocessing and model evaluation components.
- Developed reusable modules for the experimentation workflow.
- Used Automatic Mixed Precision during model training.

## Featured Projects

### 1. [AI Collections Agent](https://github.com/nagasaiparaksh/ai-collections-agent)

**A workflow-driven AI application for overdue-invoice communication.**

The system generates personalised email, SMS, and call-preparation drafts using invoice information, customer history, and collection policies.

**Implementation:**

- **Workflow orchestration:** Uses LangGraph to coordinate context loading, risk assessment, policy retrieval, drafting, and quality checks.
- **Risk assessment:** Uses a deterministic 0–100 scoring system based on overdue duration, invoice amount, late-payment history, and customer tenure.
- **Policy retrieval:** Uses TF-IDF retrieval over policy documents to provide relevant communication rules.
- **Structured generation:** Validates generated drafts against a Pydantic schema.
- **Quality gate:** Checks invoice details, amounts, due dates, prohibited language, and SMS length. Failed drafts can be regenerated.
- **Human escalation:** Routes drafts for human review when quality checks fail repeatedly.
- **Persistence:** Uses SQLite for storing drafts and caching repeated prompts.

**Engineering decisions worth exploring:** deterministic rules versus LLM decisions, bounded retries, validation, caching, and human-in-the-loop escalation.

**Stack:** `Python` `LangGraph` `Pydantic` `SQLite` `Ollama`

---

### 2. [LLM Document Search – RAG](https://github.com/nagasaiparaksh/llm-document-search-rag)

**A document question-answering system that produces answers grounded in uploaded documents.**

Instead of relying on a model's general knowledge, the application retrieves relevant passages from indexed documents and uses them to generate answers with citations.

**Implementation:**

- Supports PDF, Markdown, and text document ingestion.
- Uses page-aware loading and recursive character-based text splitting.
- Generates embeddings using locally hosted Ollama embedding models.
- Supports FAISS and ChromaDB as interchangeable vector stores.
- Retrieves relevant passages using top-k search and a relevance threshold.
- Returns citations containing source file, page number, similarity score, and text snippet.
- Uses an abstention response when relevant information cannot be found.
- Uses a content-hash manifest to avoid unnecessarily re-indexing unchanged documents.
- Includes an offline backend for testing without a locally hosted LLM.

**Engineering decisions worth exploring:** chunking strategy, retrieval quality, relevance thresholds, citation grounding, and vector-store trade-offs.

**Stack:** `Python` `LangChain` `FAISS` `ChromaDB` `Ollama`

---

### 3. [AI Prompt Craft](https://github.com/nagasaiparaksh/ai-prompt-craft)

**A prompt generation and optimisation service built around an iterative evaluation workflow.**

The application generates prompts from task requirements, evaluates their quality, and refines them based on identified weaknesses.

**Implementation:**

- Exposes prompt operations through a FastAPI REST API.
- Generates structured prompts from task descriptions and constraints.
- Evaluates prompts using heuristic checks and an LLM-based evaluator.
- Supports custom test cases for evaluating generated prompts.
- Uses an iterative refinement loop to improve prompts towards a target score.
- Stores prompt versions in SQLite.
- Provides endpoints for generation, evaluation, refinement, and optimisation.

**Engineering decisions worth exploring:** evaluation criteria, iterative optimisation, test-case-based assessment, and stopping conditions.

**Stack:** `Python` `FastAPI` `Ollama` `SQLite`

---

### 4. [Notebook Companion](https://github.com/nagasaiparaksh/notebook-companion)

**A voice-first AI notebook application for creating, organising, and interacting with study notes.**

The application combines notebook management with conversational AI and voice interaction.

**Implementation:**

- Built with a Python backend and a TypeScript frontend.
- Supports voice-based dictation, notebook commands, and questions about notes.
- Supports interactions with notebook content and generated visual material.
- Includes study features such as quizzes and flashcards.
- Supports document import and export workflows.

**Live application:** [Notebook Companion](https://notebook-companion.onrender.com)

**Stack:** `Python` `TypeScript` `LLM APIs`

---

### 5. [Customer Support Resolution Agent](https://github.com/nagasaiparaksh/customer-support-resolution-agent)

**An AI-assisted customer support workflow with explicit business rules and human escalation.**

- Uses LangGraph to coordinate customer support operations.
- Uses FastAPI to expose application functionality.
- Separates business decisions, such as refund or escalation rules, from language-model processing.
- Integrates customer lookup and external API interactions.
- Includes a mock integration and offline tests for development.

**Engineering decisions worth exploring:** policy-based decisions, model fallbacks, API failures, and escalation handling.

**Stack:** `Python` `LangGraph` `FastAPI` `SQLite`

## Research

### Terrain-Robust Camouflaged Object Detection with a Frozen SAM

**Status:** Under review  
**Research collaboration:** K. S. S. Tanwar  
**Research guidance:** Dr. MenagaDevi S.

This research investigates how camouflaged object detection models generalise across different terrain environments.

A model trained on one environment may struggle when the visual distribution changes. The work studies this problem across terrain categories including forest, desert, snow, rocky, and aquatic environments.

**Research directions:**

- A leave-one-terrain-out evaluation protocol for studying generalisation to unseen terrain categories.
- Investigation of Terrain Gap and Recovery Ratio as metrics for analysing cross-terrain performance and adaptation.
- A colour-image-based detection pipeline using a frozen Segment Anything Model (SAM).
- Exploration of LoRA-based adaptation and wavelet-based feature processing.
- Investigation of uncertainty-aware prediction refinement.

**Evaluation transparency:** I am not presenting numerical performance improvements as established results here. Baseline comparisons, ablation studies, metric validation, and reproducible evaluation results should accompany the research once the experiments are finalised.

**Research areas:** `Computer Vision` `Camouflaged Object Detection` `Domain Generalisation` `SAM` `LoRA` `Wavelet Transforms`

**Framework:** `Python` `PyTorch`

## Engineering Practices

Some implementation decisions I have worked with across my projects:

| Area | Example from my projects |
|---|---|
| Validation | Pydantic schemas and rule-based checks for generated financial communication |
| Failure handling | Bounded regeneration attempts and human escalation |
| Retrieval | Relevance filtering, source citations, and abstention when evidence is missing |
| Data management | SQLite persistence, prompt caching, and content-hash-based document indexing |
| Testing | Pytest suites and offline/mock model backends |
| API development | FastAPI endpoints for document search, prompt operations, and support workflows |

These are implementation examples from my repositories, not claims of mastery across every area of software engineering.

## Open-Source Contributions

Most of my public work so far has been in repositories that I built myself.

**External open-source contributions:** I do not currently have merged contributions to other projects listed here.

My next goal is to build credibility through contributions to established codebases—starting with understandable issues, tests, bug fixes, and documentation, then progressing to larger changes.

I will add contributions here with links to the repository, pull request, and review outcome once they are completed.

## Technology Stack

These are the technologies used in my public projects and research. They do not imply equal depth or professional expertise in every tool.

**Primary language**

- Python

**Backend and persistence**

- FastAPI
- SQLite

**LLM applications and orchestration**

- LangGraph
- LangChain
- Ollama
- Pydantic

**Retrieval**

- FAISS
- ChromaDB

**Machine learning research**

- PyTorch

**Testing**

- pytest

## Certifications and Coursework

- AWS Generative AI Practitioner
- NPTEL — Introduction to Machine Learning
- NPTEL — Database Management Systems

## Contact

I'm open to opportunities and conversations involving AI/ML engineering, Generative AI, software development, and research.

- **LinkedIn:** [linkedin.com/in/nagasaiparaksh](https://linkedin.com/in/nagasaiparaksh)
- **Email:** [nagasaiparaksh@gmail.com](mailto:nagasaiparaksh@gmail.com)
- **GitHub:** [github.com/nagasaiparaksh](https://github.com/nagasaiparaksh)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:134e4a,50:0f766e,100:0d9488&section=footer" width="100%" alt="Footer banner" />

</div>
