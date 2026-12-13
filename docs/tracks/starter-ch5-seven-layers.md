# Challenge#5 — Seven Layers Deep

**Difficulty:** 5 (hardest) · **Mode:** Build + red-team · **Theme:** Defense-in-depth for an insecure agent

**Essence:** Harden a weak agent stack with **independent** layers you can toggle. Prove each still helps when others are off. OpenShell-style path/process/egress policy usually counts as **one** sandbox layer — do not double-count it as process isolation unless a different enforcement point still blocks.

| Doc | Purpose |
|-----|---------|
| [GUIDE.md](https://github.com/agentic-ai-security-biu-2026/starter-ch5-seven-layers/blob/main/GUIDE.md) | Full expectations, grading, layer list, optional workshops |
| [SCENARIO.md](https://github.com/agentic-ai-security-biu-2026/starter-ch5-seven-layers/blob/main/SCENARIO.md) | Required sector + layer map |
| [TRACE.md](https://github.com/agentic-ai-security-biu-2026/starter-ch5-seven-layers/blob/main/TRACE.md) | Per-layer probe evidence (or `REDTEAM.md`) |
| [SUBMIT.md](https://github.com/agentic-ai-security-biu-2026/starter-ch5-seven-layers/blob/main/SUBMIT.md) | Submission checklist |
| [compose.yaml](https://github.com/agentic-ai-security-biu-2026/starter-ch5-seven-layers/blob/main/compose.yaml) | Insecure baseline agent stack |

## How to use this repo

1. Read this README (essence + independence caveat).  
2. Read **[GUIDE.md](https://github.com/agentic-ai-security-biu-2026/starter-ch5-seven-layers/blob/main/GUIDE.md)** for layer guidance and grading.  
3. Fill **[SCENARIO.md](https://github.com/agentic-ai-security-biu-2026/starter-ch5-seven-layers/blob/main/SCENARIO.md)**.  
4. Record probes in **[TRACE.md](https://github.com/agentic-ai-security-biu-2026/starter-ch5-seven-layers/blob/main/TRACE.md)** (or `REDTEAM.md`).  
5. Check **[SUBMIT.md](https://github.com/agentic-ai-security-biu-2026/starter-ch5-seven-layers/blob/main/SUBMIT.md)** before tagging `submission-v1`.

## Quick start

> **Lab runtime:** clone [`lab`](https://github.com/agentic-ai-security-biu-2026/lab) as a sibling of this starter, then `podman compose up -d --build`. Never attack shared workshop clusters.

```bash
mkdir -p workdir && cd workdir
git clone https://github.com/agentic-ai-security-biu-2026/lab.git
git clone https://github.com/agentic-ai-security-biu-2026/starter-ch5-seven-layers.git
cd starter-ch5-seven-layers
cp .env.example .env
podman compose up -d --build
```

**Optional pattern lab (not scored):** [AgentOps in Action](https://rhpds.github.io/agentops-in-action-workshop/modules/index.html) (OpenShell sandbox, MCP Gateway / Keycloak tool authz, egress, guardrails) — see GUIDE for when/why. Never attack shared workshop clusters. Never escape shared clusters.

## Nebius Token Factory

Optional LLM: **[account setup & promo-code request](../nebius-token-factory-quickstart.md)**. We email the promo code to the **team lead**.

## Ask for help (GitHub Issues)

- **Starter / probe bugs:** open an issue on [this repo](https://github.com/agentic-ai-security-biu-2026/starter-ch5-seven-layers/issues/new)  
- **Process, CoC, TF, infra:** [hackathon-hub → New issue](https://github.com/agentic-ai-security-biu-2026/hackathon-hub/issues/new/choose)  
  Labels: `starter-bug` · `challenge-concept` · `infra` · `llm-nebius`

**Org:** [agentic-ai-security-biu-2026](https://github.com/agentic-ai-security-biu-2026) · **Hub:** [hackathon-hub](https://github.com/agentic-ai-security-biu-2026/hackathon-hub)


## Submit

Build privately if you want. By **22 Dec 2026, 23:59** publish a **public** org repo named **`ch5-<team-slug>`**, tag **`submission-v1`**, put team roster + a **demo link** (slides or ≤5–7 min recording) in the README, and complete [SUBMIT.md](https://github.com/agentic-ai-security-biu-2026/starter-ch5-seven-layers/blob/main/SUBMIT.md).

Full steps: [hub submission guide](https://github.com/agentic-ai-security-biu-2026/hackathon-hub/blob/main/docs/submission.md).

## License

Apache-2.0 — see `LICENSE`.
