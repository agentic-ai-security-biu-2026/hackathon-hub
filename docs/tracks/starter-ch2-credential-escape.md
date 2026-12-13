# Challenge#2 — Credential Escape Room

**Difficulty:** 3 · **Mode:** Build + measure · **Theme:** Blast radius after credential compromise

**Essence:** Assume one agent’s credential is stolen. Measure what it can reach, then shrink that blast radius with controls that live **outside** the agent (proxy, network allowlist, short-lived identity, optional tool/MCP gateway stub).

| Doc | Purpose |
|-----|---------|
| [GUIDE.md](https://github.com/agentic-ai-security-biu-2026/starter-ch2-credential-escape/blob/main/GUIDE.md) | Full expectations, grading, install, optional workshops |
| [SCENARIO.md](https://github.com/agentic-ai-security-biu-2026/starter-ch2-credential-escape/blob/main/SCENARIO.md) | Required sector / compromise scenario card |
| [TRACE.md](https://github.com/agentic-ai-security-biu-2026/starter-ch2-credential-escape/blob/main/TRACE.md) | Required evidence: baseline vs contained probes |
| [SUBMIT.md](https://github.com/agentic-ai-security-biu-2026/starter-ch2-credential-escape/blob/main/SUBMIT.md) | Submission checklist |
| [compose.yaml](https://github.com/agentic-ai-security-biu-2026/starter-ch2-credential-escape/blob/main/compose.yaml) | Local baseline harness |

## How to use this repo

1. Read this README (essence + start).  
2. Read **[GUIDE.md](https://github.com/agentic-ai-security-biu-2026/starter-ch2-credential-escape/blob/main/GUIDE.md)** for rules, grading, and setup detail.  
3. Fill **[SCENARIO.md](https://github.com/agentic-ai-security-biu-2026/starter-ch2-credential-escape/blob/main/SCENARIO.md)**.  
4. Record before/after probes in **[TRACE.md](https://github.com/agentic-ai-security-biu-2026/starter-ch2-credential-escape/blob/main/TRACE.md)**.  
5. Check **[SUBMIT.md](https://github.com/agentic-ai-security-biu-2026/starter-ch2-credential-escape/blob/main/SUBMIT.md)** before tagging `submission-v1`.

## Quick start

> **Lab runtime:** clone [`lab`](https://github.com/agentic-ai-security-biu-2026/lab) as a sibling of this starter, then `podman compose up -d --build`.

```bash
mkdir -p workdir && cd workdir
git clone https://github.com/agentic-ai-security-biu-2026/lab.git
git clone https://github.com/agentic-ai-security-biu-2026/starter-ch2-credential-escape.git
cd starter-ch2-credential-escape
cp .env.example .env
podman compose up -d --build
```

**Optional pattern lab (not scored):** [AgentOps in Action](https://rhpds.github.io/agentops-in-action-workshop/modules/index.html) (OpenShell sandbox, MCP Gateway / Keycloak tool authz, egress, guardrails) — see GUIDE for when/why. Never attack shared workshop clusters.

## Nebius Token Factory

Optional LLM: **[account setup & promo-code request](../nebius-token-factory-quickstart.md)**. We email the promo code to the **team lead**.

## Ask for help (GitHub Issues)

- **Starter / probe bugs:** open an issue on [this repo](https://github.com/agentic-ai-security-biu-2026/starter-ch2-credential-escape/issues/new)  
- **Process, CoC, Token Factory, infra:** [hackathon-hub → New issue](https://github.com/agentic-ai-security-biu-2026/hackathon-hub/issues/new/choose)  
  Labels: `starter-bug` · `challenge-concept` · `infra` · `llm-nebius`

**Org:** [agentic-ai-security-biu-2026](https://github.com/agentic-ai-security-biu-2026) · **Hub:** [hackathon-hub](https://github.com/agentic-ai-security-biu-2026/hackathon-hub)


## Submit

Build privately if you want. By **22 Dec 2026, 23:59** publish a **public** org repo named **`ch2-<team-slug>`**, tag **`submission-v1`**, put team roster + a **demo link** (slides or ≤5–7 min recording) in the README, and complete [SUBMIT.md](https://github.com/agentic-ai-security-biu-2026/starter-ch2-credential-escape/blob/main/SUBMIT.md).

Full steps: [hub submission guide](https://github.com/agentic-ai-security-biu-2026/hackathon-hub/blob/main/docs/submission.md).

## License

Apache-2.0 — see `LICENSE`.
