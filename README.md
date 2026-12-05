# 🤖 Autonomous AI Research Agent

An intelligent, multi-agent research system that autonomously searches the web, gathers information, generates structured research reports, and verifies output quality using AI-powered evaluation.

The system uses a **LangGraph-based multi-agent architecture** with specialized agents for searching, summarization, report generation, and verification. It integrates model routing, persistent memory, semantic caching, security guardrails, and LLM-based evaluation to improve reliability, efficiency, and research quality.

---

## 🚀 Key Features

- **Multi-Agent Research Workflow:** Uses a four-agent architecture (Search → Summarize → Write → Verify) to automate the complete research process.
- **Autonomous Web Research:** Searches the web and collects relevant information based on user queries.
- **Critic-Based Verification:** A dedicated verification agent reviews generated reports for accuracy, relevance, completeness, and quality.
- **Multi-Model LLM Gateway:** Integrates TensorZero with GPT-4o and Groq fallback mechanisms and retry handling for reliable model requests.
- **Three-Tier Memory Architecture:** Uses Redis for short-term memory, PostgreSQL with pgvector for long-term memory, and semantic caching for efficient context retrieval.
- **AI Security Guardrails:** Integrates AWS Bedrock Guardrails to help detect and mitigate unsafe inputs and outputs.
- **AI Red-Team Dashboard:** Tests prompt injection and jailbreak attack scenarios, including XPIA, Crescendo, and Skeleton Key.
- **LLM-as-a-Judge Evaluation:** Evaluates generated research reports based on relevance, completeness, hallucination risk, and overall quality.
- **Report Export:** Generates research reports in TXT, PDF, and JSON formats.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User Research Query] --> B[Input Validation & Guardrails]
    B --> C[LangGraph Orchestrator]

    C --> D[Search Agent]
    D --> E[Summarization Agent]
    E --> F[Writing Agent]
    F --> G[Verification Agent]

    G --> H{Quality Check}
    H -->|Needs Improvement| F
    H -->|Approved| I[Final Research Report]

    I --> J[TXT / PDF / JSON Export]

    K[TensorZero LLM Gateway] -.-> D
    K -.-> E
    K -.-> F
    K -.-> G

    L[Redis - Short-Term Memory] -.-> C
    M[PostgreSQL + pgvector - Long-Term Memory] -.-> C
    N[Semantic Cache] -.-> K

    O[AWS Bedrock Guardrails] -.-> B
    P[LangSmith Evaluation] -.-> G
```

---

## 🔄 Research Workflow

### 1. Search Agent
- Receives the research query.
- Searches the web for relevant information.
- Collects useful sources and research material.

### 2. Summarization Agent
- Processes the collected information.
- Extracts important facts and key insights.
- Removes irrelevant or repetitive information.

### 3. Writing Agent
- Converts summarized information into a structured research report.
- Organizes findings into meaningful sections.
- Generates a readable and informative report.

### 4. Verification Agent
- Reviews the generated report.
- Evaluates relevance, completeness, hallucination risk, and overall quality.
- Sends the report back for improvement when necessary.
- Approves the report when it meets the required quality criteria.

### 5. Report Export
- Produces the final verified research report.
- Supports TXT, PDF, and JSON export formats.

---

## 🧠 Three-Tier Memory Architecture

The system uses three memory mechanisms to improve context retention and retrieval efficiency.

| Memory Layer | Technology | Purpose |
|---|---|---|
| Short-Term Memory | Redis | Stores temporary conversation context and current research state. |
| Long-Term Memory | PostgreSQL + pgvector | Stores persistent research information and enables semantic retrieval. |
| Semantic Cache | Semantic Caching | Reuses responses for semantically similar queries to reduce redundant LLM requests. |

---

## 🔀 LLM Gateway & Reliability

**TensorZero** acts as the centralized LLM gateway.

- Routes requests to GPT-4o and Groq.
- Supports fallback mechanisms when the primary model fails.
- Implements retry mechanisms for failed requests.
- Centralizes model interactions across research agents.

---

## 🔐 AI Security & Red-Team Testing

The system integrates **AWS Bedrock Guardrails** and an AI red-team dashboard to improve the security of LLM interactions.

Security testing includes:

| Attack Scenario | Description |
|---|---|
| Jailbreak | Attempts to bypass model safety restrictions. |
| XPIA | Tests cross-prompt injection attack scenarios. |
| Crescendo | Tests multi-turn attempts to gradually bypass safety controls. |
| Skeleton Key | Tests attempts to override model safety instructions. |

---

## 📊 AI Evaluation & Monitoring

Uses **LLM-as-a-Judge** to assess generated research reports.

Evaluation dimensions:

- **Relevance:** How closely the report addresses the research query.
- **Completeness:** Whether important information is covered.
- **Hallucination Risk:** Whether the report contains unsupported or potentially fabricated claims.
- **Overall Quality:** The readability, structure, and usefulness of the report.

**LangSmith** is used to track and monitor agent execution and evaluation results.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Agent Orchestration | LangGraph |
| LLM Gateway | TensorZero |
| LLM Providers | OpenAI GPT-4o, Groq |
| Short-Term Memory | Redis |
| Long-Term Memory | PostgreSQL, pgvector |
| Semantic Retrieval | Vector Search, Semantic Caching |
| AI Security | AWS Bedrock Guardrails |
| Red-Team Testing | AI Red-Team Dashboard |
| Evaluation & Monitoring | LangSmith, LLM-as-a-Judge |
| Report Generation | TXT, PDF, JSON |

---

## 🎯 Project Outcomes

- Automated the research process using a four-agent architecture.
- Introduced critic-based report verification to improve output quality.
- Implemented multi-model fallback and retry mechanisms for improved request reliability.
- Built a three-tier memory architecture for context retention and efficient retrieval.
- Integrated AI security testing and guardrails to address prompt injection and jailbreak risks.
- Enabled structured research report generation and export.

---

## 🔮 Future Enhancements

- Add citation verification and source credibility scoring.
- Introduce human-in-the-loop approval for critical research reports.
- Implement parallel agent execution to reduce research time.
- Add advanced research planning and dynamic agent selection.
- Deploy the system using containerization and cloud infrastructure.

---

## 👩‍💻 Author

**Harini**

B.Tech – Computer Science and Engineering (AI & ML)

GitHub: [Harinii665](https://github.com/Harinii665)
