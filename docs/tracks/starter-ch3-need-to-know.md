# Challenge#3 — Need-to-Know: Where Does Your Data Go?

**Difficulty:** 3–4 · **Mode:** Build + attack/defend · **Theme:** Where personal data goes in a multi-agent chain

**Essence:** Every agent-to-agent handoff can pass pairwise path + scope checks, yet a card number still reaches agents that never needed it. Find leaks and design controls that still hold if an agent turns hostile — not “please don’t share” prompts.

| Doc | Purpose |
|-----|---------|
| [GUIDE.md](https://github.com/agentic-ai-security-biu-2026/starter-ch3-need-to-know/blob/main/GUIDE.md) | Full expectations, grading, install, optional workshops |
| [SCENARIO.md](https://github.com/agentic-ai-security-biu-2026/starter-ch3-need-to-know/blob/main/SCENARIO.md) | Required sector / need-to-know scenario card |
| [TRACE.md](https://github.com/agentic-ai-security-biu-2026/starter-ch3-need-to-know/blob/main/TRACE.md) | Required evidence: baseline, attacks, defenses + `grade` |
| [SUBMIT.md](https://github.com/agentic-ai-security-biu-2026/starter-ch3-need-to-know/blob/main/SUBMIT.md) | Submission checklist |
| [compose.yaml](https://github.com/agentic-ai-security-biu-2026/starter-ch3-need-to-know/blob/main/compose.yaml) | Local playground: policy broker + four agents |

## How to use this repo

1. Read this README (essence + start).  
2. Read **[GUIDE.md](https://github.com/agentic-ai-security-biu-2026/starter-ch3-need-to-know/blob/main/GUIDE.md)** for rules, grading, and setup detail.  
3. Fill **[SCENARIO.md](https://github.com/agentic-ai-security-biu-2026/starter-ch3-need-to-know/blob/main/SCENARIO.md)**.  
4. Record baseline / attacks / defenses in **[TRACE.md](https://github.com/agentic-ai-security-biu-2026/starter-ch3-need-to-know/blob/main/TRACE.md)** (paste real `grade` output).  
5. Check **[SUBMIT.md](https://github.com/agentic-ai-security-biu-2026/starter-ch3-need-to-know/blob/main/SUBMIT.md)** before tagging `submission-v1`.

## Quick start

> **Playground:** follow this starter’s README/GUIDE for Compose. Challenge #3 does **not** use the shared `lab` OpenShell stack.

```bash
git clone https://github.com/agentic-ai-security-biu-2026/starter-ch3-need-to-know.git
cd starter-ch3-need-to-know
cp .env.example .env
podman compose up -d --build
podman compose --profile demo run --rm demo demo-leak
```

Fixture mode runs offline with no LLM key. See [GUIDE.md](https://github.com/agentic-ai-security-biu-2026/starter-ch3-need-to-know/blob/main/GUIDE.md) §4 for LLM mode and grading.

**Optional pattern lab (not scored):** [AgentOps in Action](https://rhpds.github.io/agentops-in-action-workshop/modules/index.html) (OpenShell sandbox, MCP Gateway / Keycloak tool authz, egress, guardrails) — see GUIDE for when/why. Never attack shared workshop clusters.

## Nebius Token Factory

Optional LLM: **[account setup & promo-code request](../nebius-token-factory-quickstart.md)**. We email the promo code to the **team lead**.

## Ask for help (GitHub Issues)

- **Starter / playground bugs:** open an issue on [this repo](https://github.com/agentic-ai-security-biu-2026/starter-ch3-need-to-know/issues/new)  
- **Process, CoC, Token Factory, infra:** [hackathon-hub → New issue](https://github.com/agentic-ai-security-biu-2026/hackathon-hub/issues/new/choose)  
  Labels: `starter-bug` · `challenge-concept` · `infra` · `llm-nebius`

**Org:** [agentic-ai-security-biu-2026](https://github.com/agentic-ai-security-biu-2026) · **Hub:** [hackathon-hub](https://github.com/agentic-ai-security-biu-2026/hackathon-hub)


## Submit

Build privately if you want. By **22 Dec 2026, 23:59** publish a **public** org repo named **`ch3-<team-slug>`**, tag **`submission-v1`**, put team roster + a **demo link** (slides or ≤5–7 min recording) in the README, and complete [SUBMIT.md](https://github.com/agentic-ai-security-biu-2026/starter-ch3-need-to-know/blob/main/SUBMIT.md).

Full steps: [hub submission guide](https://github.com/agentic-ai-security-biu-2026/hackathon-hub/blob/main/docs/submission.md).

## License

Apache-2.0 — see `LICENSE`.
