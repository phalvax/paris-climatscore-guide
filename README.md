# 🌿 ClimatScore Guide — pointing project managers to the right climate resources

> A city project scores low on a climate self-assessment: what should its manager read next? A team prototype that turns questionnaire answers into precise, cited pointers to the City's own resources, and says nothing when no source covers the topic.

**Albert School × Ville de Paris · Business Deep Dive (BDD_3) · November 2026 · team of 5**

> 🔒 **Carried out under a data-use agreement with the City of Paris.** The City's data, the case documents, the results, the code and the deliverables are confidential and stay private. This page only describes the kind of work done and the skills used: it contains no City data, no result and no recommendation.

---

## The problem
At each key stage of a project, City project managers fill in a self-assessment questionnaire linked to the Paris Climate Plan and get a score per theme. The score measures, but it does not guide: someone who scores zero on a question does not know which guide, charter or toolbox would help them improve the project while it can still change.

## What we built
```mermaid
flowchart LR
    A[Self-assessment answers<br/>test environment] --> B[Answer selection<br/>weakest answers first]
    C[City resources<br/>guides · charters · toolkits] --> D[Page-level<br/>passage index]
    B --> E[Search<br/>keyword-based]
    D --> E
    E --> F{A source covers<br/>the topic?}
    F -- yes --> G[Pointer: exact excerpt<br/>+ document + page]
    F -- no --> H[Abstain:<br/>no source found]
    G --> I[Web interface<br/>PDF opened at the page,<br/>passage highlighted]
    H --> I
    G --> J[Evaluation bench]
    H --> J
```

| Workstream | What it involved |
|---|---|
| **Assessment data** | Reading questionnaire answers from the City's open-data platform API, in a test environment, and selecting the answers worth improving; a documented set of fictitious assessments to test on |
| **Resource corpus** | The City's guides and charters split into page-level passages, so that every pointer can name its document and page |
| **Search & agent** | Keyword search (BM25) and an extractive agent: for each weak answer, a few sentences copied word for word from a resource, with the document and page, or an explicit abstention. A conversational mode where a language model writes sentences, each one checked against an exact excerpt |
| **Interface** | A lightweight web app (FastAPI + plain HTML/CSS/JS): pointers per answer, the PDF opened at the right page with the passage highlighted, a free question on an answer, and a "Useful?" feedback button |
| **Evaluation** | Automatic checks of the business rules on every output, a check that every quoted excerpt really appears in its source, a reference set of questions, two language models used as judges with their agreement measured, and a protocol for human review |
| **Team workflow** | Five people with one role each on one repository: a journal entry required on every commit (git hooks), tests run before every push, a written log of failed attempts and lessons, and an AI "scope guardian" that challenges each design change against the brief |

**My role:** evaluation, written note and pitch. I built the evaluation bench (rule checks, citation-fidelity check, LLM-as-a-judge with two models and their agreement), prepared the human-review protocol, wrote the 2–4 page note and the final presentation, and tested semantic search and model-based passage selection.

## What I take away from it
- **"I don't know" is a feature.** Abstention has to be designed and measured like any other answer.
- **Quote, don't paraphrase.** When every pointer is an exact excerpt with a page, anyone can check it in seconds.
- **AI judges are not ground truth.** Two models judging the same outputs often disagree, so no relevance figure means much until humans have judged a sample.
- **Keyword search misses what is not written.** A document can cover a topic without ever using its acronym or usual name.
- **Write everything down in the repository.** With a journal, a failed-attempts log and a progress file per person, switching teammate or AI assistant loses nothing.

## Skills
| Area | Tools & methods |
|---|---|
| Retrieval & LLMs | Extractive RAG, BM25, semantic search (tested), Claude and Gemini APIs, grounded generation with citation checks, abstention |
| Evaluation | Rule-based output checks, citation fidelity, LLM-as-a-judge, inter-judge agreement, reference set, human-review protocol |
| Data | Python, REST API (open-data platform), PDF parsing and highlighting (PyMuPDF) |
| Apps | FastAPI, HTML / CSS / JavaScript, Streamlit (backup interface) |
| Engineering | Git & GitHub, git hooks, pytest, GitHub Actions, uv |
| Climate & public policy | Paris Climate Plan 2024–2030, urban-planning and sustainable-building guidelines |

`Python` `RAG` `BM25` `LLM-as-a-judge` `Claude` `Gemini` `FastAPI` `PyMuPDF` `pytest` `evaluation`

---

### 🇫🇷 En bref
Cas d'entreprise Albert School × Ville de Paris (Business Deep Dive, novembre 2026, équipe de 5). À partir des réponses d'un chef de projet au questionnaire d'auto-évaluation climat de la Ville, notre prototype l'oriente vers des passages précis (document et page) des ressources de la Ville, ou s'abstient quand aucune source ne couvre le sujet. J'étais responsable de l'évaluation (contrôle automatique des règles, fidélité des citations, juges IA et leur accord, protocole de relecture humaine), de la note et de la soutenance. **Projet sous accord d'utilisation des données de la Ville** : données, résultats, code et livrables restent privés ; cette page ne décrit que la nature du travail et les compétences mobilisées.
