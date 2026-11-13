# Resume Screener

An experimental Python project that explores using a locally hosted LLM to compare a candidate's resume against a job description.

## Overview

The current prototype uses **LangChain** and **Ollama (Gemma 3 4B)** to pass resume and job-description text to a language model and print its assessment.

The goal is to explore how LLMs can assist with preliminary resume-to-job matching without depending on paid cloud APIs.

## Tech Stack

- Python
- LangChain
- Ollama
- Gemma 3 4B
- `langchain-ollama`
- `langchain-core`

## Current Features

- Reads resume and job-description text files.
- Constructs a comparison prompt using LangChain.
- Runs inference using a locally hosted Gemma 3 4B model.
- Prints the generated response.

## Project Structure

```text
resume_screener/
├── DATA/
│   └── books/
│       ├── dummy_resume.txt
│       └── dummy_jd.txt
├── app.py
├── utils.py
├── doc_rag.py
├── rag_followup.py
├── test.py
└── requirement.txt
```

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/ikraamasayed/resume_screener.git
cd resume_screener
```

### 2. Create a virtual environment

```bash
uv venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
uv pip install -r requirement.txt
```

### 4. Install and run Ollama

Install Ollama and pull the model:

```bash
ollama pull gemma3:4b
```

Ensure the Ollama service is running before executing the Python script.

### 5. Run the application

```bash
python app.py
```

**Note:** The current script expects `dummy_resume.txt` and `dummy_jd.txt` in the working directory, whereas the committed sample files are in `DATA/books/`. Update the paths in `app.py` before running it.

## Keyboard Shortcuts

CLI script — standard terminal shortcuts:
- `Ctrl+C` — Interrupt
- `↑` / `↓` — Command history
- `Ctrl+L` — Clear screen

## Current Limitations

- No PDF or DOCX resume upload.
- No web interface in the verified implementation.
- No structured scoring or candidate ranking.
- No database or user management.
- No automated tests.
- RAG implementation is unfinished.

## Potential Improvements

1. Support PDF and DOCX resume extraction.
2. Accept job descriptions and resumes through an API.
3. Return structured JSON containing matched skills, missing skills, and evidence.
4. Add explainable scoring instead of relying on a free-form LLM response.
5. Add input validation and automated tests.
6. Evaluate the model's consistency against a small set of labelled examples.

## Learning Objectives

This project explores local LLM inference, prompt construction, LangChain model integration, and the early stages of document-processing workflows.

## Contributor Assessment

**Would a new contributor understand this project today?**

**Mostly.** The README is thorough with setup, limitations, and improvements.

**Strengths:**
- Clear tech stack and architecture overview
- Step-by-step setup with Ollama commands
- Honest about path issue (DATA/books vs working dir)
- Specific, actionable improvement list

**Gaps for contributors:**
- No `CONTRIBUTING.md` or contribution guidelines
- No issue templates
- No `.env.example` (though config is minimal)
- `requirement.txt` vs `requirements.txt` naming inconsistency
- Path bug in `app.py` not fixed — contributor must edit code to run
- No tests or test instructions
- RAG modules (`doc_rag.py`, `rag_followup.py`) not documented

**Recommended first steps for a new contributor:**
1. Fix the path issue in `app.py` (use `DATA/books/` paths or add CLI args)
2. Add `CONTRIBUTING.md` with code style, PR process
3. Rename `requirement.txt` → `requirements.txt`
4. Add `.env.example` for future config (Ollama host, model name)
5. Add `pytest` tests for prompt construction and parsing
6. Document the RAG modules or remove if unused

## Status

Experimental prototype. Not intended for production recruitment decisions.

**Author:** [Ikraama Sayed](https://github.com/ikraamasayed)