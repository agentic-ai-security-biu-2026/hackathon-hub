# How to submit (Challenge#2–#5)

**Deadline:** 22 December 2026, **23:59** (event local / announced timezone).  
Challenge#1 (Office Manager CTF) follows **Nebius** rules — not this flow.

## 1. Build privately (recommended)

Work in a **private** fork or private repo so other teams cannot browse your solution early. Mentors may still be invited if you want help (see Code of Conduct).

You may keep the work private **until the deadline**. At the deadline it must become **public** under the event org (below). If it is still private after the deadline, it is **not** submitted.

We do **not** rely on a scheduled GitHub Action to flip visibility — flip manually (or ask organizers). A one-liner if you use `gh`:

```bash
gh repo edit <owner>/<repo> --visibility public --accept-visibility-change-consequences
```

## 2. Publish under the org

Create (or transfer) a repo on [`agentic-ai-security-biu-2026`](https://github.com/agentic-ai-security-biu-2026):

**Name:** `chN-<team-slug>`  
Examples: `ch2-byte-brigade`, `ch3-need-to-know-ninjas`, `ch5-seven-stacks`

| Part | Rule |
|------|------|
| `chN` | Challenge number **2–5** (lowercase) |
| `<team-slug>` | Short kebab-case team name (ASCII, no spaces) |

**One repo per challenge.** If you submit two challenges, use two repos (same team slug is fine).

## 3. README must include

At the top of `README.md`:

- Team name  
- Member names (+ GitHub usernames or emails)  
- Challenge number and title  
- **Demo link** (required — see below)  
- How to run (point at `GUIDE.md` / Compose)

Keep **Apache-2.0** `LICENSE`. No real secrets or PII.

## 4. Demo artifact (required)

Judging includes **Presentation / demo (20%)**. Provide **one** of:

- **Slides** (Google Slides / PDF), **or**  
- **Recorded walkthrough** (unlisted YouTube, Drive video, etc.)

**Length:** about **5 minutes** (hard ceiling ~7).  
**Must be shared:** put a working link in the repo README (and tick `SUBMIT.md`). Judges will not chase private links.

**Content beat:** problem → show the failure/leak → your defense → residual risk.

Live floor demos at kickoff are optional and do **not** replace this artifact.

## 5. Tag and checklist

```bash
git tag submission-v1
git push origin main --tags   # or your default branch
```

Complete that challenge’s [`SUBMIT.md`](../) checklist in your repo.

**Optional but helpful:** open a [hub issue](https://github.com/agentic-ai-security-biu-2026/hackathon-hub/issues/new/choose) titled `Submission: chN-<team-slug>` with the repo URL so mentors can find you quickly.

## 6. What judges look for

See [JUDGING.md](../JUDGING.md) and your challenge `GUIDE.md`. Cross-challenge places use difficulty weights (Challenge#2 ×1.00 … Challenge#5 ×1.75).
