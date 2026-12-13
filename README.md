# Agentic AI Security Hackathon 2026

**Kickoff:** Sunday **13 December 2026**, Bar-Ilan University  
**Submission deadline:** **22 December 2026, 23:59** (public `chN-<team-slug>` + `submission-v1` + demo link — see [docs/submission.md](docs/submission.md))  
**Closing:** week after deadline · Red Hat offices, Raanana  

Partners: **Red Hat** + **Nebius** · **Bar-Ilan Faculty of Computer Science** · Amplifiers: **UNIC**, **Bridge to Industry**, Bar-Ilan **Cyber Club**  
Teams: **3–6** · Mode: mostly remote after kickoff

## Share link (landing)

**GitHub Pages:** https://agentic-ai-security-biu-2026.github.io/hackathon-hub/

## Challenges (by difficulty)

**Your team chooses one or more** of these five challenges. Challenge#1 is Nebius CTF; Challenge#2–Challenge#5 are build tracks.

| # | Repo | Challenge | Diff |
|---|------|-----------|------|
| Challenge#1 | [`starter-ch1-office-manager`](https://github.com/agentic-ai-security-biu-2026/starter-ch1-office-manager) | Office Manager CTF (Nebius) | 1–2 |
| Challenge#2 | [`starter-ch2-credential-escape`](https://github.com/agentic-ai-security-biu-2026/starter-ch2-credential-escape) | Credential Escape Room | 3 |
| Challenge#3 | [`starter-ch3-need-to-know`](https://github.com/agentic-ai-security-biu-2026/starter-ch3-need-to-know) | Need-to-Know: Where Does Your Data Go? | 3–4 |
| Challenge#4 | [`starter-ch4-policy-compiler`](https://github.com/agentic-ai-security-biu-2026/starter-ch4-policy-compiler) | Policy Compiler | 3–4 |
| Challenge#5 | [`starter-ch5-seven-layers`](https://github.com/agentic-ai-security-biu-2026/starter-ch5-seven-layers) | Seven Layers Deep | 5 |

Each starter has `GUIDE.md`, `SCENARIO.md`, `TRACE.md` (or tests), and `SUBMIT.md` — start at the challenge **README**. Challenge#2/#4/#5 ship a sibling [`lab`](https://github.com/agentic-ai-security-biu-2026/lab) runtime. Challenge#3 Compose is still a placeholder until the playground lands before kickoff; Challenge#1 is Nebius-hosted docs. Organizer-only notes stay in gitignored `host-notes/` on the internal monorepo.


## Lab runtime (Challenge#2, #4, #5)

Shared OpenShell + MCP/tool gateway stub: [`lab`](https://github.com/agentic-ai-security-biu-2026/lab).

Clone **`lab` as a sibling** of your starter so `../lab` resolves (see the starter README quick start).

## Nebius Token Factory

Account setup + how to request a **promo code**: **[docs/nebius-token-factory-quickstart.md](docs/nebius-token-factory-quickstart.md)**  
(Slides + hub issue titled `request for Token Factory promo code - "Team Name"` with the team lead’s email — we email the promo code to the team lead.)

## Start here

1. [Code of Conduct](CODE_OF_CONDUCT.md)
2. [Invitation](docs/invitation-en.md)
3. Register (Form links when live)
4. **[Nebius Token Factory](docs/nebius-token-factory-quickstart.md)** — account setup + promo-code request (optional LLM for build tracks)
5. **Choose one or more challenges** → open that starter’s **README** → then `GUIDE.md`
6. Before the deadline: follow **[How to submit](docs/submission.md)** (private build OK → public `chN-<team-slug>` + demo link)
7. Questions / blockers: [New hub issue](https://github.com/agentic-ai-security-biu-2026/hackathon-hub/issues/new/choose) (`starter-bug`, `challenge-concept`, `infra`, `llm-nebius`, `grad-paper`)

Judging overview: [JUDGING.md](JUDGING.md) (RH transition weights for Challenge#2–#5; Challenge#1 is Nebius).

## License

**Apache-2.0** — see [LICENSING.md](LICENSING.md).
