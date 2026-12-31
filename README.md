# 🏥 PersonaAI – AI-Powered Virtual Hospital Receptionist

**PersonaAI is an Agentic AI prototype that helps coordinate hospital operations through natural conversations.**

Built using Python, LangChain and Large Language Models (LLMs), it understands patient requests and routes them to the appropriate hospital workflows.

## ✨ Features

- Appointment requests and cancellations
- Doctor unavailability reporting
- Billing and laboratory enquiries
- AI-powered tool selection and execution
- Multi-turn conversational interaction

## 🎥 Demo

![PersonaAI Demo](https://youtu.be/v9LHorcDWM4)

**Technologies:** Python | LangChain | Agentic AI | Generative AI | Ollama | Google Gemini

## ⚙️ Tech Stack

| Technology | Usage |
|---|---|
| Python | Application development |
| LangChain | AI agent and tool orchestration |
| Ollama | Local LLM execution |
| Google Gemini | Cloud LLM option |
| Python Functions | Hospital workflow tools |
| Jupyter Notebook | Development and demonstration |

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd PersonaAI
```

### 2. Create and activate a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start Ollama

Install Ollama from https://ollama.com/download.

Open a terminal and start the Ollama service:

```bash
ollama serve
```

Open another terminal and download the model:

```bash
ollama pull gpt-oss
```

Make sure Ollama is running before starting the notebook. The model name must match the one configured in the Python code.

### 5. Run PersonaAI

```bash
jupyter notebook
```

Open the notebook inside the `notebooks/` folder and execute the cells.

## 🔐 API Key Security

Ollama runs locally and does not require a Google API key.

If using the Google Gemini option, create a local `.env` file and configure:

```env
GOOGLE_API_KEY=your_api_key_here
```

Never upload `.env` or expose API credentials on GitHub. Use `.env.example` as a template.

## 📌 Project Scope

This is a prototype built with synthetic sample data and simulated hospital department workflows. It is not connected to real hospital systems, patient records, billing platforms or laboratories.

## 🚀 Future Enhancements

- SQL database integration
- Retrieval-Augmented Generation (RAG)
- Secure hospital API integration
- Authentication and audit logging
- Deployment and monitoring

## 👩‍💻 Author

**M. Samyuktha**

Data Engineering | Generative AI | Agentic AI

[GitHub](https://github.com/samyumobi) | [LinkedIn](https://www.linkedin.com/in/samyuktha-mantri/) | [Medium](https://medium.com/@samyukthamantri)
