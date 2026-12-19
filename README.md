# Expense Approval Agent using LangGraph, Ollama & LangSmith

## 📌 Project Overview

The **Expense Approval Agent** is an AI-powered expense management application developed using Python, LangGraph, Ollama, and LangSmith.

The application analyzes employee expenses using a Large Language Model (LLM) and manages the approval process through an automated workflow with Human-in-the-Loop decision-making.

LangSmith is integrated to trace, monitor, and debug the execution of the AI application.

## 🎯 Project Objectives

- Automate employee expense analysis using an LLM.
- Implement conditional expense approval workflows.
- Introduce human approval for higher-value expenses.
- Monitor AI execution using LangSmith.
- Track workflow execution and debugging information.

## 🚀 Key Features

1. **AI Expense Analysis** – Uses Llama 3.2 to analyze employee expense details and generate recommendations.
2. **Automatic Approval** – Automatically approves expenses of ₹500 or below.
3. **Human-in-the-Loop** – Requests human approval for expenses above ₹500.
4. **Approval and Rejection** – Supports human decisions to approve or reject expenses.
5. **Workflow Management** – Uses LangGraph to manage execution and conditional routing.
6. **LLM Observability** – Uses LangSmith to monitor and trace AI application executions.
7. **State Management** – Uses InMemorySaver to maintain workflow state during execution.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| LangGraph | Workflow orchestration |
| LangSmith | LLM tracing and monitoring |
| Ollama | Local LLM integration |
| Llama 3.2:1b | AI expense analysis |
| Human-in-the-Loop | Manual approval process |

## 🔄 Application Workflow

```text
              START
                |
                v
         Analyze Expense
                |
                v
          Check Amount
                |
         +------+------+
         |             |
      <= ₹500        > ₹500
         |             |
         v             v
      APPROVE     Human Approval
                       |
                 +-----+-----+
                 |           |
              Approved    Rejected
                 |           |
                 v           v
              APPROVE      REJECT
                 |           |
                 +-----+-----+
                       |
                      END
```

## 📂 Project Structure

```text
LangSmith/
│
├── main.py
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd LangSmith
```

### Step 3: Install Required Packages

```bash
pip install langchain-ollama langgraph langsmith python-dotenv
```

### Step 4: Install and Configure Ollama

Make sure Ollama is installed and running.

Download the required model:

```bash
ollama pull llama3.2:1b
```

### Step 5: Configure LangSmith

Create a LangSmith account and generate an API key.

Configure the following environment variables in your terminal:

```cmd
set LANGSMITH_TRACING=true
set LANGSMITH_API_KEY=YOUR_LANGSMITH_API_KEY
set LANGSMITH_PROJECT=main
set LANGSMITH_ENDPOINT=https://api.smith.langchain.com
```

### Step 6: Run the Application

```bash
python main.py
```

## 💬 Sample Execution

### Scenario 1: Automatic Approval

**Input:**

```text
Employee Name: Maha
Expense Description: Office Stationery
Expense Amount: 300
```

**Expected Output:**

```text
Expense approved!

Status: Expense approved successfully
```

### Scenario 2: Human Approval

**Input:**

```text
Employee Name: Maha
Expense Description: Software License Purchase
Expense Amount: 1500
```

**Expected Output:**

```text
HUMAN APPROVAL REQUIRED

Enter approved or rejected: approved

Expense approved!

Status: Expense approved successfully
```

## 📊 LangSmith Monitoring

LangSmith is integrated to observe and monitor the AI application's execution.

**Monitoring capabilities:**

- Execution trace visualization
- Input and output tracking
- LLM execution monitoring
- Workflow node tracking
- Run status monitoring
- Execution time visibility
- Debugging and observability

## 📚 Learning Outcomes

- Understanding LangGraph state-based workflows.
- Integrating local LLMs using Ollama.
- Implementing Human-in-the-Loop workflows.
- Configuring LangSmith tracing.
- Monitoring and debugging LLM applications.
- Understanding AI observability.

## 👩‍💻 Author

**Maha Sruthy K N**

Computer Science and Engineering Student

## 🙌 Acknowledgement

Special thanks to **Sarveshwar Academy** for providing continuous learning opportunities and guidance in exploring Generative AI, LangGraph, and LangSmith.

---

⭐ If you find this project useful, consider giving it a star!
