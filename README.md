<img width="1915" height="822" alt="langfuse_trace" src="https://github.com/user-attachments/assets/5dc3ab18-1351-4655-869c-747ae412bb84" />
# LLM Observability Learning

## Overview

This repository contains hands-on implementations and experiments focused on LLM Observability, tracing, monitoring, and evaluation.

The objective is to understand how Generative AI applications can be monitored, traced, and evaluated to improve reliability, performance, and transparency.

---

## 1. Langfuse – Trace Creation and Shipping

**Objective:** Implement basic LLM tracing using the Langfuse Python SDK.

### Implementation

- Configured Langfuse credentials and SDK.
- Created a parent trace named `Customer-Query-Processing`.
- Implemented nested observations.
- Captured input and output.
- Created an Information Retrieval span.
- Created a Response Generation observation.
- Shipped the trace to the Langfuse dashboard.
- Verified the trace in the Langfuse dashboard.

### Trace Structure

```text
Customer-Query-Processing
│
├── Information-Retrieval
│
└── Response-Generation
```

### Key Concepts

| Concept | Description |
|---|---|
| Trace | Records the complete execution of a request through an application. |
| Span | Represents an individual operation or step within a trace. |
| Generation | Represents an LLM invocation, including its input and output. |

### Tools & Technologies

- Python
- Google Colab
- Langfuse
- Langfuse Python SDK
