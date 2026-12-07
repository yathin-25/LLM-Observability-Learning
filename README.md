<img width="1915" height="822" alt="langfuse_trace" src="https://github.com/user-attachments/assets/b3c2f2a0-a2c3-4f4f-9388-1e2c2d8a0738" />
# LLM Observability Learning

## Overview
This repository contains hands-on implementations and experiments focused on LLM Observability, tracing, monitoring, and evaluation.

The objective is to understand how Generative AI applications can be monitored, traced, and evaluated for reliability and performance.

## 1. Langfuse – Trace Creation and Shipping

**Objective:** Implement basic LLM tracing using Langfuse Python SDK.

**Implementation:**
- Configured Langfuse credentials.
- Created a parent trace named `Customer-Query-Processing`.
- Implemented nested observations.
- Captured input and output.
- Created an Information Retrieval span.
- Created a Response Generation observation.
- Shipped the trace to the Langfuse dashboard.

**Trace Structure:**

```text
Customer-Query-Processing
│
├── Information-Retrieval
│
└── Response-Generation
```

**Tools & Technologies:**
- Python
- Google Colab
- Langfuse
- Langfuse Python SDK

## 2. Key Concepts

| Concept | Description |
|---|---|
| Trace | Records the complete execution of a request through an application. |
| Span | Represents an individual operation or step within a trace. |
| Generation | Represents an LLM invocation, including its input and output. |

## 3. Implementation Evidence

See the `Langfuse` folder for the implementation notebook and screenshots.

## 4. Future Implementations

- MLflow – Experiment Tracking
- OpenTelemetry – Distributed Tracing
- GenAI Evaluation – Quality and Reliability Metrics

## Learning Objective

To gain practical knowledge of monitoring, debugging, evaluating, and improving the reliability of Generative AI applications.
