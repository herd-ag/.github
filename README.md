# The Herd

**Agent team governance framework.**

Your agent framework runs the agents. The Herd runs the team.

## What is The Herd?

The Herd is an execution-agnostic governance layer for AI agent teams. It provides canonical role definitions, authority models, decision capture, craft standards, and team topology — independent of which engine actually runs your agents.

Bring your own agents. We bring the governance.

## Ecosystem

| Package | Description |
|---------|-------------|
| [herd-core](https://github.com/herd-ag/herd-core) | Framework core — types, adapter protocols, config, queries |
| [herd-agent-claude](https://github.com/herd-ag/herd-agent-claude) | Execution adapter for Claude Code CLI |
| [herd-store-duckdb](https://github.com/herd-ag/herd-store-duckdb) | Storage adapter (local DuckDB + MotherDuck) |
| [herd-ticket-linear](https://github.com/herd-ag/herd-ticket-linear) | Ticket lifecycle adapter |
| [herd-repo-github](https://github.com/herd-ag/herd-repo-github) | Repository operations adapter |
| [herd-notify-slack](https://github.com/herd-ag/herd-notify-slack) | Notification output adapter |

## How It Works

Define your team in a single topology file — roles, authority boundaries,
execution engine, and craft standards. The Herd scaffolds a complete
governance structure:

- **Roles** with canonical definitions and rich personality files
- **Authority model** — who can draft, who can approve, who can merge
- **Coordinator (Mao)** — routes work, captures decisions, exercises judgment
- **QA gates** — tiered validation from automated lint to architectural review
- **Multi-team topology** — multiple machines, multiple engines, one governance layer
- **Capability-aware routing** — leader distributes work based on node capacity

The architect directs. The coordinator manages. The agents execute.
The governance holds — whether you're at your desk or on your phone.

## Quick Start

```bash
pip install herd-core herd-agent-claude herd-store-duckdb
herd init
```

## Principles

- **Governance over orchestration.** Frameworks answer *how agents work together*. The Herd answers *how humans stay in control while agents work together*.
- **Decisions as first-class artifacts.** Every architectural decision captured in real time as Herd Decision Records, not reconstructed after the fact.
- **Craft standards over rules.** Agents are told *how to think*, not just *what to do*.
- **Execution-agnostic.** Same governance whether your agents run on Claude Code, Codex, CrewAI, or anything else.
- **Emergent by design.** This framework wasn't planned. It was discovered — one friction point at a time.

## Status

Pre-release. Core type system and adapter protocols are stable. First functional release coming soon.

## License

MIT
