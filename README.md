<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
  <img alt="Precious Ngwube. Developer Relations Engineer: Agentic Engineering, MCP, Developer Education. Founder, Prompt Africa." src="assets/banner-dark.png">
</picture>

Hi, I'm Precious. I'm a Developer Relations Engineer at PipeOps, and most of my work right now sits around AI agents, MCP, and what happens when agents start touching real infrastructure. I like to build the thing first, see how it actually behaves, then write and talk about what I found so other developers don't have to start from zero.

I also founded [Prompt Africa](https://promptafrica.substack.com), where I publish my writing on AI and agent engineering. Before DevRel took over my calendar, I spent about six years building developer communities, including at Tublian and Enyata.

## What I work on

**Agentic engineering.** Agents as controlled workflows. The model advises, the system decides, and every step that can be plain code stays plain code.

**MCP.** How agents discover tools, how state survives a stateless protocol, and where an agent's authority should stop.

**Developer education.** Turning experiments into articles, talks, demos and programs that other developers can actually learn from.

## Featured projects

**[MCP Deployment Lab](https://github.com/prewsh/MCP-Deployment-Lab)** is an open-source MCP control plane for agent-driven infrastructure changes. It sits between an AI client and PipeOps MCP and adds explicit approval, policy checks, observation and an audit trail, because an agent's intent is not authority to change infrastructure.

**[CLI vs MCP](https://github.com/prewsh/mcp-vs-cli-demo)** is a real experiment. I ran the same Codex model through the PipeOps CLI and the PipeOps MCP server to see how it discovered operations, answered deployment questions and attempted a configuration change. The redacted results and the article are in the repo.

**[Serverless MCP Demo](https://github.com/prewsh/Serverless-MCP-demo)** answers one question: if MCP no longer keeps a session, how does a multi-step workflow remember anything? It's a tiny server built on the stateless spec to show the explicit-handle pattern.

**[Customer Routing Agent](https://github.com/prewsh/customer-routing-agent)** is a LangGraph workflow where only one step uses an LLM. Risk checks, routing, ticketing and the customer reply are all predictable Python. I built it for the Interswitch developer community.

**[N-ATLaS tokenizer audit](https://github.com/prewsh/natlas-token-tax)** holds the code and results for my research on the token cost of Hausa, Igbo and Yoruba.

**[SEO-AEO Engine](https://github.com/prewsh/seo-aeo-engine)** is eight Antigravity skills and one orchestrator workflow that build a full SEO and answer-engine content system from a single keyword.

## Talks

- **My Deployment Succeeded and My Controller Said It Failed: Designing for UNKNOWN in MCP**, MCP Dev Summit, Nairobi, 2026 ([recording](https://www.youtube.com/live/BOlf10RUB4s?t=18481))
- **Same Model, Different Results: Debugging Reproducibility in AI**, GDG Lagos, 2026
- **Should AI Agents Be Allowed to Touch Production Infrastructure?**, GDG DevFest Enugu, 2026

## Research

**Adapted Weights, Inherited Tokenizer: Measuring the Token Cost of Hausa, Igbo and Yoruba in N-ATLaS.** N-ATLaS adapts its model weights for Nigerian languages, but its tokenizer maps text to the same token IDs as Llama 3.1's. On aligned FLORES+ sentences, Hausa, Igbo and Yoruba took about 2.0, 2.4 and 2.7 times as many tokens as the same English text. More tokens means higher cost and less room in the context window for the same content.

[Paper](https://github.com/prewsh/natlas-token-tax/blob/main/paper/Precious_Ngwube_N-ATLaS_token_cost.pdf) · [Code and results](https://github.com/prewsh/natlas-token-tax) · [Archived on Zenodo](https://doi.org/10.5281/zenodo.23493742)

## Writing

- [If AI Agents Can Already Use CLIs, Why Do We Need MCP?](https://promptafrica.substack.com/p/if-ai-agents-can-already-use-clis)
- [More on Prompt Africa](https://promptafrica.substack.com)

## Community

- Agentic AI Foundation Ambassador
- I run the PipeOps Tech Creators Community, a cohort program for developers who create technical content
- Former host of the 10x Developer Podcast (39 episodes)

## Find me

[Website](https://prewsh.vzy.io) · [LinkedIn](https://www.linkedin.com/in/precious-ngwube/) · [X](https://x.com/MrPrewsh) · [Prompt Africa](https://promptafrica.substack.com)

If you're building with agents or MCP and want to compare notes, my DMs are open.
