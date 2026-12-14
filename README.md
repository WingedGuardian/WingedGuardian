<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1f3b57,100:3fb6a8&height=200&section=header&text=Jay&fontSize=56&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Autonomous%20AI%20systems%20that%20remember,%20learn,%20and%20earn%20autonomy&descAlignY=58&descSize=17" alt="Jay: autonomous AI systems that remember, learn, and earn autonomy" />

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=20&duration=3500&pause=900&color=3FB6A8&center=true&vCenter=true&width=760&lines=Cognitive+architecture+for+personal+AGI;Self-running+%C2%B7+self-healing+%C2%B7+self-building;AI+security+%26+governance" alt="Cognitive architecture for personal AGI. Self-running, self-healing, self-building. AI security and governance." />

</div>

I design and build autonomous AI systems: systems that keep their memory, think between conversations, repair themselves when they break, and earn the right to act on their own through a track record. My focus is harness engineering: the memory, tools, gates and feedback loops around the model that turn it into a system you can trust to run on its own.

## Genesis: personal AGI you can clone and run

**[GENesis-AGI](https://github.com/WingedGuardian/GENesis-AGI)** is my open-source cognitive architecture for a persistent personal agent. I designed and built it as a solo engineer, across infrastructure, cognition and integrations, and it runs in production every day. It uses Claude Code as its reasoning engine. Genesis is the part Claude Code was missing: the part that remembers, reflects, learns and decides.

**450K+ lines of Python** · **960K+ lines of tests** · **64 packages** · **150+ MCP tools** · **30+ model endpoints across 14 providers**

**It runs itself.** A five-minute awareness loop reads 20+ signals at zero LLM cost. Reflection runs at four depths, from micro to strategic. Two ego loops, one acting as CEO and one as COO, assess the situation, set focus and propose work on their own cadence. Background sessions research, audit and monitor while nobody is talking to it.

**It builds itself.** Much of Genesis is built by Genesis, through its own software factory. Work moves through a set pipeline:
- An approved spec, then a build session in an isolated git worktree.
- Hidden holdout scenarios the builder never sees.
- A review gate run by a different model, with a risk-classed finding budget.
- A merge gate that reads every reviewer, then a locked deploy path.
- After every merge, an obligation to prove the change works in the running system.

Session charters and ledgers survive context compaction, and a sweep across every branch, PR and worktree finds work that was dropped.

**It heals itself.** Two independent watchdogs check on each other in a closed loop: Guardian on the host VM, and Sentinel inside the container with its own state machine and tiered escalation. Neither is a single point of failure. A resilience layer tracks six failure axes (cloud, memory, embeddings, Claude Code, disk, network) with graceful degradation on each. LLM routing covers 60+ call sites with per-provider circuit breakers and failover chains. Encrypted backups run every six hours, and a restore takes minutes.

**It remembers and learns.** Memory has four layers over three stores (SQLite FTS5, Qdrant vectors, a FalkorDB graph), fused at recall time and injected into every prompt. Closed-loop learning classifies outcomes and turns approaches that keep working into stored procedures, with confidence that follows later results.

**It earns its autonomy.** Thinking is free; acting on the world is earned. Trust is granted per action category through demonstrated competence, drops on a confirmed failure, and comes back only through performance. A Claude Code session it launches on its own needs approval first, outbound email passes a per-category gate at the moment of send, and nothing involving money ever runs on its own.

Most of my other repos are components that fed into Genesis or spun out of it.

## Other work

| Area | Projects |
|---|---|
| **Agentic AI components** | [genesis-memory](https://github.com/WingedGuardian/genesis-memory) · [genesis-router](https://github.com/WingedGuardian/genesis-router) · [genesis-task-executor](https://github.com/WingedGuardian/genesis-task-executor) · [GENesis-Voice](https://github.com/WingedGuardian/GENesis-Voice) · [agent-tools](https://github.com/WingedGuardian/agent-tools) |
| **AI security & governance** | [ai-governance-assessments](https://github.com/WingedGuardian/ai-governance-assessments) (NIST AI RMF, ISO 42001, EU AI Act) · [cloudpipe](https://github.com/WingedGuardian/cloudpipe) (IAM blast-radius analysis on Terraform PRs) |
| **Cloud & applied AI** | [cloudsleuth](https://github.com/WingedGuardian/cloudsleuth) · [servertask](https://github.com/WingedGuardian/servertask) · [market-intelligence-engine](https://github.com/WingedGuardian/market-intelligence-engine) |
| **AI tooling for game modding** | [skyrim-ai-assistant-toolkit](https://github.com/WingedGuardian/skyrim-ai-assistant-toolkit) · [x4-ai-toolkit](https://github.com/WingedGuardian/x4-ai-toolkit) · [xeditlib](https://github.com/WingedGuardian/xeditlib) · [skyrim-souls-vr](https://github.com/WingedGuardian/skyrim-souls-vr) (C++ SKSE plugin) |

## Stack

<div align="center">

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E) ![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

**AI & agents**<br>
![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=claude&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white) ![LiteLLM](https://img.shields.io/badge/LiteLLM-0F766E?style=for-the-badge) ![OpenAI API](https://img.shields.io/badge/OpenAI%20API-412991?style=for-the-badge) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black) ![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=for-the-badge&logo=vllm&logoColor=white) ![Devin](https://img.shields.io/badge/Devin-1F2937?style=for-the-badge)

**Backend & data**<br>
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white) ![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge)

**Cloud & infrastructure**<br>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge) ![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-0DB7ED?style=for-the-badge&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

</div>

## GitHub stats

<div align="center">

<img src="./profile/stats.svg" height="170" alt="GitHub stats" />
<img src="./profile/top-langs.svg" height="170" alt="Top languages" />

<img src="https://streak-stats.demolab.com/?user=WingedGuardian&background=00000000&hide_border=true&ring=3FB6A8&fire=3FB6A8&currStreakLabel=3FB6A8&sideLabels=8B949E&dates=8B949E&currStreakNum=8B949E&sideNums=8B949E&stroke=3D444D" alt="Contribution streak" />

</div>

## Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white)](https://www.linkedin.com/in/jaywin49)

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3fb6a8,50:1f3b57,100:0d1117&height=100&section=footer" width="100%" alt="" />
