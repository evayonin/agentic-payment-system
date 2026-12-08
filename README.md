# Agentic Payment System

A Python-based multi-agent payment simulation inspired by Bit, developed as the final project of an undergraduate Artificial Intelligence course.

The project demonstrates agent orchestration, intent routing, tool selection, context management, rule-based risk assessment and business process automation.

> Educational simulation only. No real money, banking services or external payment APIs are involved.

## Key Features

- User and wallet management, balance inquiries and transaction history.
- Money transfers and payment requests, including approval and rejection.
- Multi-agent orchestration and structured information handoffs.
- Business policy validation, rule-based fraud detection and security checks.
- Confidence-based fallback for unsupported or incomplete commands.
- Short-term memory and explanations of the latest transaction.
- Structured audit logging and JSON persistence.

## System Architecture

```mermaid
flowchart TD
    U[User command] --> R[RouterAgent]
    R --> O[OrchestratorAgent / Tool Selection]
    O -->|Unknown intent or low confidence| F[FallbackAgent]
    O -->|Transfer or payment approval| V[Validation]
    V --> P[PolicyAgent]
    P --> D[FraudDetectionAgent]
    D --> S[SecurityAgent]
    S -->|Checks passed| PS[PaymentSystem]
    O -->|Other supported operations| PS
    O -->|Explanation request| E[ExplanationAgent]
    O -->|Standalone checks| C[Fraud or Security Agent]
    PS --> A[Audit Log]
    PS --> J[JSON Persistence]
    PS --> M[Short-Term Memory]
    M --> E
```

The diagram is a simplified overview. Validation failures, policy violations and high-risk decisions can stop the payment workflow before execution.

### Agent Responsibilities

| Component | Responsibility |
|---|---|
| RouterAgent | Identifies intent, extracts parameters and returns a confidence score. |
| OrchestratorAgent | Coordinates agents, selects tools and manages the execution workflow. |
| PolicyAgent | Checks business rules and transfer limits. |
| FraudDetectionAgent | Calculates a rule-based risk score and risk level. |
| SecurityAgent | Checks safeguards and basic system consistency. |
| ExplanationAgent | Uses short-term memory to explain the latest transaction. |
| FallbackAgent | Handles unknown intents and low-confidence routing decisions. |
| PaymentSystem | Manages users, wallets, transactions, payment requests and audit records. |

Agents return a shared `AgentResult` structure containing the agent name, output, confidence and optional metadata.

## Payment Workflow

1. Identify the user's intent and extract the required parameters.
2. Select the appropriate tool or invoke the fallback agent.
3. Validate the requested transfer or payment approval.
4. Check business policy constraints.
5. Calculate the transaction risk score.
6. Perform security checks.
7. Execute the transaction if all required checks pass.
8. Record the outcome and update short-term memory.

Policy violations and high-risk transactions are not executed automatically and return `PENDING_REVIEW`. This status represents a simulated review decision, not an implemented human approval queue.

## Risk Assessment

The fraud detection agent calculates a score from 0 to 100 using three factors:

| Factor | Maximum points |
|---|---:|
| Transfer amount relative to sender balance | 50 |
| Absolute transfer amount | 30 |
| Recent successful transaction frequency | 20 |

| Score | Risk level |
|---|---|
| 0–29 | LOW |
| 30–59 | MEDIUM |
| 60–100 | HIGH |

Low- and medium-risk transfers may proceed if all other checks pass. High-risk transfers are blocked from automatic execution.

Business policy checks are separate from risk scoring: the simulation limits a single transfer to 5,000 units and 80% of the sender's balance.

## Memory, Persistence and Auditability

- **Short-term memory:** maintains recent context and the latest transaction for follow-up requests.
- **Transaction history:** contains only successfully executed transfers.
- **Audit log:** records successful, failed and halted operations using a consistent schema.
- **JSON persistence:** saves and restores users, wallets, transactions, payment requests and audit records. Short-term memory is not persisted.

## Design Decisions

In accordance with the academic project requirements, the implementation is local and deterministic. Intent routing uses regular expressions, tool selection uses predefined mappings, and confidence values and risk scores are rule-based rather than model-generated.

This design demonstrates the underlying mechanisms of agent-based systems without relying on an LLM, external APIs or agent frameworks. The project separates routing, orchestration, business logic and safeguards into dedicated components.

The fallback mechanism is reserved for routing uncertainty. Business failures and suspicious transactions are handled through explicit business statuses instead.

## Technologies

- Python 3
- Jupyter Notebook
- Python standard library:
  - `dataclasses`
  - `typing`
  - `re`
  - `json`
  - `datetime`
  - `pathlib`
- No external runtime dependencies beyond the notebook environment.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/evayonin/agentic-payment-system.git
cd agentic-payment-system
```

Install Jupyter if needed:

```bash
python -m pip install notebook
jupyter notebook
```

Open `agentic_payment_system.ipynb` and run the cells in order.

The notebook includes implementation, documentation, example commands and test scenarios.

### Example Commands

```text
Create user Alice phone 0501111111 balance 2000
Check balance for Alice
Transfer 100 from Alice to Bob
Request payment 50 from Bob to Alice
Approve request 1
Reject request 1
Show transactions for Alice
Fraud check last transaction
Security review
Explain last action
```

These are independent examples of supported command syntax. Transfer and payment request examples require the corresponding users and request records to exist.

## Testing

The notebook includes ten required integration test scenarios and additional demonstrations covering:

- Fallback behavior.
- Medium-risk transactions.
- Fraud checks.
- Security reviews.
- Transaction history.
- JSON persistence.

Tests exercise the orchestrator and its interactions with agents, business state, memory and audit logging.

## Project Context

Final academic project for an Artificial Intelligence course as part of a B.Sc. in Computer Science at Ashkelon Academic College.

The project extends an earlier [Agentic AI exercise](https://github.com/evayonin/ai_project4), with a focus on payment workflows, risk assessment and business controls.
