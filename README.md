<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0d9488,50:0f766e,100:134e4a&text=Y%20Naga%20Sai%20Paraksh&fontColor=ffffff&fontSize=44&fontAlignY=38&animation=fadeIn&desc=AI%20%2F%20ML%20Engineer%20%7C%20LLM%20Systems%20%7C%20Backend%20Engineering&descAlignY=60&descSize=17" alt="Profile banner" />

<br/>

[About](#-about-me) · [Experience](#-experience) · [Projects](#-featured-projects) · [Research](#-research) · [Open Source](#-open-source-contributions) · [Tech Stack](#-tech-stack) · [GitHub Stats](#-github-stats)

<br/>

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

<table>
<tr>
<td width="60%" valign="top">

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
        "Database Management Systems"
    ]
```

I'm a Computer Science undergraduate interested in building practical AI applications and understanding the engineering behind them.

My work spans LLM-powered applications, retrieval systems, agent workflows, backend development, and computer vision research.

I enjoy building complete applications, testing their behaviour, and understanding the technical decisions behind their implementation.

I'm currently strengthening my computer science fundamentals and preparing for technical assessments and software engineering interviews.

</td>
<td width="40%" align="center" valign="middle">

<img src="https://user-images.githubusercontent.com/74038190/225813708-98b745f2-7d22-48cf-9150-083f1b00d6c9.gif" width="300" alt="Pixel art coding animation" />

</td>
</tr>
</table>

## 💼 Experience

| Role | Organization | Period | Highlights |
|---|---|---|---|
| 🤖 **AI Intern** | UPSTA Analytics | Jul 2026 – Oct 2026 | Worked on LLM-driven workflows for accounts receivable reconciliation and cash-flow forecasting. Worked with invoice and bank-statement processing, transaction matching (`1:1`, `1:N`, `N:1`, `N:N`), confidence scoring, and discrepancy detection. |
| 🧪 **ML Research Intern** | IIIT Allahabad | May – Jul 2025 | Worked on multimodal fake-news detection using PyTorch. Developed reusable preprocessing and evaluation modules and used Automatic Mixed Precision during model training. |

## 🚀 Featured Projects

### 📨 [AI Collections Agent](https://github.com/nagasaiparaksh/ai-collections-agent)

**An AI-assisted workflow for overdue-invoice communication.**

The application prepares personalised email, SMS, and call-preparation drafts using invoice information, customer history, and collection policies.

- **Workflow orchestration:** Uses LangGraph to coordinate context loading, risk assessment, policy retrieval, drafting, and quality checks.
- **Risk assessment:** Uses deterministic scoring based on invoice and customer-related factors.
- **Policy retrieval:** Uses TF-IDF retrieval to find relevant collection policies.
- **Structured generation:** Validates generated drafts using Pydantic schemas.
- **Quality gate:** Checks generated outputs against configured rules before accepting them.
- **Failure handling:** Supports retries and human escalation when validation fails.
- **Persistence:** Uses SQLite for application data and caching.

**Engineering focus:** Workflow orchestration, deterministic business rules, structured outputs, validation, and failure handling.

`Python` `LangGraph` `Pydantic` `SQLite` `Ollama`

### 🔎 [LLM Document Search – RAG](https://github.com/nagasaiparaksh/llm-document-search-rag)

**A document question-answering application that grounds responses in uploaded documents.**

The system indexes document content, retrieves relevant passages, and uses them as context when generating answers.

- Supports PDF, Markdown, and text document ingestion.
- Uses document loading and text-splitting workflows.
- Generates embeddings using locally hosted Ollama models.
- Uses vector search to retrieve relevant document passages.
- Maintains source metadata for citation traceability.
- Supports an abstention response when relevant information cannot be retrieved.

**Engineering focus:** Document processing, embedding generation, retrieval quality, and source attribution.

`Python` `RAG` `Ollama`

### ✨ [AI Prompt Craft](https://github.com/nagasaiparaksh/ai-prompt-craft)

**A prompt generation and refinement application for language models.**

The application helps users generate prompts, refine them, and evaluate different iterations.

- Exposes prompt-related operations through FastAPI.
- Integrates open-source language models through Ollama.
- Supports prompt generation, refinement, and evaluation.
- Maintains prompt version history for tracking iterations.
- Provides backend APIs for interacting with prompt workflows.

**Engineering focus:** LLM integration, prompt refinement, evaluation workflows, and REST API development.

`Python` `FastAPI` `Ollama` `SQLite`

### 📓 [Notebook Companion](https://github.com/nagasaiparaksh/notebook-companion)

**An AI-powered notebook assistant for interacting with personal notes.**

The application combines a Python backend with a TypeScript frontend to provide an AI-assisted notebook experience.

- Built a backend and frontend application architecture.
- Integrated conversational AI functionality with notebook content.
- Connected frontend interactions with backend services.
- Developed features for working with and understanding stored notes.

**Engineering focus:** Full-stack development, frontend/backend integration, and AI-powered applications.

`Python` `TypeScript` `React`

### 🎧 [Customer Support Resolution Agent](https://github.com/nagasaiparaksh/customer-support-resolution-agent)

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

<details>
<summary><strong>Terrain-Robust Camouflaged Object Detection with a Frozen SAM</strong> — Under Review</summary>

<br/>

**Research collaboration:** K. S. S. Tanwar  
**Research guidance:** Dr. MenagaDevi S.

This research investigates how camouflaged object detection models generalise across different terrain environments.

The work studies terrain categories including forest, desert, snow, rocky, and aquatic environments, where changes in visual conditions can affect detection performance.

**Research directions:**

- Leave-one-terrain-out evaluation to study generalisation to unseen terrain categories.
- Investigation of Terrain Gap and Recovery Ratio as proposed evaluation metrics.
- A colour-camera-based detection pipeline using a frozen Segment Anything Model (SAM).
- Exploration of LoRA-based adaptation and wavelet-based feature processing.
- Investigation of uncertainty-aware prediction refinement.

**Research focus:** Computer vision, camouflaged object detection, domain generalisation, and cross-terrain evaluation.

**Framework:** `Python` `PyTorch`

**Evaluation status:** Baseline comparisons, ablation studies, and metric validation are part of the experimental evaluation. Quantitative results and performance claims will be added after the experiments are finalised.

</details>

## 🌐 Open-Source Contributions

Most of my public work so far has been in repositories that I built myself.

I am now working towards contributing to established open-source codebases, with a focus on:

- Understanding existing codebases and their architecture.
- Fixing bugs and improving existing functionality.
- Writing tests and improving documentation.
- Responding to maintainer feedback and code reviews.

**External merged contributions:** None listed yet. I will add verified contributions here with links to the relevant repositories and pull requests once they are merged.

## 🛠️ Tech Stack

<div align="center">

<table>
<tr>
<th align="center">Languages, ML & Backend</th>
<th align="center">Data, Cloud & Tools</th>
</tr>
<tr>
<td align="left" valign="top">

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python" />
  &nbsp; Python
</p>
<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" alt="PyTorch" />
  &nbsp; PyTorch
</p>
<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI" />
  &nbsp; FastAPI
</p>
<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript" />
  &nbsp; TypeScript
</p>
<p>
  <img src="https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB" alt="React" />
  &nbsp; React
</p>

</td>
<td align="left" valign="top">

<p>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat" alt="LangChain" />
  &nbsp; LangChain
</p>
<p>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat" alt="LangGraph" />
  &nbsp; LangGraph
</p>
<p>
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white" alt="Ollama" />
  &nbsp; Ollama
</p>
<p>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white" alt="SQLite" />
  &nbsp; SQLite
</p>
<p>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" alt="Git" />
  &nbsp; Git
</p>
<p>
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white" alt="GitHub" />
  &nbsp; GitHub
</p>
<p>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black" alt="Linux" />
  &nbsp; Linux
</p>
<p>
  <img src="https://img.shields.io/badge/VS%20Code-007ACC?style=flat&logo=visualstudiocode&logoColor=white" alt="VS Code" />
  &nbsp; VS Code
</p>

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

<p>
  <img height="165" src="https://github-stats-extended.vercel.app/api?username=nagasaiparaksh&show_icons=true&hide_rank=true&theme=github_dark&hide_border=true&title_color=2dd4bf&icon_color=2dd4bf&text_color=c9d1d9&bg_color=0d1117" alt="GitHub Stats" />

  <img height="165" src="https://github-stats-extended.vercel.app/api/top-langs/?username=nagasaiparaksh&layout=compact&theme=github_dark&hide_border=true&title_color=2dd4bf&text_color=c9d1d9&bg_color=0d1117" alt="Top Languages" />
</p>

<img src="https://streak-stats.demolab.com?user=nagasaiparaksh&theme=github-dark&hide_border=true&background=0d1117&ring=2dd4bf&fire=2dd4bf&currStreakLabel=2dd4bf" alt="GitHub Streak" />

</div>

---

<div align="center">

📫 **Let's connect about AI/ML, Generative AI and Software Engineering opportunities.**

[LinkedIn](https://linkedin.com/in/nagasaiparaksh) · [Email](mailto:nagasaiparaksh@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:134e4a,50:0f766e,100:0d9488&section=footer" alt="Footer banner" />

</div>
