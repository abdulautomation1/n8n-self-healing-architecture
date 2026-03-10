# n8n Self-Healing Circuit Breaker

## Overview
In distributed systems, transient failures (like API rate limits or temporary downtime) can crash entire automation pipelines. This project is a modular **Circuit Breaker** sub-workflow designed to be called by any parent workflow upon error.

## ⚙️ Technical Logic
- **Recursive Recovery:** Instead of failing immediately, the workflow tracks retry attempts via a local state.
- **Exponential Backoff:** Implements a delay formula of `Math.pow(2, retry_count) * 60` to reduce load on external APIs during recovery.
- **Graceful Escalation:** After 3 unsuccessful attempts, the 'circuit' breaks, notifying the engineering team via Slack and terminating the process to prevent infinite loops.



## 🛠️ Configuration
1. **Import:** Download the `circuit-breaker.json` and import it into n8n.
2. **Integration:** Set your main workflow's 'Error Workflow' setting to point to this sub-workflow.
3. **Environment:** Ensure your Slack credentials are configured for the alert node.
