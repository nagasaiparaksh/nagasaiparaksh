&#x20;\<div align="center">

\<img src="[https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0d9488,50:0f766e,100:134e4a&text=Y%20Naga%20Sai%20Paraksh&fontColor=ffffff&fontSize=44&fontAlignY=38&animation=fadeIn&desc=AI%20%2F%20ML%20Engineer%20%7C%20LLM%20Systems%20%7C%20Backend%20Engineering&descAlignY=60&descSize=17](https://capsule-render.vercel.app/api?type=waving\&height=200\&color=0:0d9488,50:0f766e,100:134e4a\&text=Y%20Naga%20Sai%20Paraksh\&fontColor=ffffff\&fontSize=44\&fontAlignY=38\&animation=fadeIn\&desc=AI%20%2F%20ML%20Engineer%20%7C%20LLM%20Systems%20%7C%20Backend%20Engineering\&descAlignY=60\&descSize=17)" width="100%" alt="Profile banner" />

\<p>
&#x20; \<a href="#about-me">About\</a> ·
&#x20; \<a href="#experience">Experience\</a> ·
&#x20; \<a href="#featured-projects">Projects\</a> ·
&#x20; \<a href="#research">Research\</a> ·
&#x20; \<a href="#open-source-contributions">Open Source\</a> ·
&#x20; \<a href="#tech-stack">Tech Stack\</a> ·
&#x20; \<a href="#github-stats">GitHub Stats\</a>
\</p>

\<a href="[https://linkedin.com/in/nagasaiparaksh](https://linkedin.com/in/nagasaiparaksh)">
&#x20; \<img src="[https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat\&logo=linkedin\&logoColor=white)" alt="LinkedIn" />
\</a>
\<a href="mailto\:nagasaiparaksh\@gmail.com">
&#x20; \<img src="[https://img.shields.io/badge/Email-Contact-EA4335?style=flat&logo=gmail&logoColor=white](https://img.shields.io/badge/Email-Contact-EA4335?style=flat\&logo=gmail\&logoColor=white)" alt="Email" />
\</a>
\<a href="[https://github.com/nagasaiparaksh](https://github.com/nagasaiparaksh)">
&#x20; \<img src="[https://img.shields.io/badge/GitHub-Profile-181717?style=flat&logo=github&logoColor=white](https://img.shields.io/badge/GitHub-Profile-181717?style=flat\&logo=github\&logoColor=white)" alt="GitHub" />
\</a>

\</div>

---

## 👨‍💻 About Me

\<table>
\<tr>
\<td width="60%" valign="top">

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
        "RAG Systems",
        "Multi-Agent Workflows",
        "Backend Engineering"
    ]

    currently_learning = [
        "Data Structures and Algorithms",
        "OOP",
        "Operating Systems",
        "DBMS",
        "Machine Learning"
    ]
```

I'm a Computer Science undergraduate interested in building practical AI applications and understanding the engineering behind them.

My work spans LLM-powered applications, retrieval systems, agent workflows, backend development, and computer vision research.

I enjoy building complete applications, testing their behaviour, and understanding the technical decisions behind their implementation.

\</td>
\<td width="40%" align="center" valign="middle">

\<img src="[https://user-images.githubusercontent.com/74038190/225813708-98b745f2-7d22-48cf-9150-083f1b00d6c9.gif](https://user-images.githubusercontent.com/74038190/225813708-98b745f2-7d22-48cf-9150-083f1b00d6c9.gif)" width="300" alt="Pixel art coding animation" />

\</td>
\</tr>
\</table>

## 💼 Experience

| Role                      | Organization    | Period              | Highlights                                                                                                                                                                                                                                            |
| ------------------------- | --------------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🤖 **AI Intern**          | UPSTA Analytics | Jul 2026 – Oct 2026 | Worked on LLM-driven workflows for accounts receivable reconciliation and cash-flow forecasting. Worked with invoice and bank-statement processing, transaction matching (`1:1`, `1:N`, `N:1`, `N:N`), confidence scoring, and discrepancy detection. |
| 🧪 **ML Research Intern** | IIIT Allahabad  | May – Jul 2025      | Worked on multimodal fake-news detection using PyTorch. Developed reusable preprocessing and evaluation modules and used Automatic Mixed Precision during model training.                                                                             |

## 🚀 Featured Projects

### 1. 📨 [AI Collections Agent](https://github.com/nagasaiparaksh/ai-collections-agent)

**An AI-assisted workflow for overdue-invoice communication.**

The application prepares personalised email, SMS, and call-preparation drafts using invoice information, customer history, and collection policies.

**Implementation:**

- **Workflow orchestration:** Uses LangGraph to coordinate context loading, risk assessment, policy retrieval, drafting, and quality checks.
- **Risk assessment:** Uses deterministic scoring based on invoice and customer-related factors.
- **Policy retrieval:** Uses TF-IDF retrieval to find relevant collection policies.
- **Structured generation:** Validates generated drafts using Pydantic schemas.
- **Quality gate:** Checks generated outputs against configured rules before accepting them.
- **Failure handling:** Supports retries and human escalation when validation fails.
- **Persistence:** Uses SQLite for application data and caching.

**Engineering focus:** Workflow orchestration, deterministic business rules, structured outputs, validation, and failure handling.

`Python` `LangGraph` `Pydantic` `SQLite` `Ollama`

---

### 2. 🔎 [LLM Document Search – RAG](https://github.com/nagasaiparaksh/llm-document-search-rag)

**A document question-answering application that grounds responses in uploaded documents.**

The system indexes document content, retrieves relevant passages, and uses them as context when generating answers.

**Implementation:**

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

### 3. ✨ [AI Prompt Craft](https://github.com/nagasaiparaksh/ai-prompt-craft)

**A prompt generation and refinement application for language models.**

The application helps users generate prompts, refine them, and evaluate different iterations.

**Implementation:**

- Exposes prompt-related operations through FastAPI.
- Integrates open-source language models through Ollama.
- Supports prompt generation, refinement, and evaluation.
- Maintains prompt version history for tracking iterations.
- Provides backend APIs for interacting with prompt workflows.

**Engineering focus:** LLM integration, prompt refinement, evaluation workflows, and REST API development.

`Python` `FastAPI` `Ollama` `SQLite`

---

### 4. 📓 [Notebook Companion](https://github.com/nagasaiparaksh/notebook-companion)

**An AI-powered notebook assistant for interacting with personal notes.**

The application combines a Python backend with a TypeScript frontend to provide an AI-assisted notebook experience.

- Built a backend and frontend application architecture.
- Integrated conversational AI functionality with notebook content.
- Connected frontend interactions with backend services.
- Developed features for working with and understanding stored notes.

**Engineering focus:** Full-stack development, frontend/backend integration, and AI-powered applications.

`Python` `TypeScript` `React`

---

### 5. 🎧 [Customer Support Resolution Agent](https://github.com/nagasaiparaksh/customer-support-resolution-agent)

**An AI-assisted workflow for handling customer support requests.**

The application coordinates complaint handling, customer-data lookup, and support-related operations.

- Uses an agent workflow to process customer requests.
- Supports customer-data lookup.
- Integrates external APIs for support-related operations.
- Separates application logic from language-model interactions.
- Includes tests and mock integrations for development.

**Engineering focus:** Agent workflows, API integration, backend logic, and testing.

`Python` `LangGraph` `FastAPI`

---

## 🔬 Research

\<details>
\<summary>\<strong>Terrain-Robust Camouflaged Object Detection with a Frozen SAM\</strong> — Under Review\</summary>

\<br />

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

**Framework:** `Python` `PyTorch`

**Evaluation status:** Experimental results, baseline comparisons, and ablation studies will be reported once evaluation is finalised. No numerical improvement claims are made here.

\</details>

## 🌐 Open-Source Contributions

Most of my public work so far has been in repositories that I built myself.

I am working towards contributing to established open-source codebases, with a focus on:

- Understanding existing codebases and their architecture.
- Fixing bugs and improving existing functionality.
- Writing tests and improving documentation.
- Responding to maintainer feedback and code reviews.

**External merged contributions:** Not listed yet. I will add contributions here with links to the relevant repositories and pull requests once they are merged.

## 🛠️ Tech Stack

\<div align="center">

\<table>
\<tr>
\<th align="center">Languages, ML & Backend\</th>
\<th align="center">LLM Engineering, Data & Tools\</th>
\</tr>
\<tr>
\<td align="left" valign="top">

\<p>
&#x20; \<img src="[https://skillicons.dev/icons?i=py](https://skillicons.dev/icons?i=py)" height="22" align="center" alt="Python" />
&#x20; \&nbsp; Python
\</p>
\<p>
&#x20; \<img src="[https://skillicons.dev/icons?i=ts](https://skillicons.dev/icons?i=ts)" height="22" align="center" alt="TypeScript" />
&#x20; \&nbsp; TypeScript
\</p>
\<p>
&#x20; \<img src="[https://skillicons.dev/icons?i=pytorch](https://skillicons.dev/icons?i=pytorch)" height="22" align="center" alt="PyTorch" />
&#x20; \&nbsp; PyTorch
\</p>
\<p>
&#x20; \<img src="[https://skillicons.dev/icons?i=fastapi](https://skillicons.dev/icons?i=fastapi)" height="22" align="center" alt="FastAPI" />
&#x20; \&nbsp; FastAPI
\</p>
\<p>
&#x20; \<img src="[https://skillicons.dev/icons?i=react](https://skillicons.dev/icons?i=react)" height="22" align="center" alt="React" />
&#x20; \&nbsp; React
\</p>

\</td>
\<td align="left" valign="top">

\<p>
&#x20; \<img src="[https://cdn.simpleicons.org/langchain/1C3C3C](https://cdn.simpleicons.org/langchain/1C3C3C)" height="22" align="center" alt="LangChain" />
&#x20; \&nbsp; LangChain
\</p>
\<p>
&#x20; \<img src="[https://cdn.simpleicons.org/langgraph/1C3C3C](https://cdn.simpleicons.org/langgraph/1C3C3C)" height="22" align="center" alt="LangGraph" />
&#x20; \&nbsp; LangGraph
\</p>
\<p>
&#x20; \<img src="[https://cdn.simpleicons.org/ollama/FFFFFF](https://cdn.simpleicons.org/ollama/FFFFFF)" height="22" align="center" alt="Ollama" />
&#x20; \&nbsp; Ollama
\</p>
\<p>
&#x20; \<img src="[https://skillicons.dev/icons?i=sqlite](https://skillicons.dev/icons?i=sqlite)" height="22" align="center" alt="SQLite" />
&#x20; \&nbsp; SQLite
\</p>
\<p>
&#x20; \<img src="[https://skillicons.dev/icons?i=git](https://skillicons.dev/icons?i=git)" height="22" align="center" alt="Git" />
&#x20; \&nbsp; Git
\</p>
\<p>
&#x20; \<img src="[https://skillicons.dev/icons?i=github](https://skillicons.dev/icons?i=github)" height="22" align="center" alt="GitHub" />
&#x20; \&nbsp; GitHub
\</p>
\<p>
&#x20; \<img src="[https://skillicons.dev/icons?i=linux](https://skillicons.dev/icons?i=linux)" height="22" align="center" alt="Linux" />
&#x20; \&nbsp; Linux
\</p>

\</td>
\</tr>
\</table>

\</div>

## 🏅 Certifications

\<div align="center">

\<img src="[https://img.shields.io/badge/AWS-Generative%20AI%20Practitioner-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white](https://img.shields.io/badge/AWS-Generative%20AI%20Practitioner-232F3E?style=for-the-badge\&logo=amazonaws\&logoColor=white)" alt="AWS Generative AI Practitioner" />

\<img src="[https://img.shields.io/badge/NPTEL-Introduction%20to%20Machine%20Learning-1F4E79?style=for-the-badge](https://img.shields.io/badge/NPTEL-Introduction%20to%20Machine%20Learning-1F4E79?style=for-the-badge)" alt="NPTEL Introduction to Machine Learning" />

\<img src="[https://img.shields.io/badge/NPTEL-Database%20Management%20Systems-1F4E79?style=for-the-badge](https://img.shields.io/badge/NPTEL-Database%20Management%20Systems-1F4E79?style=for-the-badge)" alt="NPTEL Database Management Systems" />

\</div>

## 📊 GitHub Stats

\<div align="center">

\<p>   \<img height="165" src="[https://github-stats-extended.vercel.app/api?username=nagasaiparaksh&show_icons=true&hide_rank=true&theme=github_dark&hide_border=true&title_color=2dd4bf&icon_color=2dd4bf&text_color=c9d1d9&bg_color=0d1117](https://github-stats-extended.vercel.app/api?username=nagasaiparaksh\&show_icons=true\&hide_rank=true\&theme=github_dark\&hide_border=true\&title_color=2dd4bf\&icon_color=2dd4bf\&text_color=c9d1d9\&bg_color=0d1117)" alt="GitHub Stats" />

&#x20; \<img height="165" src="[https://github-stats-extended.vercel.app/api/top-langs/?username=nagasaiparaksh&layout=compact&theme=github_dark&hide_border=true&title_color=2dd4bf&text_color=c9d1d9&bg_color=0d1117](https://github-stats-extended.vercel.app/api/top-langs/?username=nagasaiparaksh\&layout=compact\&theme=github_dark\&hide_border=true\&title_color=2dd4bf\&text_color=c9d1d9\&bg_color=0d1117)" alt="Top Languages" /> \</p>

\<img src="[https://streak-stats.demolab.com?user=nagasaiparaksh&theme=github-dark&hide_border=true&background=0d1117&ring=2dd4bf&fire=2dd4bf&currStreakLabel=2dd4bf](https://streak-stats.demolab.com?user=nagasaiparaksh\&theme=github-dark\&hide_border=true\&background=0d1117\&ring=2dd4bf\&fire=2dd4bf\&currStreakLabel=2dd4bf)" alt="GitHub Streak" />

\</div>

---

\<div align="center">

## 📫 Let's Connect

Open to conversations about AI/ML, Generative AI, research, and software engineering opportunities.

\<a href="[https://linkedin.com/in/nagasaiparaksh](https://linkedin.com/in/nagasaiparaksh)">LinkedIn\</a> ·
\<a href="mailto\:nagasaiparaksh\@gmail.com">Email\</a> ·
\<a href="[https://github.com/nagasaiparaksh](https://github.com/nagasaiparaksh)">GitHub\</a>

\<img src="[https://capsule-render.vercel.app/api?type=waving&height=100&color=0:134e4a,50:0f766e,100:0d9488&section=footer](https://capsule-render.vercel.app/api?type=waving\&height=100\&color=0:134e4a,50:0f766e,100:0d9488\&section=footer)" width="100%" alt="Footer banner" />

\</div>
