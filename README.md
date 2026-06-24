# loop-engineering-skills

A collection of distilled, agent-ready **skills** for Loop Engineering.

Loop engineering is the practice of replacing manual prompting of coding agents with automated systems (loops) that find work, delegate to agents, verify output, persist state, and decide next steps — all without constant human intervention.

This repo contains production-ready `SKILL.md` files you can drop into your `/home/workdir/.grok/skills/` (or equivalent) to give your agent deep expertise in designing, testing, and running reliable agent loops.

## Included Skills

### loop-engineering

The core 14-step roadmap distilled into actionable guidance.

**When to activate**: Any time you are moving from hand-prompting to automated loops for repetitive, machine-verifiable coding work (CI triage, dependency updates, lint-and-fix, flaky test hunting, etc.).

**Key features**:
- The 4-condition test (do not build loops that fail any condition)
- The 5 building blocks (Automations, Worktrees, Skills, Connectors/MCP, Sub-agents)
- Minimum Viable Loop construction order
- Common failure modes (Ralph Wiggum loop, comprehension debt, security tax, etc.)
- Tool-specific notes for Claude Code and Codex (2026)

**Source**: Distilled from the viral X thread by @0xCodez (June 2026) synthesizing Anthropic engineering practices and Addy Osmani’s loop engineering work.

### fm-loop-engineering

A battle-tested playbook for **lifting weak/cheap LLMs toward strong-model quality on formal-verification tasks via loop engineering**. Distilled from a real campaign that took DeepSeek V4 (Flash+Pro) from 49% → 66% faithful on a hard ACSL/Frama-C benchmark by borrowing codex's workflow.

**Key features**:
- Harness toolkit: linear multi-turn, hybrid Flash→Pro cascade, insertion-only cheat-proof, model-driven agent.
- The proven levers in order: multi-turn verifier feedback, verifier-error categorize→repair→mechanical-fix, persistence prompt, cost-routing cascade, agent + tool exploration, pass@N.
- codex-borrowed patterns (apply_patch idea, persistence prompt, proof heuristics, failure taxonomy) and the scaffold-vs-agent verdict for weak models.

### llm-eval-robustness

Generalizable lessons for **integrating or benchmarking an LLM API, and for not being fooled when a model "looks weak" or "looks perfect"**.

**Key features**:
- Rule out integration artifacts before calling a model weak (reasoning-model `max_tokens` truncation, intermittent empty content, endpoint A/B, concurrency ceilings).
- Anti-hang call layer (hard wall-clock deadline + bounded retries + optional cache).
- Rule out cheating before believing a perfect score (faithfulness / structural cheat-proofing — prompting against cheating fails; prevent it structurally).
- Verifier-error mitigation pattern + variance-aware measurement (pass@N, paired analysis, non-random task-order pitfalls).

## How to Use

1. Copy the desired skill folder into your local skills directory (e.g. `~/.grok/skills/` or `/home/workdir/.grok/skills/`). 
2. The agent will automatically discover and offer to load it when relevant triggers appear in conversation.
3. Or explicitly: "Load the loop-engineering skill and help me design a loop for [task]".

## Contributing

New skills should follow the standard skill format (see skill-creator skill). Focus on non-obvious, procedural, or domain-specific knowledge that compounds across loop runs.

PRs welcome for additional loop patterns, tool-specific implementations, or real-world case studies.

## Philosophy

> "Stop prompting. Start designing."

The leverage moved. Most developers still don't need loops yet — only when the task repeats, verification is automated, budget covers waste, and the agent has real tools. This collection exists to help you build the ones that *do* pay off, safely and effectively.

---

*Distilled and maintained with assistance from Grok.*