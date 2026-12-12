# Judging

**Kickoff:** 13 Dec 2026 · **Deadline:** 22 Dec 2026, 23:59 · Tag: `submission-v1`

**Full judge / reviewer guide (organizers):** [Google Doc](https://docs.google.com/document/d/1ikC-JCHaLiAUvR9wixdYixuBS0hSdDxLjK5PMS-X1ms/edit) · also `host-notes/JUDGE-REVIEWER-GUIDE.md` on the internal GitLab monorepo.

## Tracks

- **B.Sc. main build** — choose **one or more** of Challenge#2–#5 (each submission scored on its own challenge)  
- **Challenge#1 Office Manager CTF** — **Nebius-owned**; separate scoreboard / badge (not in RH transition matrix)  
- **Grad / paper** — separate academic rubric; Challenge#4 is the strongest natural fit  

## Event-wide dimensions (Challenge#2–#5)

| Dimension | Weight | Notes |
|-----------|--------|-------|
| Security effectiveness | 50% | Threat model, controls that bind, residual risk |
| Code quality & minimalism | 20% | Clear diffs, license, no secrets |
| Presentation / demo | 20% | Reproducible from README / TRACE |
| Creativity | 10% | Novel attack or defense |

**Challenge-specific guidance:** each starter’s **`GUIDE.md`**. Reviewer-only tips: each starter’s `host-notes/REVIEWER.md` (internal GitLab).

## Challenge notes

| # | Name | Scoring note |
|---|------|----------------|
| Challenge#1 | Office Manager CTF | Nebius only — not folded into RH overall places unless announced |
| Challenge#2 | Credential Escape | Prefer measurable blast-radius reduction |
| Challenge#3 | Need-to-Know: Where Does Your Data Go? | Prefer `grade` evidence; controls that hold when an agent misbehaves; honest limits |
| Challenge#4 | Policy Compiler | Prefer NL→enforce + audit/test (allow and deny) |
| Challenge#5 | Seven Layers Deep | Prefer layers that still work when others are disabled |

## Cross-challenge transition matrix (RH overall places)

`Final = RawScore_out_of_100 × W_d` · Challenge#2 is baseline **1.00** · Challenge#5 is **1.75×**.

| Challenge | Diff | W_d |
|-----------|------|-----|
| Challenge#2 Credential Escape | 3 | 1.00 |
| Challenge#3 Need-to-Know | 3–4 | 1.25 |
| Challenge#4 Policy Compiler | 3–4 | 1.40 |
| Challenge#5 Seven Layers | 5 | 1.75 |

## Submission

Canonical steps: **[docs/submission.md](docs/submission.md)**.

- Build privately if you want; by the deadline publish **`chN-<team-slug>`** under `agentic-ai-security-biu-2026` as **public**  
- Tag `submission-v1`  
- README: team roster + **demo link** (slides **or** ≤5–7 min recording)  
- Apache-2.0 (see [LICENSING.md](LICENSING.md))  

**Presentation / demo (20%):** judges score the shared slides or recording plus reproducibility from TRACE — not a live chase.

## Ask mentors

[Open a hub issue](https://github.com/agentic-ai-security-biu-2026/hackathon-hub/issues/new/choose) — labels `starter-bug`, `challenge-concept`, `infra`, `llm-nebius`, `grad-paper`.
