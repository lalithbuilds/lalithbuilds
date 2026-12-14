# Lalith Alpuri · @lalithbuilds

[![LinkedIn: Lalith Alpuri](https://img.shields.io/badge/LinkedIn-Lalith%20Alpuri-0A66C2.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lalith-alpuri/)
[![GitHub: @lalithbuilds](https://img.shields.io/badge/GitHub-lalithbuilds-181717.svg?logo=github&logoColor=white)](https://github.com/lalithbuilds)
[![EpisodAI on PyPI](https://img.shields.io/pypi/v/episodai?label=EpisodAI%20on%20PyPI&color=3775A9&logo=pypi&logoColor=white)](https://pypi.org/project/episodai/)
[![Episoda Core MCP on PyPI](https://img.shields.io/pypi/v/episoda-core-mcp?label=Episoda%20Core%20MCP%20on%20PyPI&color=3775A9&logo=pypi&logoColor=white)](https://pypi.org/project/episoda-core-mcp/)
[![membench-mcp on PyPI](https://img.shields.io/pypi/v/membench-mcp?label=membench-mcp%20on%20PyPI&color=3775A9&logo=pypi&logoColor=white)](https://pypi.org/project/membench-mcp/)
[![ALPURIS OS on PyPI](https://img.shields.io/pypi/v/alpuris-os?label=ALPURIS%20OS%20on%20PyPI&color=3775A9&logo=pypi&logoColor=white)](https://pypi.org/project/alpuris-os/)
[![EpisodAI on MCP Registry](https://img.shields.io/badge/MCP%20Registry-EpisodAI-4C72B0.svg)](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.lalithbuilds%2Fepisodai/versions/latest)
[![EpisodAI: listed on Glama](https://img.shields.io/badge/Glama-EpisodAI%20listed-0EA5A5.svg)](https://glama.ai/mcp/servers/lalithbuilds/episodai)

**Lalith Alpuri (also written Alpuri Lalith) · Nashik, Maharashtra, India · AI Systems Engineer · Open-Source Developer · @lalithbuilds**

Creator of [ALPURIS OS](https://github.com/lalithbuilds/alpuris-os), [EpisodAI](https://github.com/lalithbuilds/episodai), [Episoda Core MCP](https://github.com/lalithbuilds/episoda-core-mcp), and [membench-mcp](https://github.com/lalithbuilds/membench-mcp). Building autonomous multi-agent runtimes and local memory tools for AI developers.

**Name and identity:** Lalith Alpuri is also written **Alpuri Lalith** in family-name-first order. The names refer to the same person. I publish these projects as **@lalithbuilds**. See the [canonical profile](https://lalithbuilds.github.io/about.html) for a concise bio and links to the public source repositories.

[Canonical profile](https://lalithbuilds.github.io/about.html) · [Project home](https://lalithbuilds.github.io/) · [LinkedIn](https://www.linkedin.com/in/lalith-alpuri/) · [X · @LalithAlpuri](https://x.com/LalithAlpuri) · [GitHub Repositories](https://github.com/lalithbuilds?tab=repositories) · [Email](mailto:lalithalpuri.work@gmail.com)

**Technical writing:** [How to read MCP memory benchmarks without overclaiming](https://lalithbuilds.github.io/blog/how-to-read-mcp-memory-benchmarks.html) · [A public self-audit of EpisodAI](https://lalithbuilds.github.io/blog/self-audit-benchmark.html)

---

## What I build

I build local-first AI systems that developers can inspect and run themselves. ALPURIS OS is the multi-agent simulation. EpisodAI and Episoda Core MCP are two different approaches to persistent agent memory through the Model Context Protocol: one focuses on richer retrieval and workflows, the other on a small Python and SQLite setup. Membench is the separate evaluation harness I use to measure recall, pollution, temporal freshness, and latency across MCP memory servers.


---

## Flagship Projects

### 🌐 [ALPURIS OS](https://github.com/lalithbuilds/alpuris-os) — Living Agent Metropolis Engine

ALPURIS OS is a local-first simulation and operating layer for living autonomous agent metropolises. It combines 100 AI citizens, dual-speed PIANO-style cognition, persistent world memory, real-time city systems, a streaming newsroom, command APIs, and an interactive 3D WebGL voxel city.

- **Verification:** Current test and release workflows are published in [GitHub Actions](https://github.com/lalithbuilds/alpuris-os/actions).
- **Runtime focus:** Python backend, Three.js/WebGL frontend, server-sent events, gzip state snapshots, local workspace APIs, and Docker packaging.
- **Recent hardening:** repo-relative runtime paths, portable production tests, and a security policy for safe deployment boundaries.

### 🧠 [EpisodAI](https://github.com/lalithbuilds/episodai) — Sovereign Cognitive Memory Engine for AI Agents

EpisodAI is the high-performance memory layer in the ecosystem: a local MCP server for long-term agent memory, hybrid retrieval, SQLite WAL persistence, Obsidian-style knowledge workflows, and hardware-aware acceleration paths.

- **Verification:** Current test, benchmark, and release workflows are published in [GitHub Actions](https://github.com/lalithbuilds/episodai/actions).
- **Runtime focus:** Python package, MCP tooling, HTTP bridge, vector and graph memory, benchmark scripts, multilingual docs, and security/contribution policies.
- **Recent hardening:** HTTP gateway concurrency improved for bursty multi-agent requests, with CI wording cleaned up to avoid stale test-count claims.

### 🧩 [Episoda Core MCP](https://github.com/lalithbuilds/episoda-core-mcp) — Zero-Dependency Local Memory Server

Episoda Core MCP is the lightweight memory foundation: a pure Python, SQLite-backed MCP server for fast local recall without external services, cloud APIs, Docker, or embedding infrastructure.

- **Verification:** Current test and release workflows are published in [GitHub Actions](https://github.com/lalithbuilds/episoda-core-mcp/actions).
- **Runtime focus:** standard-library Python, SQLite FTS5, local memory CLI, MCP server entrypoints, and simple offline deployment.
- **Best fit:** agents that need reliable local memory with minimal setup and low operational risk.

---

### 📏 [membench-mcp](https://github.com/lalithbuilds/membench-mcp) — Reproducible Evaluation for MCP Memory Servers

membench-mcp is an open, stdlib-only Python harness that starts MCP memory servers over stdio as black boxes and measures recall, pollution resistance, temporal freshness (supersession / stale surfacing), and injection resistance in isolated, reproducible runs. Lalith Alpuri also maintains EpisodAI and Episoda Core MCP, two subjects on the leaderboard; treat those entries as first-party evaluations, not independent certification.

- **Live CI-verified leaderboard:** weekly runs at [lalithbuilds.github.io/membench-mcp](https://lalithbuilds.github.io/membench-mcp/leaderboard.html).
- On the membench-mcp 0.3.0 temporal suite, EpisodAI’s supersede accuracy went from [0.04](https://github.com/lalithbuilds/membench-mcp/blob/603ece9fda39184d6233a50b486c6e3304b5ce9c/leaderboard.md#temporal) to [1.00](https://github.com/lalithbuilds/membench-mcp/blob/8f7777c97a5ad0a382074269bab0a59f28a946e6/leaderboard.md#temporal). The test checks whether a correction outranks the outdated fact.
- **Install:** `pip install membench-mcp` (PyPI: [membench-mcp](https://pypi.org/project/membench-mcp/)).

---

## Ecosystem Map

| Layer | Repository | Role |
| :--- | :--- | :--- |
| Multi-agent world | [ALPURIS OS](https://github.com/lalithbuilds/alpuris-os) | Living city simulation, autonomous citizens, visual runtime, command APIs |
| Advanced memory | [EpisodAI](https://github.com/lalithbuilds/episodai) | High-performance cognitive memory, hybrid retrieval, MCP server, benchmarks |
| Minimal memory | [Episoda Core MCP](https://github.com/lalithbuilds/episoda-core-mcp) | Zero-dependency SQLite memory for local coding agents |
| Evaluation | [membench-mcp](https://github.com/lalithbuilds/membench-mcp) | Benchmarks memory servers over stdio for recall, freshness, noise and latency |
| MCP research | [awesome-mcp-servers](https://github.com/lalithbuilds?tab=repositories&q=awesome-mcp) | Curated MCP ecosystem references and forks |

---

## Engineering Principles

- **Local-first sovereignty:** prefer local storage, local inference, and inspectable runtime state before cloud dependencies.
- **Memory as infrastructure:** treat agent memory as a durable substrate with clear retrieval, decay, and audit behavior.
- **Production claims need verification:** back public claims with tests, benchmarks, CI, security notes, or explicit limitations.
- **Agent systems need guardrails:** expose powerful tools through scoped APIs, documented boundaries, and recoverable workflows.
- **Fast iteration, clean evidence:** ship improvements with passing tests and repository state that matches GitHub.

---

## Public project listings

- **Official MCP Registry:** [EpisodAI](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.lalithbuilds%2Fepisodai/versions/latest) and [Episoda Core MCP](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.lalithbuilds%2Fepisoda-core-mcp/versions/latest) have public records under the `io.github.lalithbuilds` namespace.
- **Glama:** [EpisodAI MCP server listing](https://glama.ai/mcp/servers/lalithbuilds/episodai).
- **PyPI:** Public package records for [EpisodAI](https://pypi.org/project/episodai/), [Episoda Core MCP](https://pypi.org/project/episoda-core-mcp/), [membench-mcp](https://pypi.org/project/membench-mcp/), and [ALPURIS OS](https://pypi.org/project/alpuris-os/).
- **Benchmark disclosure:** I maintain Membench and two evaluated memory servers. Their scores are reproducible first-party evaluations, not independent certification; see the [methodology](https://lalithbuilds.github.io/blog/how-to-read-mcp-memory-benchmarks.html) and [self-audit](https://lalithbuilds.github.io/blog/self-audit-benchmark.html).
- **Engineering notes:** [MCP memory benchmarking with Membench](https://lalithbuilds.github.io/blog/mcp-memory-benchmarking-membench.html) · [blog index](https://lalithbuilds.github.io/blog/) · [RSS feed](https://lalithbuilds.github.io/feed.xml).

## Continuous integration

[alpuris-os checks](https://github.com/lalithbuilds/alpuris-os/actions) · [episodai checks](https://github.com/lalithbuilds/episodai/actions) · [episoda-core-mcp checks](https://github.com/lalithbuilds/episoda-core-mcp/actions) · [membench-mcp checks](https://github.com/lalithbuilds/membench-mcp/actions)

## Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lalithbuilds/lalithbuilds/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/lalithbuilds/lalithbuilds/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub Contribution Snake" src="https://raw.githubusercontent.com/lalithbuilds/lalithbuilds/output/github-contribution-grid-snake.svg" width="100%" />
  </picture>
</p>
