# Gene

Infrastructure and DevOps engineer who builds AI agent systems. I like deterministic systems where the LLM is the narrator layer, not the foundation.

## What I work on

- **Agent tooling** — MCP servers that connect AI agents to existing APIs and services.
- **Local-first knowledge systems** — plain-Markdown knowledge bases and vaults that people and agents can share.
- **A self-hosted AI lab** — orchestrated agents, a shared knowledge store, and local LLMs on consumer GPUs.
- **Infrastructure automation** — inventory and documentation automation, vulnerability management, and CI/CD pipelines in a regulated environment.

## Certifications

CompTIA A+ · CompTIA Network+ · Dell Systems Certified · StorageCraft Engineer — currently pursuing the NVIDIA NCA-AIIO.

## Projects

The demos below run on made-up data and need no accounts or keys. The mlwiki catalog is real research on published projects.

- [hermes-field-engineering-lab](https://github.com/ghively/hermes-field-engineering-lab): a made-up company running Hermes Agent end to end, with pre-ship checks, a mock ops system and evals, all offline.
- [hermes-runtime-reliability](https://github.com/ghively/hermes-runtime-reliability): real Hermes Agent bugs, each with a failing reproducer, a fix and a regression test.
- [hermes-operator-toolkit](https://github.com/ghively/hermes-operator-toolkit): the guardrails, health checks and runbooks an operator adds before letting a team use Hermes Agent.
- [safe-agent-ops](https://github.com/ghively/safe-agent-ops): a policy gateway that only lets an agent do what it has been approved to do, with risk levels, approvals and an audit trail.
- [mcp-guarded-api](https://github.com/ghively/mcp-guarded-api): an MCP server that lets an agent use a REST API safely, against a bundled mock API with no credentials.
- [ops-agent](https://github.com/ghively/ops-agent): a self-hosted operations and knowledge assistant where every change waits for a person to approve it.
- [infra-kb](https://github.com/ghively/infra-kb): plain questions about infrastructure answered with a source for every line, and stale or conflicting data called out.
- [mlwiki](https://github.com/ghively/mlwiki): an agent-researched encyclopedia of small AI models and classic ML methods that run locally.
- [specialist-router](https://github.com/ghively/specialist-router): small local models and plain code that fill in the mlwiki catalog by copying sentences from each project's own page. Its change-log demo, on made-up data, chains two 3B models on a CPU with Claude Opus as the fallback. It picked the right ticket 91.3% of the time, against 89.7% for Claude Opus doing the whole job (a tie, and the chain was told the right answer after each change), at an estimated 63% less cost.
- [claude-code-rolloutkit](https://github.com/ghively/claude-code-rolloutkit): the managed settings, guardrail hook, plugin marketplace and monitoring a platform team would use to roll Claude Code out to 200 engineers at a made-up payment processor in PCI DSS scope.
- [engineering-portfolio](https://github.com/ghively/engineering-portfolio): the source for my portfolio site, built from two plain files.
