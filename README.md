
# LangChain + Google Gemini AI Agent – Structured JSON Query Response

This project is a **Jupyter Notebook implementation** of an AI agent built with **LangChain** and **Google AI Studio’s Gemini models**.  
It securely handles API keys, processes natural language queries, and returns **Pydantic-validated structured JSON** containing `description`, `pros`, `cons`, and `conclusion`.

---

## 📌 Project Overview
This notebook demonstrates:
1. **Secure credential handling** using `getpass` and environment variables.
2. **Integration of Google Gemini 1.5 models** with LangChain.
3. **Prompt engineering** for structured JSON output.
4. **Data validation** using Pydantic’s schema enforcement.
5. **End-to-end AI pipeline** from prompt creation to structured output.

---

## 🚀 Features
- **🔑 Secure API Key Input** – Users enter their Google AI Studio API key without exposing it in code.
- **🤖 Gemini AI Integration** – Uses `gemini-1.5-flash` (or `gemini-1.5-pro`) for fast, accurate responses.
- **📋 Structured Output** – Enforces JSON output with `description`, `pros`, `cons`, and `conclusion`.
- **🛡 Error Handling Ready** – Can be extended to handle `JSONDecodeError` from unstructured outputs.
- **💡 Reusable Chain** – Easily adapt the notebook for other structured AI tasks.

---

## 🛠 Tech Stack
- **Python 3.10+**
- **Jupyter Notebook**
- [LangChain](https://www.langchain.com/) – LLM orchestration
- [Google Generative AI](https://ai.google/) – Gemini 1.5 models
- [Pydantic](https://docs.pydantic.dev/) – Schema & validation
- `getpass` – Secure credential input

---

## 📂 Project Structure
├── main.py                 # Main Python script for executing the project
├── notebook.ipynb          # Jupyter Notebook for data exploration and analysis
└── README.md               # Project documentation

