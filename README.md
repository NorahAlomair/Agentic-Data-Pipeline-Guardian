# Agentic Data Pipeline Guardian

**An AI-assisted, multi-agent data pipeline for automated data quality assessment, controlled data repair, independent validation, and security monitoring.**

---

## 1. Project Overview

Agentic Data Pipeline Guardian is an AI-assisted data pipeline designed to detect data quality issues, identify schema inconsistencies, plan controlled repairs, and independently validate the results.

The project uses five specialized agents coordinated through LangGraph to manage the data processing workflow.

**Main capabilities:**

- Schema and data quality validation.
- Prompt injection pattern detection.
- LLM-assisted repair risk assessment using Groq.
- Controlled data repair using authorized operations.
- Independent post-repair validation.
- Conditional routing and retry handling.
- Centralized logging and Streamlit dashboard.

## 2. Problem Definition

Data pipelines can encounter missing columns, incorrect data types, duplicate records, invalid values, unexpected anomalies, and suspicious inputs.

These issues can affect data reliability and require manual investigation.

A multi-agent approach is suitable because each agent handles a specific responsibility, allowing the system to separate detection, planning, execution, and validation.

**Target users:**

- Data Engineers.
- Data Analysts.
- Data Quality Engineers.
- Data Operations teams.

## 3. Agent Architecture

The system consists of five specialized agents.

### 3.1 Schema Watcher Agent

**File:** `agents/schema_watcher.py`

- Compares incoming data with the reference schema.
- Detects missing and unexpected columns.
- Identifies data type mismatches.
- Generates a schema validation report.

### 3.2 Data Quality & Security Agent

**File:** `agents/quality_security.py`

- Detects missing values and duplicates.
- Identifies invalid numeric values.
- Checks configured data anomalies.
- Detects suspicious prompt injection patterns.

This agent uses deterministic, rule-based checks and does not directly repair the dataset.

### 3.3 Repair Planner Agent

**File:** `agents/repair_planner.py`

- Analyzes schema and quality findings.
- Determines whether repair is appropriate.
- Creates an authorized repair plan.
- Handles validation findings and retry decisions.
- Uses Groq for optional LLM-assisted risk assessment.

The LLM receives sanitized metadata rather than raw CSV cell values. Its response is validated before being used.

The LLM does not authorize or execute repairs independently. Its assessment is skipped when prompt injection findings are detected.

**Supported operations:**

- `rename_column`
- `convert_to_numeric`

### 3.4 Repair Executor Agent

**File:** `agents/repair_executor.py`

- Validates the repair plan and authorized operations.
- Enforces operation allowlists.
- Executes supported repair operations.
- Checks numeric conversion results.
- Saves repaired data to a separate output file.

**Possible outcomes:** `SUCCESS`, `BLOCKED`, `FAILED`.

### 3.5 Independent Validator Agent

**File:** `agents/independent_validator.py`

- Checks the repaired schema and data types.
- Verifies row count and data integrity.
- Detects newly introduced missing or duplicate values.
- Checks repair authorization.
- Determines whether the result should be approved, retried, or rejected.

**Possible outcomes:** `APPROVE`, `RETRY`, `REJECT`.

The workflow supports a maximum of three repair attempts.

### Architecture Diagram

The following diagram illustrates the multi-agent architecture and workflow orchestration of the Agentic Data Pipeline Guardian.

![Agentic Data Pipeline Guardian Workflow](flowchart.jpeg)

## 4. Workflow and Orchestration

**File:** `workflow/graph.py`

LangGraph coordinates the agents through a state-based workflow.

The main stages are:

1. Schema Check.
2. Quality Check.
3. Repair Planning.
4. Repair Execution.
5. Independent Validation.
6. Retry Handling.
7. Pipeline Approval or Human Review.

### Workflow Decisions

| Condition | Action |
| --------------------------------- | -------------------------- |
| Repair is required and authorized | Execute repair |
| No repair is needed | Proceed to validation |
| Repair succeeds | Run independent validation |
| Repair fails or is blocked | Human Review |
| Validation approves | Approve pipeline |
| Validation requests retry | Retry if attempts remain |
| Validation rejects | Human Review |
| Maximum attempts reached | Stop automatic retries |

### Reasoning Pattern: Plan-and-Execute

The project follows the Plan-and-Execute pattern:

- **Plan:** Analyze findings and prepare permitted repair actions.
- **Execute:** Apply the authorized repair operations.
- **Validate:** Independently check the repaired dataset.
- **Retry or Review:** Retry when appropriate or route unresolved issues for review.

## 5. Tool Integration and AI Capabilities

| Tool | Purpose |
| ---------------------- | -------------------------------------------- |
| Groq API | Optional LLM-assisted repair risk assessment |
| Open-Meteo Archive API | Historical weather data collection |
| Pandas | Data loading, processing, and validation |
| LangGraph | Multi-agent orchestration |
| Streamlit | Interactive dashboard |
| Python File Handling | CSV reading and writing |

The Open-Meteo API is used to collect historical weather data into a reference CSV file. It is not called live during every pipeline execution.

The LLM provides advisory assessments, while deterministic rules and operation allowlists control data modifications.

## 6. Security and Guardrails

The project implements several security mechanisms:

1. **Prompt Injection Detection:** Detects configured suspicious instruction patterns in input data.
2. **Input Validation:** Checks datasets, schemas, file paths, and repair plans.
3. **Operation Allowlists:** Restricts repairs to explicitly supported operations.
4. **Authorization Checks:** The executor verifies that proposed operations are authorized.
5. **Sanitized LLM Context:** Sends metadata instead of raw CSV cell values.
6. **Separate Output Files:** Preserves the original dataset during repair.
7. **Human Review Routing:** Routes unresolved or risky cases for review.

**Security limitations:** Prompt injection detection currently uses rule-based pattern matching. Human Review is a workflow routing and reporting stage, not an interactive approval interface.

## 7. Monitoring and Logging

**File:** `monitoring/logger.py`

The centralized logging system records:

- Agent execution events.
- Repair planning decisions.
- LLM usage information when available.
- Repair execution outcomes.
- Validation results.
- Errors and warnings.
- Final pipeline status and execution duration.

The Streamlit dashboard includes a Security & Logs page for inspecting execution information.

## 8. Streamlit Dashboard

**File:** `app.py`

The application provides six main pages:

| Page | Purpose |
| ---------------- | ------------------------------------ |
| Command Center | Pipeline overview and status |
| Run Pipeline | Execute the workflow |
| Agent Network | View agent architecture |
| Data Inspection | Inspect datasets and findings |
| Repair & Validation | Review repair and validation results |
| Security & Logs | Inspect security findings and logs |

### Example Scenarios

**Renamed Column**

The system detects a renamed column, prepares an authorized rename operation, executes the repair, and independently validates the result.

**Final result:** `APPROVE`

**Missing Column**

The system detects a missing source column that cannot be safely reconstructed and routes the case for human review without executing a repair.

**Final result:** `HUMAN_REVIEW_REQUIRED`

## 9. Dataset and Test Cases

The project uses historical weather data for Riyadh, Saudi Arabia, collected from the Open-Meteo Archive API.

**Dataset period:** January 1, 2025 – December 31, 2025.

**Variables:**

- `date`
- `temperature_2m_max`
- `temperature_2m_min`
- `precipitation_sum`
- `wind_speed_10m_max`

### Data Collection Files

- `data_collection/fetch_weather.py`
- `data_collection/create_normal.py`
- `data_collection/create_test_cases.py`

The project includes datasets for normal and abnormal scenarios, including renamed columns, missing columns, incorrect data types, null values, anomalies, and suspicious inputs.

## 10. Testing and Validation

The project includes automated tests covering normal behavior, invalid inputs, failure handling, retry workflow, and security guardrails.

### Running Automated Tests

```bash
python -m pytest -v
```

### Latest Test Results

```text
18 passed in 2.33s
```

*Latest recorded local test run: December 30, 2026.*

### Test Coverage

| Test File | Coverage |
| ------------------------------ | --------------------------------------------- |
| `test_failure_handling.py` | File read failure handling |
| `test_monitoring.py` | Logging functionality |
| `test_project_requirements.py` | Project requirements and validation scenarios |
| `test_retry_workflow.py` | Retry routing and attempt limits |
| `test_security_guardrails.py` | Security and unauthorized operation blocking |

Additional scenarios include prompt injection detection, Groq failure handling, missing columns, renamed columns, and repair validation.

### Compilation Check

```bash
python -m compileall agents workflow
```

## 11. Project Structure

```text
Agentic-Data-Pipeline-Guardian/
│
├── agents/
│   ├── schema_watcher.py
│   ├── quality_security.py
│   ├── repair_planner.py
│   ├── repair_executor.py
│   └── independent_validator.py
│
├── data/
│   ├── processed/
│   ├── reference/
│   └── test_cases/
│
├── data_collection/
│   ├── fetch_weather.py
│   ├── create_normal.py
│   └── create_test_cases.py
│
├── monitoring/
│   └── logger.py
│
├── tests/
│   ├── test_failure_handling.py
│   ├── test_monitoring.py
│   ├── test_project_requirements.py
│   ├── test_retry_workflow.py
│   └── test_security_guardrails.py
│
├── workflow/
│   └── graph.py
│
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## 12. Technologies and AI Tools

| Category | Technologies |
| ------------------------- | -------------------- |
| Programming Language | Python 3.12 |
| Data Processing | Pandas |
| Orchestration | LangGraph |
| LLM Integration | Groq, LangChain Groq |
| User Interface | Streamlit |
| API Integration | Requests, Open-Meteo |
| Environment Configuration | Python Dotenv |
| Testing | Pytest |
| Logging | Python Logging |

## 13. Installation and Setup

### Prerequisites

- Python 3.12.
- pip.
- Git.
- Groq API key (optional).

### 1. Download the Project

Download `Agentic-Data-Pipeline-Guardian-FINAL.zip` from this repository and extract it.

Open the extracted project folder in VS Code or a terminal.

### 2. Create and Activate a Virtual Environment

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file using `.env.example`:

```ini
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=openai/gpt-oss-120b
```

The Groq integration is optional. Without an API key, deterministic planning can continue.



## 14. How to Run the Project

Start the Streamlit application:

```bash
streamlit run app.py
```

Then:

1. Open the Run Pipeline page.
2. Upload a CSV file or select a test case.
3. Execute the pipeline.
4. Review the agent findings and repair plan.
5. Inspect the validation result.
6. Check security findings and logs if needed.

## 15. Future Improvements

Potential future enhancements include:

- Interactive Human Approval interface.
- Role-Based Access Control (RBAC).
- Additional repair operations.
- Improved anomaly detection.
- More comprehensive prompt injection detection.
- Persistent workflow state and execution history.
- Additional data sources and database integrations.
- Expanded end-to-end testing and monitoring.

---

## Author

**Noura Alomair**

Data Science Graduate | Interested in Data Engineering, Data Analysis, and AI-powered Data Systems.

## Project Context

This project was developed as part of the **Advanced Agentic AI Systems Engineering** training program at the **Saudi Data & AI Authority (SDAIA)**.
https://forms.gle/nFPQGzTKGggWGWPx6
