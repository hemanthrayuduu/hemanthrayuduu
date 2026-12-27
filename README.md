<div align="center">

# Hemanth Rayudu

**AI Engineer** &nbsp;·&nbsp; Boston, MA

I build production enterprise AI systems —<br/>
RAG pipelines, multi-agent architectures, and generative AI infrastructure on Azure.

<a href="https://www.linkedin.com/in/hemanthrayudu/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"/></a>&nbsp;<a href="https://hemanthrayudu.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>&nbsp;<a href="mailto:rayuduhemanth.r@northeastern.edu"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>

**`🟢 Open to full-time AI/ML Engineering roles — available December 2026`**

</div>

<br/>

<table>
<tr>
<td width="55%" valign="top">

### 👋 &nbsp;Who I am

Three-plus years building AI that runs in production, not in notebooks — from threat-detection systems to power-grid diagnostic intelligence.

I've shipped a threat-detection service scoring **500K security events a day**, a no-code ML platform that customer teams trained their own models on, and a six-layer medallion architecture on Azure Databricks serving controlled academic access to utility asset data.

Lately my work sits where **retrieval, agents, and document intelligence** meet — grounded RAG with real citations, multi-agent orchestration on the Microsoft AI stack, domain fine-tuning, and the unglamorous pipeline and evaluation work that decides whether any of it survives contact with users.

I also fix bugs in widely used open-source AI tooling — **six merged PRs** across [Laya](https://github.com/NandhaKishorM/laya) and [rea](https://github.com/morluto/rea).

</td>
<td width="45%" valign="top">

### ⚡ &nbsp;Most recently

**AI Engineer (Part-time)** — Doble-Megger<br/>
<sub>Oct 2026 – Dec 2026</sub>

Developed RAG agents on **Microsoft Foundry** over SharePoint, Azure SQL, Teams and Microsoft 365 data for manufacturing, sales and service teams, and researched transformer health on Doble data.

**Research Assistant** — Prof. Bradley Lehman's group, Dept. of Electrical & Computer Engineering, Northeastern<br/>
<sub>Sep 2026 – Dec 2026</sub>

Supported an industry-sponsored research collaboration on **utility asset data**: built pipelines for asset condition data and applied retrieval and evaluation methods, working with de-identified data under a controlled-access model.

<sub>Both roles ended December 20, 2026.</sub>

🎓 &nbsp;**MS, AI Systems Engineering** — Northeastern, Dec 2026<br/>
📍 &nbsp;Boston, MA

</td>
</tr>
</table>

<br/>

## 💼 &nbsp;Experience

<table>
<tr>
<td width="100%" valign="top">

### Doble Engineering *(ESCO Technologies)* — AI Engineer, Co-op
<sub>**Jan 2026 – Sep 2026** · Marlborough, MA · *the industry half of the research collaboration I later supported from Northeastern*</sub>

Engineered AI systems across the stack for enterprise **power-grid diagnostics on Azure** — document intelligence, agentic AI, and production ML.

- **Lead developer** on a joint Doble–Northeastern research data platform on **Azure Databricks**, designing a six-layer medallion architecture with a Unity Catalog hierarchy for controlled academic access to utility asset data
- Built a **document intelligence pipeline** for dissolved gas analysis reports — OCR plus schema-driven structured extraction, parallel processing, and CI/CD automation — processing 100+ reports in under six minutes at over 95% accuracy
- Built a **production RAG chat application** for technical documentation queries — semantic search over vector embeddings, returning grounded answers *with source citations*
- Designed **multi-agent orchestration** workflows in Microsoft Copilot Studio; fine-tuned domain-specific models on Azure AI Foundry and Azure ML Studio
- Built scalable feature-engineering and training pipelines for production model development

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">

### Tech Mahindra
**AI/ML Engineer** · *Swimlane engagement*<br/>
<sub>May 2024 – Aug 2024 · Hyderabad, India</sub>

- Deployed a production ML **threat detection service** processing over 500,000 security events per day at sub-100ms inference latency
- Developed **LLM-powered cybersecurity frameworks** with LangChain and Hugging Face, monitored with LangSmith and served on Azure Machine Learning behind FastAPI
- Built an automated ML pipeline with **drift detection and monitoring**, improving production prediction accuracy over the prior baseline

</td>
<td width="50%" valign="top">

### Tata Consultancy Services
**AI/ML Engineer** · *[AI Studio](https://www.tcs.com/what-we-do/industries/banking/solution/ai-studio-data-driven-decision-making-innovation)*<br/>
<sub>Mar 2021 – Jun 2023 · Kochi, India</sub>

- Engineered the **core model training capability** for AI Studio, a no-code ML platform that let cross-functional teams build, train and deploy models — TensorFlow, PyTorch and Hugging Face Transformers across classification, detection and NLP
- Automated hyperparameter tuning and **distributed training on AWS GPU** infrastructure, cutting training time and speeding up model iteration
- Led full-stack development (Python, Django, React) for the AI Studio interface

</td>
</tr>
</table>

<br/>

## 🌐 &nbsp;Open source

<table>
<tr>
<td width="55%" valign="top">

### 🧠 &nbsp;[Laya](https://github.com/NandhaKishorM/laya)

![Stars](https://img.shields.io/badge/stars-36k%2B-181717?style=flat-square&logo=github&logoColor=white)
![License](https://img.shields.io/badge/license-Apache--2.0-555555?style=flat-square)
![Merged PRs](https://img.shields.io/badge/merged%20PRs-5-8957E5?style=flat-square&logo=github&logoColor=white)

A multilingual decision engine — typed choice, score and yes/no decisions over text in a single forward pass, across 100+ languages.

**[#289](https://github.com/NandhaKishorM/laya/pull/289) · Batched requests skipped privacy hooks** <sub>merged Sep 24, 2026</sub><br/>
Batched requests bypassed the router's prediction hooks, so a PII-redaction hook never ran and raw emails and phone numbers reached the model. Reworked the batch path to run hooks per request while still sharing forward passes, and verified it side by side on the real models.

> *"…a redaction hook silently did nothing for batched traffic, which is the worst way for a privacy hook to fail."* — Laya maintainer, on PR #289

Follow-ups, each pinned by a regression test that failed on the old code:

- [#606](https://github.com/NandhaKishorM/laya/pull/606) · 7 reliability fixes in the batch path — error handling, hook ordering, model memory release <sub>v0.3.21</sub>
- [#1049](https://github.com/NandhaKishorM/laya/pull/1049) · Server returned 500 after a lifespan restart <sub>v0.4.1</sub>
- [#1050](https://github.com/NandhaKishorM/laya/pull/1050) · Batch decisions couldn't pin a checkpoint <sub>v0.4.1</sub>
- [#1051](https://github.com/NandhaKishorM/laya/pull/1051) · ONNX backend failed on single-option questions <sub>v0.4.1</sub>

</td>
<td width="45%" valign="top">

### 🔍 &nbsp;[rea](https://github.com/morluto/rea)

![Stars](https://img.shields.io/badge/stars-511k%2B-181717?style=flat-square&logo=github&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-555555?style=flat-square)
![Merged PRs](https://img.shields.io/badge/merged%20PRs-1-8957E5?style=flat-square&logo=github&logoColor=white)

An agent toolkit for reverse engineering anything, from app behavior down to native binaries.

**[#2040](https://github.com/morluto/rea/pull/2040) · Universal Mach-O slices that share a CPU type** <sub>merged Oct 13, 2026</sub><br/>
On macOS 27, system binaries carry several ARM64 slices, so `inspect_macho` mixed two slices' data or failed outright, and dispatch metadata rejected the file as ambiguous.

Made both tools select exactly one slice with a shared preference order, covered by regression tests and fixtures captured from macOS system binaries.

</td>
</tr>
</table>

<br/>

## 📦 &nbsp;Projects

<table>
<tr>
<td width="50%" valign="top">

### 📑 &nbsp;[Spec Review Copilot](https://github.com/hemanthrayuduu/spec-review)
<sub>`Azure OpenAI` `Azure AI Search` `Document Intelligence` `FastAPI` `Streamlit` · **[live demo](https://spec-review-copilot.netlify.app)**</sub>

Reads a whole municipal bid package, **quotes each requirement with its page**, checks it against a manufacturer's product data, and drafts the compliance matrix and exceptions letter for an engineer to approve.

Code rejects any quote that isn't on its cited page. On a held-out synthetic bid package it found **95% of the requirements**; it favors recall, so the engineer also dismisses extras.

</td>
<td width="50%" valign="top">

### 🕸️ &nbsp;[PHMSA Knowledge Graph](https://github.com/hemanthrayuduu/phmsa-knowledge-graph)
<sub>`Neo4j` `GraphRAG` `MCP` `Claude` `RDF / OWL / SHACL` · **[live demo](https://hemanthrayuduu.github.io/phmsa-knowledge-graph/)**</sub>

Joins public U.S. pipeline safety data into one graph: **8,062 incidents, 5,089 enforcement cases**, pipe mileage and the federal rules they cite.

Claude agents use a **22-tool MCP server** to answer questions and draft inspection briefs, and code removes any claim that fails a check against its cited records. The agents scored about 0.92 on an 80-question development benchmark.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎨 &nbsp;[Anime-Themed Text-to-Image Generator](https://github.com/hemanthrayuduu/Naruto-Image-Generator)
<sub>`Stable Diffusion` `LoRA` `PyTorch` `Streamlit` `FastAPI` · **[Hugging Face Space](https://huggingface.co/spaces/hemanthrayudu/naruto-image-generator)**</sub>

Generates Naruto-style images from text prompts. Fine-tuned **Stable Diffusion with LoRA** on 1.2K BLIP-captioned image pairs, using progressive training and memory optimization to fit on a **single GPU**.

A full-stack app with a Streamlit frontend and FastAPI backend, plus a Gradio demo on Hugging Face Spaces.

</td>
<td width="50%" valign="top">

### ⚖️ &nbsp;[LLM SQL Comparison Tool](https://github.com/hemanthrayuduu/llm-comparison-sql-metrics)
<sub>`LoRA` `Gretel AI` `SQL` `Python` `TypeScript` `Docker` · **[live demo](https://llm-comparison-sql-metrics.onrender.com/)**</sub>

An interactive platform comparing LLMs on text-to-SQL with **real-time evaluation metrics** — accuracy, schema comprehension and latency, scored per query.

Fine-tuned an open-weight GPT model with **LoRA** on Gretel AI's synthetic text-to-SQL dataset, improving SQL-generation accuracy **40%+** over the untuned base model.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔬 &nbsp;[EnvFixer](https://github.com/hemanthrayuduu/envdoctor)
<sub>`Python` `CLI` `SARIF` `GitHub Actions` · **[on PyPI](https://pypi.org/project/envfixer/)**</sub>

Why does your code pass locally and fail in CI? A **zero-dependency** Python CLI that captures privacy-safe environment fingerprints, diffs them, and ranks the most likely root cause with a plain-English fix — with **SARIF output** for GitHub code scanning and exit codes for use as a CI gate.

Validated against a synthetic fault injector and a real-world corpus: **100% top-1 accuracy across 23 cases, no false positives.**

</td>
<td width="50%" valign="top">

### 🔭 &nbsp;[Algoscope](https://github.com/hemanthrayuduu/Algoscope)
<sub>`React` `TypeScript` `Pyodide / WASM` `D3` `Web Workers` · **[live demo](https://hemanthrayuduu.github.io/Algoscope/)**</sub>

Watch your code run. A step-through visualizer for **JavaScript and Python** — JS runs in a custom acorn-based interpreter with no `eval` or `new Function`; Python runs real CPython via Pyodide in a Web Worker.

Both feed one step model, so a single set of D3 renderers draws arrays, matrices, hash maps, linked lists, trees and graphs as the code executes — with timeline scrubbing, call-stack inspection, shareable URLs, and practice challenges with a built-in judge.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧞 &nbsp;[Magic Genie Explainer](https://github.com/hemanthrayuduu/magic-genie-explainer)
<sub>`Next.js` `TypeScript` `Gemini API` `Tailwind CSS` · **[live demo](https://magic-genie-explainer.onrender.com/)**</sub>

🏆 &nbsp;**Won the vibe-coding hackathon by vibes.diy and Cline**, built in under an hour.

Paste in complex text and get back a simple, jargon-free explanation a five-year-old could follow, generated with Google Gemini.

</td>
<td width="50%" valign="top">

### 🗂️ &nbsp;More projects

**[Spotify Podcast Recommender](https://github.com/hemanthrayuduu/spotify_podcast)** · [live demo](https://spotify-podcast-recommender.netlify.app/)<br/>
<sub>Collaborative filtering plus content-based analysis to personalize podcast discovery.</sub>

**Face Detection with Deep Learning**<br/>
<sub>Real-time CNN-based face detection in images and video streams with OpenCV and TensorFlow.</sub>

**[No-Code AI Studio](https://www.tcs.com/what-we-do/industries/banking/solution/ai-studio-data-driven-decision-making-innovation)** · TCS<br/>
<sub>The platform behind my TCS work — teams build ML models without code and publish approved models as APIs.</sub>

**[All repositories →](https://github.com/hemanthrayuduu?tab=repositories)**

</td>
</tr>
</table>

<br/>

## 🧰 &nbsp;Stack

<table>
<tr>
<td width="28%" valign="middle"><b>Microsoft AI Stack</b></td>
<td width="72%">

![Azure AI Foundry](https://img.shields.io/badge/Azure%20AI%20Foundry-0078D4?style=flat-square)
![Azure OpenAI](https://img.shields.io/badge/Azure%20OpenAI-0078D4?style=flat-square)
![Copilot Studio](https://img.shields.io/badge/Copilot%20Studio-742774?style=flat-square)
![M365 Copilot](https://img.shields.io/badge/M365%20Copilot%20Extensibility-742774?style=flat-square)
![Semantic Kernel](https://img.shields.io/badge/Semantic%20Kernel-512BD4?style=flat-square)
![AutoGen](https://img.shields.io/badge/AutoGen-0078D4?style=flat-square)
![Azure AI Search](https://img.shields.io/badge/Azure%20AI%20Search-0078D4?style=flat-square)
![Document Intelligence](https://img.shields.io/badge/AI%20Document%20Intelligence-0078D4?style=flat-square)
![Content Safety](https://img.shields.io/badge/AI%20Content%20Safety-0078D4?style=flat-square)
![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-000000?style=flat-square&logo=githubcopilot&logoColor=white)

</td>
</tr>
<tr>
<td valign="middle"><b>Azure Platform & Ops</b></td>
<td>

![Databricks](https://img.shields.io/badge/Databricks%20%2B%20Unity%20Catalog-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Azure ML Studio](https://img.shields.io/badge/Azure%20ML%20Studio-0078D4?style=flat-square)
![Azure Functions](https://img.shields.io/badge/Azure%20Functions-0062AD?style=flat-square)
![Container Apps](https://img.shields.io/badge/Azure%20Container%20Apps-0078D4?style=flat-square)
![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-0078D7?style=flat-square)
![App Insights](https://img.shields.io/badge/App%20Insights%20%2F%20Azure%20Monitor-0078D4?style=flat-square)
![Entra ID](https://img.shields.io/badge/Entra%20ID%20%2F%20RBAC-0078D4?style=flat-square)
![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?style=flat-square)

</td>
</tr>
<tr>
<td valign="middle"><b>RAG & Retrieval</b></td>
<td>

![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B6B?style=flat-square)
![Weaviate](https://img.shields.io/badge/Weaviate-00C29A?style=flat-square)

<sub>GraphRAG · hybrid retrieval · semantic search · reranking · embedding optimization · citation-grounded answers</sub>

</td>
</tr>
<tr>
<td valign="middle"><b>Agentic AI & Orchestration</b></td>
<td>

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![CrewAI](https://img.shields.io/badge/CrewAI-FF5A5F?style=flat-square)
![MCP](https://img.shields.io/badge/Model%20Context%20Protocol-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)

<sub>multi-agent orchestration · tool calling</sub>

</td>
</tr>
<tr>
<td valign="middle"><b>Document Intelligence</b></td>
<td>

![Mistral OCR](https://img.shields.io/badge/Mistral%20OCR-FA520F?style=flat-square&logo=mistralai&logoColor=white)

<sub>OCR pipelines · schema-driven extraction · structured outputs · parallel batch processing</sub>

</td>
</tr>
<tr>
<td valign="middle"><b>Evaluation & Observability</b></td>
<td>

![RAGAS](https://img.shields.io/badge/RAGAS-6E40C9?style=flat-square)
![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)

<sub>eval harnesses · LLM benchmarking & model selection · LLM-as-a-judge · retrieval metrics (MRR, top-k) · drift detection</sub>

</td>
</tr>
<tr>
<td valign="middle"><b>Fine-tuning & Training</b></td>
<td>

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Llama](https://img.shields.io/badge/Llama-0467DF?style=flat-square&logo=meta&logoColor=white)
![Stable Diffusion](https://img.shields.io/badge/Stable%20Diffusion-5A2D82?style=flat-square)

<sub>LoRA / PEFT · hyperparameter tuning · distributed GPU training</sub>

</td>
</tr>
<tr>
<td valign="middle"><b>Data & Deployment</b></td>
<td>

![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD4?style=flat-square&logo=delta&logoColor=white)
![Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![DVC](https://img.shields.io/badge/DVC-13ADC7?style=flat-square&logo=dvc&logoColor=white)

<sub>medallion architecture on Delta Lake</sub>

</td>
</tr>
<tr>
<td valign="middle"><b>Engineering</b></td>
<td>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

</td>
</tr>
</table>

<sub>**Currently exploring:** LangGraph</sub>

<br/>

<table>
<tr>
<td width="55%" valign="top">

## 🎓 &nbsp;Education

**Northeastern University** — Boston, MA<br/>
*Master of Science in AI Systems Engineering* · GPA 3.7 · <sub>Sep 2024 – Dec 2026</sub>

<sub>Data Science Engineering · NLP Methods & Tools · Knowledge Graphs with GenAI and Graph DB</sub>

**Jawaharlal Nehru Technological University** — India<br/>
*Bachelor of Technology* · <sub>Aug 2016 – Nov 2020</sub>

</td>
<td width="45%" valign="top">

## 📜 &nbsp;Certifications & awards

[![GH-600](https://img.shields.io/badge/GitHub%20Certified-Agentic%20AI%20Developer%20(GH--600)-181717?style=flat-square&logo=github&logoColor=white)](https://learn.microsoft.com/api/credentials/share/en-us/HemanthRayudu-1178/B2D5A070CEE5A331?sharingId=972A5C3E30072322)

[![Azure Databricks Platform Architect](https://img.shields.io/badge/Databricks-Azure%20Platform%20Architect-FF3621?style=flat-square&logo=databricks&logoColor=white)](https://credentials.databricks.com/0f1c5923-42f4-4178-8cf8-b9bba43985de#acc.JUfcDCkd)

[![Neo4j & Generative AI Certification](https://img.shields.io/badge/Neo4j-Generative%20AI%20Certification-4581C3?style=flat-square&logo=neo4j&logoColor=white)](https://graphacademy.neo4j.com/c/102e2467-4071-407c-9fc6-e9b3510b1937)

[![Hugging Face Agents](https://img.shields.io/badge/Hugging%20Face-Agents-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://drive.google.com/file/d/1ul2iQTv2uEwnt7n0GUHHs87-FlT97OD2/view?usp=drive_link)

[![Hugging Face MCP](https://img.shields.io/badge/Hugging%20Face-Model%20Context%20Protocol-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://drive.google.com/file/d/1CNQzOBmOCqKnkHAhkR1L39B82iH-Snba/view?usp=sharing)

[![TCS Excellence Awards](https://img.shields.io/badge/TCS-Excellence%20Awards-1F4E9C?style=flat-square)](https://drive.google.com/drive/folders/1OJcDeXo4CXrelX_kxLu_AW2AQrpGBvLq?usp=drive_link)

</td>
</tr>
</table>

<br/>

<div align="center">

### Let's talk

I love talking through architecture challenges, ML infrastructure, and applied **RAG, agentic AI, and LLM** work. I'm open to **full-time roles**, consulting on AI systems design, and collaborations — if you're working on problems that need thoughtful AI architecture and reliable systems, I'd like to hear from you.

<a href="https://www.linkedin.com/in/hemanthrayudu/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"/></a>&nbsp;<a href="https://hemanthrayudu.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>&nbsp;<a href="mailto:rayuduhemanth.r@northeastern.edu"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>

</div>
