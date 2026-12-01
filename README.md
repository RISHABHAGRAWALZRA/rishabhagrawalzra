# Rishabh Agrawal

**Software Engineer — Backend & AI Agent Infrastructure @ [Morphic](https://morphic.com)**

I build the backend that makes AI agents work in production: the agent harness, the tools agents call, and the infrastructure around them — multi-model orchestration, context management, sandboxed code execution, evals and cost. Before Morphic I spent 3.5 years on high-throughput backend and blockchain infrastructure in Go, Rust and TypeScript at Avail and Polygon.

## 🤖 Now — Morphic · Aug 2026 – present

Morphic is an AI creative studio for video, images and voice. I work on its AI agent, the Copilot, and built its MCP server.

**Morphic MCP server — designed, built and owned end to end**
- A remote [MCP](https://modelcontextprotocol.io) server that lets Claude, ChatGPT and other AI apps drive Morphic, with 80+ tools across image, video, audio, voice, timeline and 3D work.
- Its own OAuth 2.1 authorization server: PKCE, rotating refresh tokens with reuse detection, SSRF-guarded client metadata discovery and per-organization access control.
- Interactive MCP App views rendered inside Claude and ChatGPT: generation cards, model and voice pickers, plan approval, and timeline and 3D previews.
- Copilot tasks: an outside agent hands a whole multi-step job to Morphic's agent, which keeps running on the server under a hard credit limit after the caller's turn ends.
- Idempotent paid calls, per-organization credit caps, per-tool and per-client metrics, and end-to-end tests that drive the server with real agents.

**Agent harness**
- **Model integration:** brought a dozen frontier models from Anthropic, OpenAI, Google, xAI and others into the harness as orchestrator and subagent models, each with its own prompts, routing and staged rollout by plan tier.
- **Context management:** per-model compaction limits, leaner tool results and prompt-cache tuning; now moving the compaction trigger from a byte estimate (7% off in testing) to the provider's own token count (under 1% off), behind a shadow meter first.
- **Sandboxed code execution:** cut sandbox API requests per agent command, moved file restores into the sandbox, and fixed request-size and network-reach failures.

**Workflows, prompts and evals**
- Redesigned production agent workflows by moving deterministic steps out of the prompt and into a code library: LLM cost per minute of output down 69% on one workflow in production; on another, cost per run down 21% at equal or better quality in staging trials, with half the model steps.
- Built a benchmark harness that runs candidate models on real customer workflows with real generations, graded by LLM judges against pinned rubrics, with cost attributed per model and per subagent. Used for model sweeps and A/B tests of workflow and prompt variants before changing defaults.

## ⛓️ Before

**Avail** — Software Engineer, backend & blockchain infrastructure · Jul 2023 – May 2026
- Data-availability integrations across five rollup stacks (OP Stack, Arbitrum Nitro, Polygon CDK, ZKsync Era, Sovereign SDK), live on 7+ production chains including Sophon, Lens and Space and Time.
- An EVM benchmarking system: a distributed fleet of chains driven by a concurrent transaction generator at 11K TPS in aggregate, with a real-time indexer and query layer.
- Avail Nexus, a cross-chain payment backend in Go: fee grants, sponsored approvals and MPC threshold signatures.
- Ported light-client verification from Rust to WebAssembly so it runs in the browser.

**Polygon Labs** — Backend Engineer · Nov 2022 – Jul 2023
- Watchgod: an event-driven transaction status service (Node.js, Redis pub/sub, webhooks) that replaced RPC polling.
- Hardened public wallet APIs, with full unit tests and K6 load testing.

## 🌐 Open source
- [OffchainLabs/nitro #2666](https://github.com/OffchainLabs/nitro/pull/2666) (Go): modular data-availability interface, merged upstream
- [Sovereign-Labs/sovereign-sdk #1709](https://github.com/Sovereign-Labs/sovereign-sdk/pull/1709) (Rust): data-availability adapter, merged upstream

## 🧠 Stack
- **AI systems:** MCP, agent harnesses, multi-model LLM orchestration, context compaction, prompt caching, evals and LLM-as-judge, sandboxed code execution
- **Languages:** TypeScript, Go, Rust, SQL, Solidity
- **Backend:** PostgreSQL, Redis, Kafka, Temporal, gRPC, OAuth 2.1, Docker, Cloud Run, Vercel AI SDK

## 📚 Education
**ABV-IIITM Gwalior** — Integrated B.Tech (IT) + MBA, 2018 – 2023

## 📫 Connect
[Portfolio](https://rishabhagrawalzra.github.io/) · [LinkedIn](https://www.linkedin.com/in/rishabhagrawalzra/) · [Email](mailto:rishabhagrawalzra@gmail.com) · [X](https://x.com/rsh_agrawal)

<p align="center">
  <a href="https://github.com/RISHABHAGRAWALZRA/rishabhagrawalzra.github.io">
    <img alt="GitHub followers" src="https://img.shields.io/github/followers/RISHABHAGRAWALZRA?style=social">
  </a>
  <a href="https://github.com/RISHABHAGRAWALZRA/rishabhagrawalzra.github.io/stargazers">
    <img alt="GitHub stars" src="https://img.shields.io/github/stars/RISHABHAGRAWALZRA/rishabhagrawalzra.github.io?style=social">
  </a>
</p>
