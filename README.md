# ⚡ n8n Workflows: Enterprise Data & AI Automation

<p align="center">
  <img src="https://img.shields.io/badge/n8n-Self--Hosted-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/Docker-Containers-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Fedora-Workstation-51A2DA?style=for-the-badge&logo=fedora&logoColor=white" alt="Fedora" />
  <img src="https://img.shields.io/badge/llama.cpp-Local_LLM-0B132B?style=for-the-badge&logo=c%2B%2B&logoColor=white" alt="llama.cpp" />
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="License" />
</p>

Reusable workflow collection and automation pipelines for **self-hosted n8n**, focused on Data Engineering, B2B process automation, and on-premise **Private AI** with LGPD/GDPR compliance.

---

## 🛠️ Tech Stack & Host Environment

* **Workflow Orchestration:** Self-Hosted `n8n`
* **Host OS:** Fedora Workstation (Enterprise Linux)
* **Containerization:** Docker & Docker Compose
* **Private AI Engine:** Local `llama.cpp` OpenAI-compatible server (`:8081`) + Hybrid Gateway (`:8085`)
* **Languages & Formats:** JSON, Python, Bash, SQL

---

## 📁 Repository Structure

```text
n8n-workflows/
├── workflows/
│   └── ia-local/
│       └── fatorial-qwen.json  # Local code generation and analysis via local LLM API
├── .gitignore
└── README.md
```

---

## 🚀 Available Workflows

### 🧠 Local AI & Private Automation (`/workflows/ia-local`)

**Local LLM Code Generation:** Automated `n8n` workflow connected to a local OpenAI-compatible `llama.cpp` endpoint (`http://127.0.0.1:8081/v1`).

Processes code generation and technical analysis requests without sending sensitive company data to external cloud APIs.

---

## ⚙️ How to Import and Run

### 1. Prerequisites
Make sure Docker and your local `llama.cpp` server (`:8081`) are running:

```bash
# Verify local llama.cpp OpenAI-compatible endpoint
curl -s http://127.0.0.1:8081/health
```

### 2. Start n8n with Docker
```bash
docker run -d \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

### 3. Import the Workflow
1. Open the `n8n` dashboard at `http://localhost:5678`.
2. Click **Workflows > Import from File**.
3. Select the desired `.json` file inside `workflows/ia-local/`.
4. Update the HTTP Request / credentials nodes to point to your local `llama.cpp` server (`http://host.docker.internal:8081/v1` or your Docker bridge IP).

---

## 🔒 Privacy & Compliance (LGPD / GDPR)

All workflows in this repository are built around **Private AI (On-Premise)** principles. Data processed by `n8n` nodes and local `llama.cpp` models stays strictly inside your local machine or corporate network, ensuring zero sensitive data leakage.

---

## 👨‍💻 Author

**Marcos Vasconcellos de Andrade**  
Data Engineer & Applied AI Architect | Private LLMs (`llama.cpp`) & B2B Automation (`n8n`, Python, Docker)

- **Technical Blog:** [Data Architecture & AI Insights](https://marcos-data-engineer.github.io/blog/)
- **Portfolio:** [marcos-data-engineer.github.io](https://marcos-data-engineer.github.io/dataengineer.github.io/)
- **LinkedIn:** [linkedin.com/in/marcos-data-engineer](https://www.linkedin.com/in/marcos-data-engineer)
- **GitHub:** [@marcos-data-engineer](https://github.com/marcos-data-engineer)

⭐ If this repository helps your automation projects, feel free to leave a star!
