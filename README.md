# 🛠️ AI-Powered DevOps Troubleshooting Assistant

> An LLM-powered log analysis and incident response tool that automatically detects failures, generates root-cause analysis reports, and provides actionable remediation steps — bridging Generative AI with cloud infrastructure.

---

## 🚀 Demo
> _Coming soon — will be updated with screenshots and live demo link_

---

## 🧠 About The Project

DevOps engineers spend hours manually reading logs, identifying root causes, and figuring out fixes. This assistant automates that entire workflow using **LLMs and NLP**:

1. Ingests real-time logs from AWS CloudWatch
2. Uses NLP pattern recognition to detect anomalies and failures
3. Generates a structured root-cause analysis (RCA) report
4. Provides step-by-step remediation recommendations using prompt engineering

---

## ⚙️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Python |
| AI Orchestration | LangChain |
| LLM | OpenAI API / Gemini API |
| NLP | Pattern Recognition, Text Classification |
| Backend API | FastAPI |
| Cloud | AWS EC2, CloudWatch |
| Containerization | Docker |
| Prompt Engineering | Custom Templates |

---

## ✨ Features

- 📋 Real-time log ingestion from AWS CloudWatch
- 🔍 NLP-based anomaly and failure pattern detection
- 📝 Automated Root Cause Analysis (RCA) report generation
- 🔧 Step-by-step remediation for common failures:
  - OOM (Out of Memory) errors
  - Pod crashes (Kubernetes)
  - Timeout failures
  - Service unavailability
- 🐳 Fully containerized with Docker
- ☁️ Deployed on AWS EC2

---

## 🏗️ Architecture

```
AWS CloudWatch Logs (Real-time)
    ↓
Log Ingestion Service (FastAPI)
    ↓
NLP Pattern Recognition → Anomaly Detection
    ↓
LangChain + LLM → Root Cause Analysis
    ↓
Prompt Engineering Templates → Remediation Steps
    ↓
RCA Report (JSON / Markdown)
    ↓
Alert / Dashboard
```

---

## 📁 Project Structure

```
devops-ai-assistant/
├── app/
│   ├── main.py            # FastAPI entry point
│   ├── log_ingestor.py    # CloudWatch log fetcher
│   ├── analyzer.py        # NLP anomaly detection
│   ├── rca_generator.py   # LLM-based RCA report
│   └── remediation.py     # Prompt-based fix recommendations
├── prompts/
│   └── templates.py       # Prompt engineering templates
├── docker/
│   └── Dockerfile
├── requirements.txt
└── README.md
```

---

## 🛠️ Setup & Installation

```bash
# Clone the repo
git clone https://github.com/sarthakt86/sarthakt86.git
cd devops-ai-assistant

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set environment variables
export OPENAI_API_KEY=your_openai_api_key
export AWS_ACCESS_KEY_ID=your_aws_key
export AWS_SECRET_ACCESS_KEY=your_aws_secret
export AWS_REGION=us-east-1

# Run with Docker
docker build -t devops-assistant .
docker run -p 8000:8000 devops-assistant

# Or run directly
uvicorn app.main:app --reload
```

---

## 📌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/ingest/logs` | Feed log data manually |
| GET | `/analyze` | Run NLP anomaly detection |
| GET | `/rca` | Get Root Cause Analysis report |
| GET | `/remediate` | Get step-by-step fix |

---

## 🗺️ Roadmap

- [x] Log ingestion from CloudWatch
- [x] NLP pattern detection
- [x] LLM-based RCA generation
- [x] Prompt-engineered remediation
- [x] Docker containerization
- [x] AWS EC2 deployment
- [ ] Slack/PagerDuty alert integration
- [ ] Grafana dashboard integration
- [ ] Support for GCP & Azure logs
- [ ] Fine-tuned model for DevOps logs

---

## 👨‍💻 Author

**Sarthak Tiwary**
- 📧 sarthaktiwary01@gmail.com
- 🔗 [LinkedIn](https://www.linkedin.com/in/sarthak-tiwary-4b7639237/)
- 🐙 [GitHub](https://github.com/sarthakt86/sarthakt86)
