# c25-agents

c25-agents — Enterprise Sovereign AIOS Node in Constellation-25 & FacePrintPay (Cygel Sampson White / #MrGGTP). Exposes 6 verified DB capabilities and 24 tracked modules with RPA + NLP build automation.

## 5-Stage RPA + NLP Build Flow
1. Instruction Input & Schema Boot (`./entrypoint_chain.sh`)
2. NLP Analysis & Biometric Auth (FacePrintPay)
3. Portal & Canvas Generation (`index.html`, `canvas.html`, `sponsorship.html`)
4. Build & Packaging (`Dockerfile`, `SHA256SUMS`)
5. Deployment & Total Recall (`c25-total-recall-manifest.json`)

## Verified Capabilities (`master_index.db`)
| Domain | Method | Endpoint | Source |
|---|---|---|---|
| `agent_orchestration` | `GET` | `/` | `main.py` |
| `agent_orchestration` | `POST` | `/api/v1/prompt` | `main.py` |
| `agent_orchestration` | `GET` | `/api/v1/logs` | `main.py` |
| `agent_orchestration` | `GET` | `/api/v1/agents` | `main.py` |
| `agent_orchestration` | `GET` | `/api/v1/modules` | `main.py` |
| `agent_orchestration` | `POST` | `/api/v1/execute` | `main.py` |
