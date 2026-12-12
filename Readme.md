# City Intelligence Agent

An AI-powered city assistant built using **Python, LangChain, and Google Gemini**. It provides city-related information by using external tools for real-time weather updates and web search.

## Features

- **Weather Information:** Retrieves current weather details of any city using the OpenWeatherMap API.
- **News Search:** Fetches relevant city-related news using Tavily Search.
- **Manual Tool Calling:** Implements the LLM tool-calling process, including tool selection, execution, and message handling.
- **Autonomous Agent:** Uses LangChain's `create_agent` abstraction to manage tool execution automatically.
- **Human-in-the-Loop:** Requests user approval before executing agent tool calls.

## Tech Stack

- Python
- LangChain
- Google Gemini
- LangGraph / LangChain Agents
- Tavily Search API
- OpenWeatherMap API
- Jupyter Notebook

## Project Structure

```text
city-intelligence-agent/
│
├── notebooks/
│   ├── 01_manual_tool_call_agent.ipynb
│   └── 02_autonomous_agent.ipynb
│
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/city-intelligence-agent.git
cd city-intelligence-agent
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API keys

Create a `.env` file in the project root using `.env.example` as a reference.

Add your own credentials for:

- OpenWeatherMap
- Tavily
- Google Gemini

**Never commit your `.env` file.**

### 5. Run the notebooks

Open the `notebooks` folder using Jupyter Notebook or VS Code and execute the notebooks.

## Learning Objectives

This project explores:

- LLM tool calling
- Agent execution loops
- Autonomous AI agents
- Tool integration
- Human-in-the-loop workflows
- LangChain agent architecture

## Author

Chandan Singh

B.Tech | Artificial Intelligence and Machine Learning
