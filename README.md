# agentwall
AgentWall — AI Agent Governance Platform for UK regulated industries. Built solo. 2026.
# AgentWall

> **AI Agent Governance Platform — Built for UK regulated industries**

AgentWall is the security layer between autonomous AI agents and enterprise infrastructure. It intercepts every agent action, blocks attacks, and generates UK regulatory compliance trails — designed specifically for fintechs, healthcare, and law firms across the United Kingdom.

---

## The Problem

Companies are deploying Autonomous AI Agents that independently read emails, query databases, transfer funds, and communicate with other agents. These agents face new attack vectors that existing security tools weren't built for:

- **Goal Hijacking** — agent's objective manipulated mid-task
- **Memory Poisoning** — malicious instructions hidden in vector memory
- **MCP Injection** — attacks through the tool-calling protocol
- **Lethal Trifecta** — agents with three dangerous permissions become catastrophic
- **Cascading Multi-Agent Failure** — one compromised agent infects an entire pipeline

Existing tools (Palo Alto, Cloudflare, Microsoft Defender) were built for chatbot-era threats. None natively govern autonomous agents.

---

## The Solution — Five Security Layers

1. **MCP Guardrail Gateway** — Intercepts every agent-to-tool API call before execution
2. **Memory Poisoning Scanner** — Audits vector memory databases continuously
3. **Guardian Agent System** — Specialised security LLMs monitor worker agents in real-time
4. **Lethal Trifecta Controller** — Blocks any agent holding three catastrophic permissions
5. **Multi-Agent Zero Trust Firewall** — Inspects every inter-agent message

Plus a UK Compliance Engine for UK GDPR, FCA Consumer Duty, NHS Information Governance, and EU AI Act.

---

## Tech Stack

- **Backend:** Python 3.12, FastAPI
- **Database:** PostgreSQL, Redis, Qdrant (vector)
- **Frontend:** React, TypeScript, Tailwind CSS
- **Infrastructure:** AWS London (eu-west-2), Docker
- **LLM:** OpenAI, Anthropic Claude

---

## Status

🚧 **Active development — Solo build by Zain Sheikh**

This repository is currently private during initial development.

---

## Founder

**Zain Sheikh** — Cybersecurity student at UA92 Manchester. Previously built and deployed CyberRisk AI. Building AgentWall toward UK Innovator Founder Visa application in 2027.

---

## License

Proprietary — All rights reserved · 2026
