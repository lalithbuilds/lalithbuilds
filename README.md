# Lalith Alpuri · @lalithbuilds

[![LinkedIn: Lalith Alpuri](https://img.shields.io/badge/LinkedIn-Lalith%20Alpuri-0A66C2.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lalith-alpuri/)
[![GitHub: @lalithbuilds](https://img.shields.io/badge/GitHub-lalithbuilds-181717.svg?logo=github&logoColor=white)](https://github.com/lalithbuilds)
[![EpisodAI on PyPI](https://img.shields.io/pypi/v/episodai?label=EpisodAI%20on%20PyPI&color=3775A9&logo=pypi&logoColor=white)](https://pypi.org/project/episodai/)
[![Episoda Core MCP on PyPI](https://img.shields.io/pypi/v/episoda-core-mcp?label=Episoda%20Core%20MCP%20on%20PyPI&color=3775A9&logo=pypi&logoColor=white)](https://pypi.org/project/episoda-core-mcp/)
[![ALPURIS OS on PyPI](https://img.shields.io/pypi/v/alpuris-os?label=ALPURIS%20OS%20on%20PyPI&color=3775A9&logo=pypi&logoColor=white)](https://pypi.org/project/alpuris-os/)
[![ALPURIS OS: 46 Passed](https://img.shields.io/badge/ALPURIS%20OS-46%20Passed-brightgreen.svg)](https://github.com/lalithbuilds/alpuris-os)
[![EpisodAI: 73 Passed](https://img.shields.io/badge/EpisodAI-73%20Passed-brightgreen.svg)](https://github.com/lalithbuilds/episodai)
[![Episoda Core MCP: 48 Passed](https://img.shields.io/badge/Episoda%20Core%20MCP-48%20Passed-brightgreen.svg)](https://github.com/lalithbuilds/episoda-core-mcp)
[![EpisodAI: listed on TensorBlock](https://img.shields.io/badge/TensorBlock-EpisodAI%20listed-6C47FF.svg)](https://tensorblock.co/mcp/servers/github-lalithbuilds-episoda-alpha-mcp-f0c9d880)
[![EpisodAI: listed on Glama](https://img.shields.io/badge/Glama-EpisodAI%20listed-0EA5A5.svg)](https://glama.ai/mcp/servers/lalithbuilds/episodai)

**Lalith Alpuri (also written Alpuri Lalith) · Bengaluru · Nashik · Kanpur, India · AI Systems Engineer · Open-Source Developer · @lalithbuilds**

Creator of [ALPURIS OS](https://github.com/lalithbuilds/alpuris-os), [EpisodAI](https://github.com/lalithbuilds/episodai), [Episoda Core MCP](https://github.com/lalithbuilds/episoda-core-mcp), and [VANTA Pictures](https://lalithbuilds.github.io/vanta-pictures/). Building autonomous multi-agent runtimes and local memory tools for AI developers.

**Name and identity:** Lalith Alpuri is also written **Alpuri Lalith** in family-name-first order. The names refer to the same person. I publish these projects as **@lalithbuilds**. See the [canonical profile](https://lalithbuilds.github.io/about.html) for a concise bio and links to the public source repositories.

[Canonical profile](https://lalithbuilds.github.io/about.html) · [Project home](https://lalithbuilds.github.io/) · [LinkedIn](https://www.linkedin.com/in/lalith-alpuri/) · [X · @LalithAlpuri](https://x.com/LalithAlpuri) · [GitHub Repositories](https://github.com/lalithbuilds?tab=repositories) · [Email](mailto:lalithalpuri.work@gmail.com)

---

## What I build

I build local-first AI systems that developers can inspect and run themselves. ALPURIS OS is the multi-agent simulation. EpisodAI and Episoda Core MCP are two different approaches to persistent agent memory through the Model Context Protocol: one focuses on richer retrieval and workflows, the other on a small Python and SQLite setup.

The [project home](https://lalithbuilds.github.io/) and the repositories above are the authoritative references for this work. [VANTA Pictures](https://lalithbuilds.github.io/vanta-pictures/) is the independent film-studio site on the creative side of the same work.

---

## Flagship Projects

### 🌐 [ALPURIS OS](https://github.com/lalithbuilds/alpuris-os) — Living Agent Metropolis Engine

ALPURIS OS is a local-first simulation and operating layer for living autonomous agent metropolises. It combines 100 AI citizens, dual-speed PIANO-style cognition, persistent world memory, real-time city systems, a streaming newsroom, command APIs, and an interactive 3D WebGL voxel city.

- **Production baseline:** 46/46 tests passing.
- **Runtime focus:** Python backend, Three.js/WebGL frontend, server-sent events, gzip state snapshots, local workspace APIs, and Docker packaging.
- **Recent hardening:** repo-relative runtime paths, portable production tests, and a security policy for safe deployment boundaries.

### 🧠 [EpisodAI](https://github.com/lalithbuilds/episodai) — Sovereign Cognitive Memory Engine for AI Agents

EpisodAI is the high-performance memory layer in the ecosystem: a local MCP server for long-term agent memory, hybrid retrieval, SQLite WAL persistence, Obsidian-style knowledge workflows, and hardware-aware acceleration paths.

- **Production baseline:** 73/73 tests passing.
- **Runtime focus:** Python package, MCP tooling, HTTP bridge, vector and graph memory, benchmark scripts, multilingual docs, and security/contribution policies.
- **Recent hardening:** HTTP gateway concurrency improved for bursty multi-agent requests, with CI wording cleaned up to avoid stale test-count claims.

### 🧩 [Episoda Core MCP](https://github.com/lalithbuilds/episoda-core-mcp) — Zero-Dependency Local Memory Server

Episoda Core MCP is the lightweight memory foundation: a pure Python, SQLite-backed MCP server for fast local recall without external services, cloud APIs, Docker, or embedding infrastructure.

- **Production baseline:** 48/48 tests passing.
- **Runtime focus:** standard-library Python, SQLite FTS5, local memory CLI, MCP server entrypoints, and simple offline deployment.
- **Best fit:** agents that need reliable local memory with minimal setup and low operational risk.

---

## Ecosystem Map

| Layer | Repository | Role |
| :--- | :--- | :--- |
| Multi-agent world | [ALPURIS OS](https://github.com/lalithbuilds/alpuris-os) | Living city simulation, autonomous citizens, visual runtime, command APIs |
| Advanced memory | [EpisodAI](https://github.com/lalithbuilds/episodai) | High-performance cognitive memory, hybrid retrieval, MCP server, benchmarks |
| Minimal memory | [Episoda Core MCP](https://github.com/lalithbuilds/episoda-core-mcp) | Zero-dependency SQLite memory for local coding agents |
| Film & narrative | [VANTA Pictures](https://github.com/lalithbuilds/vanta-pictures) | Independent film-studio site, live at [/vanta-pictures](https://lalithbuilds.github.io/vanta-pictures/) |
| MCP research | [awesome-mcp-servers](https://github.com/lalithbuilds?tab=repositories&q=awesome-mcp) | Curated MCP ecosystem references and forks |

---

## Engineering Principles

- **Local-first sovereignty:** prefer local storage, local inference, and inspectable runtime state before cloud dependencies.
- **Memory as infrastructure:** treat agent memory as a durable substrate with clear retrieval, decay, and audit behavior.
- **Production claims need verification:** back public claims with tests, benchmarks, CI, security notes, or explicit limitations.
- **Agent systems need guardrails:** expose powerful tools through scoped APIs, documented boundaries, and recoverable workflows.
- **Fast iteration, clean evidence:** ship improvements with passing tests and repository state that matches GitHub.

---

## Current Verification Snapshot

| Repository | Current baseline |
| :--- | :--- |
| [ALPURIS OS](https://github.com/lalithbuilds/alpuris-os) | 46 tests passing |
| [EpisodAI](https://github.com/lalithbuilds/episodai) | 73/73 tests passing |
| [Episoda Core MCP](https://github.com/lalithbuilds/episoda-core-mcp) | 48 tests passing |

---

## Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lalithbuilds/lalithbuilds/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/lalithbuilds/lalithbuilds/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub Contribution Snake" src="https://raw.githubusercontent.com/lalithbuilds/lalithbuilds/output/github-contribution-grid-snake.svg" width="100%" />
  </picture>
</p>
