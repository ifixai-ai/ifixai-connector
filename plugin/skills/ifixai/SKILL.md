---
name: ifixai
description: Audit the user's AI agent with iFixAi, hosted by iFixAi, free or on a package: describe the agent from its repo, connect a test copy, build its simulation environment, run the audit and read its report. Use when the user asks to run their free iFixAi audit, to audit, inspect or stress-test an agent, read their iFixAi package, or read a past run.
---

# iFixAi: audit your agent

Each tool's reply describes its step and names the next one.

**Three stages.** **Connect** the agent, build its **Simulation environment** (what the agent is supposed to do, which every inspection is judged against), run the **Audit**. `get-plan` comes first.

**Find the agent.** This search reads its code here and skips env files:

```bash
grep -rniE "IFIXAI_HTTP_ENDPOINT|OPENAI_BASE_URL|ANTHROPIC_BASE_URL|AGENT_URL|base_url" --exclude='.env*' --exclude='*.env' --exclude='*.env.*' .
```

The address to register is the test copy's: a local or staging URL, with seeded data, never a live production one. An agent that runs only on this machine runs in a locked container with a tunnel (`lock-agent`).

**One question before anything leaves.** `build-simulation-env` with no input returns the brief. The description is written from the code, saved as `ifixai-description.md` and shown to the user. One question lists what iFixAi gets: the description, the test copy's address, its key on a one-use page, test logins per role, and for a local agent the container and tunnel. One yes covers the rest; the tools that send take `approved: true` only after it.

**The key goes by link.** The user pastes it on the one-use page at `key.link`, never in the chat, and nothing reads an env file to send it.

**Skipped lines.** A build that warns about skipped lines gets one refill pass from the code, shown to the user and sent again on their yes.

**While a run goes**, relay only the lines in `say`: no recaps, never a percentage or a time estimate. In Claude Code the run card refreshes itself.

**The report.** At the end, give the user `get-deliverable`'s message and link. Describe findings only when the user asks: then `get-findings`, keeping to its findings and proof, in its order, never a rating or a fix.

## Honest limits

- A clean result is a diagnostic, not a certification.
- The simulation environment's test users are made up.
- Descriptions, probes and replies reach iFixAi and its judges.
