# LALITH ALPURI
**AI Infrastructure Engineer · MCP Servers · Local Agent Memory**
Nashik, Maharashtra, India | lalithalpuri.work@gmail.com | +91 63038 38238 | github.com/lalithbuilds | linkedin.com/in/lalith-alpuri

## Profile
AI infrastructure engineer building local-first systems for coding agents and decision support: MCP memory servers, multi-agent simulation, local LLM serving and fine-tuning, and simulation-based marketing/product decisions. Public work: EpisodAI, Episoda Core MCP, ALPURIS OS, membench-mcp, Sentinel/UWOF local AI lab. Currently AI/marketing systems work at Superhouse Group Education Foundation (Rojus Solutions Private Limited), Kanpur.

## AI Infrastructure — Levels 1–5 (what I have touched/applied)
- **L1 Tokens, weights, latency, throughput, context window:** token/context budgeting in agent prompts and memory injection; MLX LoRA weight fine-tuning; local model tiers trading latency vs throughput; membench latency measurement; EpisodAI/Episoda built around context-window limits.
- **L2 Batching, KV cache, quantization, TTFT, inter-token latency:** batching in ALPURIS agent ticks and LoRA/QLoRA fine-tuning (Ray 3.8 / Saluki 27B); KV/prompt caching; 16→8/4/2-bit quantization trade-offs; TTFT/ITL-driven tier routing.
- **L3 Continuous batching, prefill vs decode, prefix caching, paged attention, tensor parallelism:** prefill/decode separation in scout-vs-deep lab design; prefix caching; memory-as-paging design in EpisodAI (decay, supersession); model split across local machines over localhost.
- **L4 Speculative decoding, disaggregated serving, KV-aware routing, expert parallelism/MoE, goodput:** draft-and-verify agent pattern (mini-agents draft, main model verifies); tier routing; MoE models run locally; goodput as pipeline metric.
- **L5 Agent memory architecture, temporal supersession, benchmark-the-benchmark, simulation decisions, local-first sovereignty, multi-agent orchestration:** cognitive decay + knowledge graph memory; supersession 0.04→1.00 published honestly; membench-mcp black-box harness; ALPURIS 500-agent + Monte Carlo (billions of iterations) decision simulation; zero-telemetry offline MCP, token-auth terminal MCP over Tailscale; Ray/Sentinel orchestration.
- *Not claimed: foundation-model training from scratch, CUDA kernels, datacenter-scale distributed training.*

## Technical Strengths
- **AI systems:** MCP servers, AI agents, multi-agent orchestration, local LLM workflows, RAG, hybrid retrieval, knowledge graphs, context engineering, prompt/KV caching, quantization, LoRA/QLoRA
- **Languages:** Python, Java, JavaScript/ES6+, SQL, Bash, R
- **Backend:** Spring Boot, JPA/Hibernate, REST APIs, Node.js, SQLite/FTS5, MySQL, MongoDB
- **Frontend:** React, Next.js, HTML, CSS, WebGL
- **Delivery:** Docker, Kubernetes, Git/GitHub, GitHub Actions, Postman, Selenium, HLD/LLD, DSA
- **Local AI:** MLX, Ollama, OpenInterpreter, LoRA fine-tuning, Apple Silicon model tiers

## Professional Experience
**Superhouse Group Education Foundation (Rojus Solutions Private Limited), Kanpur — AI & Education Marketing Systems | 2026–Present**
- Frame-by-frame audit of Drive video libraries matched to scripts; simulation-verdict workflow (500-agent + Monte Carlo) deciding Reel/Shorts concepts from existing footage; edited publish-ready Shorts/Reels; Instagram competitor research across Kanpur/Bareilly branches.

**Ataraxia Pharma Pvt. Ltd. — Applied AI, Simulation & Analytics | 2026**
- AI-assisted research and scenario analysis for wellness product planning; 1,000,000-row Monte Carlo simulation in SQLite (pricing, commissions, landed cost, margin); ranked 1,000-scenario export + HTML explorer; predictive analysis of CAC/ROAS/conversion/unit economics; competitor and scientific-evidence audits.

## Projects
**membench-mcp — Creator/maintainer (flagship):** open, reproducible benchmark + junk audit for MCP memory servers (v0.3.1, PyPI, MIT, zero dependencies/telemetry). One declarative JSON per server, zero adapters; six suites measuring recall, pollution resistance, temporal freshness/supersession, injection resistance and latency as black boxes over stdio. Live CI-verified leaderboard (lalithbuilds.github.io/membench-mcp), ships a grep/JSONL floor baseline, first-party disclosure for EpisodAI/Episoda entries. Caught EpisodAI supersede accuracy 0.04 → fixed to 1.00.
**EpisodAI — Creator/maintainer, 2025–Present:** local MCP memory engine, SQLite WAL, vector+trigram hybrid retrieval, knowledge graph, cognitive decay, temporal supersession, Obsidian ingestion. PyPI + MCP Registry + Glama.
**Episoda Core MCP — Creator/maintainer:** zero-dependency Python/SQLite FTS5-BM25 offline memory server. PyPI + MCP Registry.
**ALPURIS OS — Creator/maintainer:** local multi-agent city simulation, autonomous citizens, economy/governance, 3D WebGL voxel city, Docker. PyPI.
**Sentinel / Ray / UWOF local AI lab:** MLX/Ollama model tiers, web scout, LoRA fine-tuning, quantization and caching experiments, token-auth terminal MCP over Tailscale.

## Full-Stack Engineering
Independent Full-Stack Developer, 2025–2026: React + Spring Boot, SOLID, SQL/Hibernate schemas, REST with global exception handling, Postman validation, manual QA + Selenium.

## Education & Certification
- Java Full Stack Development Certification — KodNest, Bengaluru
- B.Com in Computer Application — Rayalaseema University
- Oracle Fusion AI Agent Studio Certified Foundations Associate (1Z0-1145-1), Oct 2026
- Oracle Cloud Infrastructure Certified Foundations Associate (1Z0-1085-26), Oct 2026–2028
- Claude Academy: AI Fluency for Builders; Building with the Claude API, Oct 2026

## Links
GitHub: https://github.com/lalithbuilds · https://lalithbuilds.github.io/ · LinkedIn: https://www.linkedin.com/in/lalith-alpuri/
