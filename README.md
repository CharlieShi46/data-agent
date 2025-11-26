# 🧠 DATA-AGENT — LLM-Powered Data Analysis Agent

DATA-AGENT is a lightweight, extensible data-analysis assistant powered by LLMs and LangGraph.  
It allows users to upload structured data (CSV/DB) and query it in natural language, producing insights, summaries, and analytical outputs through automated tool-calling and reasoning.

This project demonstrates how to build a functional **LLM + Tools + Memory** agent for data analytics using Python.

---

## 🚀 Features

- **Natural Language Querying**  
  Ask questions like:  
  *“Which customer segment has the highest churn risk?”*  
  *“Show me the top 10 rows grouped by contract type.”*

- **LangGraph Workflow Orchestration**  
  Graph-based control flow for reasoning, tool-calling, and error handling.

- **SQL Database Integration**  
  Includes an example SQLite interface (`test_db.py`) for structured querying.

- **CSV Data Analysis**  
  Built-in example dataset (`telco_data.csv`) for quick testing.

- **Easy Extensibility**  
  Add more tools (plotting, stats, ML models) with minimal changes.

---

## 📁 Project Structure
