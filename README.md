# ☁️ Cloud Architecture Chatbot

[![CI](https://github.com/yourusername/cloud-arch-chatbot/actions/workflows/ci.yml/badge.svg)](https://github.com/yourusername/cloud-arch-chatbot/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)](https://www.python.org/downloads/)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)
[![Powered by Claude](https://img.shields.io/badge/Powered%20by-Claude%20AI-blueviolet)](https://www.anthropic.com)
[![Powered by OpenAI](https://img.shields.io/badge/Also%20supports-OpenAI-412991)](https://openai.com)

> **An AI-powered CLI tool that answers cloud architecture questions, recommends the right services for your use case, and estimates costs — right from your terminal.**

---

## 🚀 What Problem Does This Solve?

Cloud architecture decisions are hard. You have to juggle:

- **Hundreds of services** across AWS, Azure, and GCP
- **Shifting pricing models** that are nearly impossible to estimate without experience
- **Architecture trade-offs** between cost, latency, scalability, and reliability
- **Hours of research** reading docs, blog posts, and Stack Overflow threads

**CloudArchBot solves this** by giving you an expert cloud architect in your terminal — one that knows real service names, real pricing, and real architecture patterns, and can have a multi-turn conversation to refine your design.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🤖 **Multi-Provider AI** | Works with both Anthropic Claude and OpenAI GPT-4o |
| 💰 **Cost Estimation** | Built-in pricing context for 15+ AWS services |
| 🏗️ **Service Suggestions** | Maps use cases to the right cloud services automatically |
| 💬 **Multi-Turn Chat** | Full conversation history for iterative design sessions |
| 📜 **History Persistence** | Save conversations to JSON for later review |
| 🎨 **Rich CLI Output** | Beautiful markdown rendering with syntax highlighting |
| 🔌 **Extensible** | Easy to add new providers, services, or pricing data |

---

## 🏛️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     User Terminal (CLI)                      │
│                     python -m src.chatbot                    │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                     chatbot.py (Orchestrator)                │
│                                                              │
│  ┌──────────────────┐    ┌───────────────────────────────┐  │
│  │  Argument Parser  │    │       SYSTEM_PROMPT           │  │
│  │  --provider       │    │  (Expert Cloud Architect)     │  │
│  │  --model          │    └───────────────────────────────┘  │
│  │  --save-history   │                                        │
│  └──────────────────┘                                        │
└─────┬─────────────────────────────────────────────────────--─┘
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│                     Core Modules                             │
│                                                              │
│  ┌──────────────────┐  ┌─────────────────┐  ┌───────────┐  │
│  │  providers.py    │  │cost_estimator.py│  │history.py │  │
│  │                  │  │                 │  │           │  │
│  │ ClaudeProvider   │  │ Pricing data    │  │ Message   │  │
│  │ OpenAIProvider   │  │ for 15+ AWS     │  │ store +   │  │
│  │ BaseProvider     │  │ services        │  │ JSON save │  │
│  └────────┬─────────┘  └────────┬────────┘  └───────────┘  │
│           │                     │                            │
│           │            ┌────────┴────────┐                  │
│           │            │service_suggester│                  │
│           │            │                 │                  │
│           │            │ Use-case →      │                  │
│           │            │ Service mapping │                  │
│           │            └─────────────────┘                  │
└───────────┼─────────────────────────────────────────────────┘
            │
            ▼
┌─────────────────────────────────────────────────────────────┐
│                     AI Provider APIs                         │
│                                                              │
│     ┌─────────────────────┐   ┌─────────────────────────┐  │
│     │  Anthropic API      │   │  OpenAI API             │  │
│     │  claude-sonnet-4    │   │  gpt-4o                 │  │
│     │  /v1/messages       │   │  /v1/chat/completions   │  │
│     └─────────────────────┘   └─────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow

```
User Input
    │
    ├──► Cost keywords detected? ──► Enrich with pricing context
    │
    ├──► Service keywords detected? ──► Inject service suggestions
    │
    ▼
[Enriched prompt + conversation history]
    │
    ▼
AI Provider (Claude / OpenAI)
    │
    ▼
Markdown response rendered in terminal
    │
    ▼
Added to conversation history (in-memory + optional JSON)
```

---

## 📁 Project Structure

```
cloud-arch-chatbot/
├── src/
│   ├── __init__.py
│   ├── chatbot.py           # Main CLI entry point & chat loop
│   ├── providers.py         # Claude & OpenAI provider abstraction
│   ├── cost_estimator.py    # AWS pricing data & estimation logic
│   ├── service_suggester.py # Use-case → service mapping
│   └── history.py           # Conversation history management
├── tests/
│   ├── __init__.py
│   ├── test_cost_estimator.py
│   ├── test_service_suggester.py
│   └── test_history.py
├── .github/
│   └── workflows/
│       └── ci.yml           # GitHub Actions CI pipeline
├── .env.example             # Environment variable template
├── .gitignore
├── LICENSE
├── README.md
├── requirements.txt
└── setup.py
```

---

## ⚙️ Setup Instructions

### Prerequisites

- Python **3.9+**
- An API key from [Anthropic](https://console.anthropic.com) or [OpenAI](https://platform.openai.com/api-keys)

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/cloud-arch-chatbot.git
cd cloud-arch-chatbot
```

### 2. Create a virtual environment

```bash
python -m venv venv

# On macOS/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure your API key

```bash
cp .env.example .env
```

Edit `.env` and add your key(s):

```env
# For Claude (recommended)
ANTHROPIC_API_KEY=sk-ant-your-key-here

# For OpenAI (optional)
OPENAI_API_KEY=sk-your-openai-key-here
```

Load the env file:

```bash
# macOS/Linux
export $(cat .env | xargs)

# Or use python-dotenv (already a dependency):
# It loads automatically when you run the chatbot
```

### 5. Run the chatbot

```bash
# Using Claude (default)
python -m src.chatbot

# Using OpenAI
python -m src.chatbot --provider openai

# Specify a model
python -m src.chatbot --provider claude --model claude-opus-4-20250514

# Save conversation history
python -m src.chatbot --save-history

# Or if installed via pip:
cloudarchbot --provider claude
```

---

## 💬 Example Conversations

```
You: Design a scalable REST API for a startup expecting 1M requests/day

☁️ CloudArchBot: Here's a production-ready architecture for 1M req/day (~11.5 req/s avg):

## Recommended Stack

**API Layer**: API Gateway (HTTP API) + Lambda
- HTTP API is 70% cheaper than REST API for this use case
- Lambda handles burst traffic automatically
- Estimated cost: ~$3.50/million requests

**Database**: DynamoDB (On-Demand)
- Perfect for variable startup traffic patterns
- No capacity planning needed
- Cost: ~$1.25/million writes, $0.25/million reads
...
```

```
You: Compare ECS Fargate vs EKS for running 20 microservices

☁️ CloudArchBot:
## ECS Fargate vs EKS — Decision Matrix

| Factor | ECS Fargate | EKS |
|--------|-------------|-----|
| Operational overhead | Low | High |
| Learning curve | Gentle | Steep |
| Cost (20 services) | ~$200-400/mo | ~$272+/mo (cluster fee) |
| Ecosystem | AWS-native | Cloud-agnostic |
| Best for | AWS-committed teams | Multi-cloud / K8s expertise |

**Recommendation for 20 microservices**: Start with ECS Fargate...
```

---

## 🧪 Running Tests

```bash
# Run all tests
pytest tests/ -v

# With coverage report
pytest tests/ -v --cov=src --cov-report=term-missing

# Run a specific test file
pytest tests/test_cost_estimator.py -v
```

---

## 🔧 Configuration Options

| CLI Flag | Default | Description |
|---|---|---|
| `--provider` | `claude` | AI provider: `claude` or `openai` |
| `--model` | Provider default | Specific model string |
| `--save-history` | `false` | Save chat to JSON file |

### In-Chat Commands

| Command | Description |
|---|---|
| `help` | Show available commands |
| `clear` | Reset the conversation |
| `history` | View conversation log |
| `exit` / `quit` | Exit the chatbot |

---

## 🗺️ Roadmap

- [ ] **Azure & GCP support** — Extend pricing data and service suggestions beyond AWS
- [ ] **Terraform snippet generation** — Auto-generate IaC for recommended architectures
- [ ] **Web UI** — Streamlit or FastAPI frontend for non-CLI users
- [ ] **Architecture diagram export** — Generate Mermaid or Draw.io diagrams
- [ ] **Cost comparison mode** — Side-by-side cost breakdown for architecture options
- [ ] **Prompt templates** — Pre-built prompts for common architecture patterns

---

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/add-azure-pricing`
3. Make your changes with tests
4. Run `pytest` to ensure all tests pass
5. Submit a pull request

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgements

- [Anthropic](https://www.anthropic.com) for the Claude API
- [OpenAI](https://openai.com) for the GPT API
- [Rich](https://github.com/Textualize/rich) for beautiful terminal output
- AWS [Pricing Calculator](https://calculator.aws) for reference pricing data

---

<p align="center">Built with ☁️ and ❤️ — Happy Architecting!</p>
