# Pedro Villaça

I build open-source tools for coding agents and use them to ship products at [Faberi](https://faberi.dev), the company I co-founded.

[Portfolio](https://villaca.xyz) · [Halv](https://halv.ai) · [Crux](https://github.com/pedr0v/crux) · [Play 38-0](https://38nil.fun)

## Halv · A desktop workspace for coding agents

I built [Halv](https://halv.ai) to run Claude Code and Codex side by side. I can ask one agent to trace a bug while another tests a fix. The desktop app compresses context locally. Halv Cloud routes tasks between models and rotates accounts automatically.

[![Halv workspace with Claude Code planning a refactor and Codex investigating a failing test](assets/halv.webp)](https://halv.ai)

In my [SWE-rebench pilot](https://halv.ai/blog/halv-swe-rebench-astra-42-pairs/), I ran 14 tasks three times each. Codex alone and Codex with Halv each passed **25 of 42 runs**. With Halv, model costs fell **57.1%**, from $337.50 to $144.67.

[Download Halv](https://halv.ai/download/) · [Source code](https://github.com/halv-ai/halv) · Rust, Tauri, React, TypeScript

## Crux · Code navigation for agents

“Who calls this function?” should take one tool call. I built [Crux](https://github.com/pedr0v/crux), a Rust MCP server that answers questions like this using a compiler-generated SCIP index.

On [48 code navigation questions](https://github.com/pedr0v/crux#benchmark), Codex got **43 right with Crux** and **28 with grep**. It used **47% fewer tokens** per correct answer with Crux.

## How I ship products

For Halv, 38-0 and Estalo, I automated the workflow from feature request to production. Separate agents implement changes, review code and run QA. After release, automated checks monitor production and trigger rollbacks when they detect a failure. I step in when an agent needs a decision.

- **[38-0](https://38nil.fun)** — An open-source football game that reached **40,000+ daily visitors**. Each multiplayer room runs in its own Cloudflare Durable Object. [Source code](https://github.com/pedr0v/38-0)
- **[Estalo](https://estalo.xyz)** — A Flutter app for mental math. My visual QA tool captures onboarding screens and records animations frame by frame.
- **[Korui](https://korui.com.br)** — I built a custom CRM and a shopping assistant for the web and WhatsApp. The assistant uses Claude to search Shopify and update carts. In my evaluations, a cached knowledge base beat hybrid RAG on answer quality and cost.
