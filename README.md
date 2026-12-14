# Hi, I'm Naga Sai Paraksh 👋

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:0d9488,50:0f766e,100:134e4a&text=Naga%20Sai%20Paraksh&fontColor=ffffff&fontSize=42&fontAlignY=38&animation=fadeIn&desc=Computer%20Science%20Undergraduate%20%7C%20AI%20%2F%20ML%20%7C%20Backend%20Engineering&descAlignY=60&descSize=16" width="100%" alt="Profile banner" />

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

## 👨‍💻 About Me

```python
class NagaSaiParaksh:
    education = "B.Tech CSE @ SRM IST"
    cgpa = "9.4/10"
    graduation = "May 2027"

    experience = [
        "AI Intern @ UPSTA Analytics",
        "ML Research Intern @ IIIT Allahabad"
    ]

    research = "Terrain-Robust Camouflaged Object Detection"

    interests = [
        "AI/ML Engineering",
        "LLM Applications",
        "Retrieval-Augmented Generation",
        "Multi-Agent Workflows",
        "Backend Engineering"
    ]

    currently_learning = [
        "Data Structures and Algorithms",
        "Object-Oriented Programming",
        "Operating Systems",
        "Database Systems",
        "Machine Learning"
    ]
```

I'm a Computer Science undergraduate interested in building practical AI applications and understanding the engineering behind them.

My work includes LLM-powered applications, retrieval systems, agent workflows, backend development, and computer vision research.

I focus on implementing complete workflows, testing their behaviour, and understanding the trade-offs behind the design decisions.

## 💼 Experience

### AI Intern — UPSTA Analytics
*July 2026 – October 2026*

Worked on AI-driven workflows for accounts receivable reconciliation and cash-flow forecasting.

- Worked with invoice and bank-statement processing workflows.
- Worked on transaction matching across `1:1`, `1:N`, `N:1`, and `N:N` cases.
- Worked on confidence scoring and discrepancy detection.
- Contributed to LLM-driven workflows for finance-related tasks.

### ML Research Intern — IIIT Allahabad
*May 2025 – July 2025*

Worked on multimodal fake-news detection using PyTorch.

- Worked on data preprocessing and model evaluation components.
- Developed reusable modules for the experimentation workflow.
- Used Automatic Mixed Precision during model training.

## 🚀 Featured Projects

### 1. [AI Collections Agent](https://github.com/nagasaiparaksh/ai-collections-agent)

**An AI-assisted workflow for overdue-invoice communication.**

The application prepares personalised email, SMS, and call-preparation drafts using invoice information, customer history, and collection policies.

**Implementation details:**

- **Workflow orchestration:** Uses LangGraph to coordinate context loading, risk assessment, policy retrieval, drafting, and quality checks.
- **Risk assessment:** Uses a deterministic scoring system based on invoice and customer-related factors.
- **Policy retrieval:** Uses TF-IDF retrieval to find relevant collection policies.
- **Structured generation:** Validates generated drafts using Pydantic schemas.
- **Quality gate:** Checks generated outputs against configured rules before accepting them.
- **Failure handling:** Supports retries and human escalation when validation fails.
- **Persistence:** Uses SQLite for storing application data and caching.

**Engineering focus:** Workflow orchestration, deterministic business rules, structured outputs, validation, and failure handling.

`Python` `LangGraph` `Pydantic` `SQLite` `Ollama`

---

### 2. [LLM Document Search – RAG](https://github.com/nagasaiparaksh/llm-document-search-rag)

**A document question-answering application that grounds responses in uploaded documents.**

The system indexes document content, retrieves relevant passages, and uses them as context when generating answers.

**Implementation details:**

- Supports PDF, Markdown, and text document ingestion.
- Uses document loading and text-splitting workflows.
- Generates embeddings using locally hosted Ollama models.
- Supports FAISS and ChromaDB vector stores.
- Retrieves relevant passages using similarity search.
- Maintains source metadata for citation traceability.
- Supports an abstention response when relevant information cannot be retrieved.

**Engineering focus:** Document processing, embedding generation, vector search, retrieval quality, and source attribution.

`Python` `LangChain` `FAISS` `ChromaDB` `Ollama`

---

### 3. [AI Prompt Craft](https://github.com/nagasaiparaksh/ai-prompt-craft)

**A prompt generation and refinement application for language models.**

The application helps users generate prompts, refine them, and evaluate different iterations.

**Implementation details:**

- Exposes prompt-related operations through FastAPI.
- Integrates open-source language models through Ollama.
- Supports prompt generation, refinement, and evaluation.
- Maintains prompt version history for tracking iterations.
- Provides backend APIs for interacting with the prompt workflows.

**Engineering focus:** LLM integration, prompt refinement, evaluation workflows, and REST API development.

`Python` `FastAPI` `Ollama` `SQLite`

---

### 4. [Notebook Companion](https://github.com/nagasaiparaksh/notebook-companion)

**An AI-powered notebook assistant for interacting with personal notes.**

The application combines a Python backend with a TypeScript frontend to provide an AI-assisted notebook experience.

- Built a backend and frontend application architecture.
- Integrated conversational AI functionality with notebook content.
- Connected frontend interactions with backend services.
- Developed features for working with and understanding stored notes.

**Engineering focus:** Full-stack development, frontend/backend integration, and AI-powered applications.

`Python` `TypeScript` `React`

---

### 5. [Customer Support Resolution Agent](https://github.com/nagasaiparaksh/customer-support-resolution-agent)

**An AI-assisted workflow for handling customer support requests.**

The application coordinates complaint handling, customer-data lookup, and support-related operations.

- Uses an agent workflow to process customer requests.
- Supports customer-data lookup.
- Integrates external APIs for support-related operations.
- Separates application logic from language-model interactions.
- Includes tests and mock integrations for development.

**Engineering focus:** Agent workflows, API integration, backend logic, and testing.

`Python` `LangGraph` `FastAPI`

## 🔬 Research

### Terrain-Robust Camouflaged Object Detection with a Frozen SAM

<details>
<summary><strong>Research details — Under Review</strong></summary>

**Research collaboration:** K. S. S. Tanwar  
**Research guidance:** Dr. MenagaDevi S.

This research investigates how camouflaged object detection models generalise across different terrain environments.

The work studies terrain categories including forest, desert, snow, rocky, and aquatic environments, where changes in visual conditions can affect detection performance.

**Research directions:**

- Leave-one-terrain-out evaluation to study generalisation to unseen terrain categories.
- Investigation of Terrain Gap and Recovery Ratio as proposed evaluation metrics.
- A colour-image-based detection pipeline using a frozen Segment Anything Model (SAM).
- Exploration of LoRA-based adaptation and wavelet-based feature processing.
- Investigation of uncertainty-aware prediction refinement.

**Research focus:** Computer vision, camouflaged object detection, domain generalisation, and cross-terrain evaluation.

**Framework:** Python, PyTorch.

**Evaluation status:** Experimental results, baseline comparisons, and ablation studies will be reported once the evaluation is finalised. No numerical improvement claims are made here.

</details>

## 🌐 Open-Source Contributions

Most of my public work so far has been in repositories that I built myself.

I am working towards contributing to established open-source codebases, with a focus on:

- Understanding existing codebases and their architecture.
- Fixing bugs and improving existing functionality.
- Writing tests and improving documentation.
- Responding to maintainer feedback and code reviews.

**External merged contributions:** Not listed yet. I will add contributions here with links to the relevant repositories and pull requests once they are merged.

## 🛠️ Tech Stack

<div align="center">

<table>
<tr>
<th align="center">Languages, ML & Backend</th>
<th align="center">Data, Cloud & Tools</th>
</tr>
<tr>
<td align="center">
<img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,fastapi&theme=dark" alt="Languages and ML tools" />
</td>
<td align="center">
<img src="https://skillicons.dev/icons?i=mysql,sqlite,aws,git,github,docker,linux,vscode&theme=dark" alt="Data and development tools" />
</td>
</tr>
</table>

</div>

## 🏅 Certifications

<div align="center">

<img src="https://img.shields.io/badge/AWS-Generative%20AI%20Practitioner-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS Generative AI Practitioner" />
<img src="https://img.shields.io/badge/NPTEL-Introduction%20to%20Machine%20Learning-1F4E79?style=for-the-badge" alt="NPTEL Introduction to Machine Learning" />
<img src="https://img.shields.io/badge/NPTEL-Database%20Management%20Systems-1F4E79?style=for-the-badge" alt="NPTEL Database Management Systems" />

</div>

## 📊 GitHub Stats

<div align="center">

<img height="165" src="https://github-stats-extended.vercel.app/api?username=nagasaiparaksh&show_icons=true&hide_rank=true&theme=github_dark&hide_border=true&title_color=2dd4bf&icon_color=2dd4bf&text_color=c9d1d9&bg_color=0d1117" alt="GitHub Stats" />

<img height="165" src="https://github-stats-extended.vercel.app/api/top-langs/?username=nagasaiparaksh&layout=compact&theme=github_dark&hide_border=true&title_color=2dd4bf&text_color=c9d1d9&bg_color=0d1117" alt="Top Languages" />

<img src="https://streak-stats.demolab.com?user=nagasaiparaksh&theme=github-dark&hide_border=true&background=0d1117&ring=2dd4bf&fire=2dd4bf&currStreakLabel=2dd4bf" alt="GitHub Streak" />

</div>

---

## 📫 Contact

<div align="center">

Let's connect about AI/ML, Generative AI, research, and software engineering opportunities.

<a href="https://linkedin.com/in/nagasaiparaksh">LinkedIn</a> ·
<a href="mailto:nagasaiparaksh@gmail.com">Email</a> ·
<a href="https://github.com/nagasaiparaksh">GitHub</a>

<img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:134e4a,50:0f766e,100:0d9488&section=footer" width="100%" alt="Footer banner" />

</div>
