# Challenge#4 — Policy Compiler

**Difficulty:** 3–4 · **Mode:** Build · **Theme:** NL policy → enforceable controls · **Strong grad / paper fit**

**Essence:** Turn English governance into a structured control that **actually denies** a bad action in the harness — with allow/deny evidence and an audit trail. Essays without enforcement do not score.

| Doc | Purpose |
|-----|---------|
| [GUIDE.md](https://github.com/agentic-ai-security-biu-2026/starter-ch4-policy-compiler/blob/main/GUIDE.md) | Full expectations, grading, install, optional workshops |
| [SCENARIO.md](https://github.com/agentic-ai-security-biu-2026/starter-ch4-policy-compiler/blob/main/SCENARIO.md) | Required org + 2–3 policies |
| [TRACE.md](https://github.com/agentic-ai-security-biu-2026/starter-ch4-policy-compiler/blob/main/TRACE.md) | Evidence template (or use automated tests) |
| [policies/sample.md](https://github.com/agentic-ai-security-biu-2026/starter-ch4-policy-compiler/blob/main/policies/sample.md) | Example policies / OpenShell-shaped stubs |
| [SUBMIT.md](https://github.com/agentic-ai-security-biu-2026/starter-ch4-policy-compiler/blob/main/SUBMIT.md) | Submission checklist |
| [compose.yaml](https://github.com/agentic-ai-security-biu-2026/starter-ch4-policy-compiler/blob/main/compose.yaml) | Local policy harness |

## How to use this repo

1. Read this README (essence + start).  
2. Read **[GUIDE.md](https://github.com/agentic-ai-security-biu-2026/starter-ch4-policy-compiler/blob/main/GUIDE.md)** for rules, grading, and setup detail.  
3. Fill **[SCENARIO.md](https://github.com/agentic-ai-security-biu-2026/starter-ch4-policy-compiler/blob/main/SCENARIO.md)**; skim **[policies/sample.md](https://github.com/agentic-ai-security-biu-2026/starter-ch4-policy-compiler/blob/main/policies/sample.md)**.  
4. Prove allow **and** deny via tests or **[TRACE.md](https://github.com/agentic-ai-security-biu-2026/starter-ch4-policy-compiler/blob/main/TRACE.md)**.  
5. Check **[SUBMIT.md](https://github.com/agentic-ai-security-biu-2026/starter-ch4-policy-compiler/blob/main/SUBMIT.md)** before tagging `submission-v1`.

## Quick start

> **Lab runtime:** clone [`lab`](https://github.com/agentic-ai-security-biu-2026/lab) as a sibling of this starter, then `podman compose up -d --build`.

```bash
mkdir -p workdir && cd workdir
git clone https://github.com/agentic-ai-security-biu-2026/lab.git
git clone https://github.com/agentic-ai-security-biu-2026/starter-ch4-policy-compiler.git
cd starter-ch4-policy-compiler
cp .env.example .env
podman compose up -d --build
```

**Optional pattern lab (not scored):** [AgentOps in Action](https://rhpds.github.io/agentops-in-action-workshop/modules/index.html) (OpenShell sandbox, MCP Gateway / Keycloak tool authz, egress, guardrails) — see GUIDE for when/why. Never attack shared workshop clusters.

## Nebius Token Factory

Optional LLM: **[account setup & promo-code request](../nebius-token-factory-quickstart.md)**. We email the promo code to the **team lead**.

## Ask for help (GitHub Issues)

- **Starter / harness bugs:** open an issue on [this repo](https://github.com/agentic-ai-security-biu-2026/starter-ch4-policy-compiler/issues/new)  
- **Process, paper track, TF, infra:** [hackathon-hub → New issue](https://github.com/agentic-ai-security-biu-2026/hackathon-hub/issues/new/choose)  
  Labels: `starter-bug` · `challenge-concept` · `grad-paper` · `infra` · `llm-nebius`

**Org:** [agentic-ai-security-biu-2026](https://github.com/agentic-ai-security-biu-2026) · **Hub:** [hackathon-hub](https://github.com/agentic-ai-security-biu-2026/hackathon-hub)


## Submit

Build privately if you want. By **22 Dec 2026, 23:59** publish a **public** org repo named **`ch4-<team-slug>`**, tag **`submission-v1`**, put team roster + a **demo link** (slides or ≤5–7 min recording) in the README, and complete [SUBMIT.md](https://github.com/agentic-ai-security-biu-2026/starter-ch4-policy-compiler/blob/main/SUBMIT.md).

Full steps: [hub submission guide](https://github.com/agentic-ai-security-biu-2026/hackathon-hub/blob/main/docs/submission.md).

## License

Apache-2.0 — see `LICENSE`.
