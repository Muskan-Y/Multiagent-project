# Multiagent Airline Project

This project contains Jupyter notebooks that demonstrate multi-agent workflows built with CrewAI. It includes examples for research and writing, support quality assurance, parallel agents, persistent memory, and event planning with human intervention.

## Features

- CrewAI agents with role-specific goals and backstories
- Research and presentation-ready airline content generation
- Support-agent and quality-assurance workflows
- Web search and website scraping tools
- Optional persistent memory using Chroma
- Human approval and feedback for selected tasks

## Project Files

- `agents.ipynb` - Research and technical-writing agent workflow
- `human_intervention.ipynb` - Event planning crew with human input
- `parallel agents.ipynb` - Customer-support agents and dynamic scraping
- `test.ipynb` - Azure OpenAI, memory, and dynamic task experiments
- `utils.py` - API-key helper functions
- `crew_memory/` - Local vector-memory data (ignored by Git)
- `Airline_Project.pdf` - Project reference or report
- `Airline_Project.pptx` - Project presentation

## Requirements

- Python 3.10 or later
- Jupyter Notebook or JupyterLab
- A Groq API key, a Serper API key, or Azure OpenAI credentials, depending on the notebook

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Muskan-Y/Multiagent-project.git
   cd Multiagent-project
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

3. Install Jupyter and the project libraries:

   ```bash
   python -m pip install jupyter crewai crewai-tools langchain-groq langchain-chroma langchain-community chromadb
   ```

4. Create a `.env` file in the project root:

   ```env
   GROQ_API_KEY=your_groq_api_key
   SERPER_API_KEY=your_serper_api_key
   AZURE_OPENAI_KEY=your_azure_openai_key
   AZURE_OPENAI_ENDPOINT=your_azure_openai_endpoint
   AZURE_OPENAI_DEPLOYMENT=your_azure_deployment_name
   AZURE_OPENAI_API_VERSION=2025-01-01-preview
   ```

5. Start Jupyter:

   ```bash
   jupyter notebook
   ```

Open the notebook you want to run and execute the cells in order.

## Notebook Overview

### agents.ipynb

Creates a researcher and technical writer. The crew researches a selected or custom topic and converts the findings into presentation-ready content.

### human_intervention.ipynb

Defines venue, logistics, and marketing agents for event planning. The venue and logistics tasks allow human input, while results can be saved to JSON or Markdown files.

### parallel agents.ipynb

Demonstrates support and quality-assurance agents that answer customer inquiries using dynamically provided URLs and scraping tools.

### test.ipynb

Contains Azure OpenAI integration, Chroma-backed memory setup, and dynamic multi-agent task examples.
