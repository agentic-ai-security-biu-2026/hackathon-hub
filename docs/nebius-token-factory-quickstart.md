# Nebius Token Factory — account setup & promo code

Use Nebius Token Factory for optional LLM calls in Challenge#2–#5 (and Ch3 LLM mode). Never commit API keys.

## 1. Set up your account

Follow Nebius’s walkthrough (account creation and Token Factory setup):

**[Nebius Token Factory setup slides](https://docs.google.com/presentation/d/10in1Cff0looQIkXbNp2tWQ8TDnC1oBJa/preview?slide=id.p1)**

## 2. Request a promo code

Open a **hackathon-hub** issue so organizers can issue a team promo code.

1. Use this link: [New issue — Token Factory promo code](https://github.com/agentic-ai-security-biu-2026/hackathon-hub/issues/new?template=token-factory-promo.yml)  
   (or [choose a template](https://github.com/agentic-ai-security-biu-2026/hackathon-hub/issues/new/choose) → **Token Factory promo code**)
2. **Title must be:**  
   `request for Token Factory promo code - "Your Team Name"`  
   Example: `request for Token Factory promo code - "Red Agents"`
3. In the body, include the **team lead’s email** (required).
4. Add team slug / challenge(s) if you already know them.

We will **email the team lead** the promo code (using the address you provide). One request per team. Do not post keys or promo codes in public issue comments.

## 3. Configure your starter

After you have a key and base URL:

1. Copy the challenge `.env.example` → `.env` (never commit `.env`).
2. Set the vars your starter documents (typically `TF_API_KEY`, `TF_BASE_URL`, and sometimes `TF_MODEL`).
3. For Challenge#2/#4/#5, the shared [`lab`](https://github.com/agentic-ai-security-biu-2026/lab) MCP stub can hold the key outside the agent process.

## Notes

- Challenge#1 (Office Manager CTF) is Nebius-hosted — Token Factory promo codes are for the **build** tracks’ optional LLM use, not for CTF flags.
- Other TF / quota problems: hub issue template **Nebius Token Factory / LLM** (`llm-nebius`).

**Hub:** [hackathon-hub](https://github.com/agentic-ai-security-biu-2026/hackathon-hub)
