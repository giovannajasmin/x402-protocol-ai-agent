# x402 Protocol

**An x402 AI agent is an AI agent that pays for the services it uses by itself, per request, in stablecoins:** when an API replies `402 Payment Required`, the agent checks the price against its budget, signs a USDC payment from its own wallet, and gets the data. No accounts, no API keys, no credit cards. This guide shows how x402 agents work, the real projects already doing it (like [milo](https://app.andmilo.com/?code=@trump), featured by the Solana Foundation), and how to build your own budget-aware agent step by step.

---

## Contents

1. [What is an x402 AI agent?](#what-is-an-x402-ai-agent)
2. [The 4 building blocks](#the-4-building-blocks)
3. [Real examples](#real-examples)
4. [Build your own: step by step](#build-your-own-step-by-step)
5. [Make it budget-aware](#make-it-budget-aware)
6. [Design patterns from real projects](#design-patterns-from-real-projects)
7. [Safety rules for paying agents](#safety-rules-for-paying-agents)
8. [x402 agents today: the honest numbers](#x402-agents-today-the-honest-numbers)
9. [FAQ](#faq)
10. [Resources](#resources)

---

## What is an x402 AI agent?

A normal AI agent stops when it hits a paywall: it can't sign up, enter a card or manage API keys. An **x402 agent** can pay:

```
Task → call API → 402 "costs $0.01" → within budget? → sign USDC payment → retry → data → continue task
```

That one ability unlocks any paid API, dataset or other agent at the moment it's needed. That's the core idea behind **agent-to-agent commerce**.

## The 4 building blocks

| Block | Role | Options |
|---|---|---|
| **1. Brain** | The LLM that plans the task | Any model. Hosted open models via [Novita AI](https://novita.ai/?ref=nge4ndi&utm_source=affiliate), or your own |
| **2. Wallet** | Holds the agent's USDC, signs payments | A dedicated Solana keypair. Create and fund it with [Phantom](https://phantom.com/r/kch123) |
| **3. Payment layer** | Handles 402 → pay → retry | [`@x402/fetch`](https://github.com/x402-foundation/x402), [pay.sh](https://pay.sh), `@x402/mcp` |
| **4. Guardrails** | Stops overspending | Spend caps, budgets, allow-lists, logs |

## Real examples

Projects already running x402 agents or services on Solana:

| Project | What it does with x402 | Role |
|---|---|---|
| [**milo**](https://app.andmilo.com/?code=@trump) | AI trading agent on Solana, featured on [solana.ai](https://solana.ai). Its API gives 2 free messages/min, then charges **0.25 USDC or 0.01 SOL** per extra message; Pro/Ultra AI tiers via x402 planned ([docs](https://docs.andmilo.com/x402)) | **Sells** to agents |
| [**pay.sh**](https://pay.sh) | Solana Foundation tool: agents search a catalog of paid APIs, see a quote, pay per call in stablecoins (built on x402 and MPP) | **Pays** for agents |
| [**ClawRouter**](https://github.com/BlockRunAI/ClawRouter) | Agent-native LLM router: every frontier model behind one wallet, paid with x402 micropayments | **Pays** for models |
| [**QuickNode x402-solana**](https://github.com/quiknode-labs/x402-solana) | Agents make Solana RPC calls paid per request: no account, no API key | **Sells** infra |
| [**Vybe x402 client**](https://github.com/vybenetwork/x402-client) | Pay-per-call USDC access to Solana market data | **Sells** data |
| [**agenti**](https://github.com/nirholas/agenti) | MCP server giving agents wallets, x402 payments and Solana tools | **Toolkit** |
| [**Wallet402**](https://github.com/fozagtx/Wallet402) | One Solana wallet per agent, spending limits enforced on-chain | **Guardrails** |

👉 Full walkthrough of the milo case: [x402 Real-World Case Study: milo](https://github.com/giovannajasmin/x402-case-study-milo).

## Build your own: step by step

We'll build an agent that pays an x402 API on Solana. You need **Node.js 20+**.

### Step 1: Create the agent wallet

1. In [Phantom](https://phantom.com/r/kch123), add a **new account** just for the agent.
2. Fund it with a small amount of USDC (devnet USDC is free from the [Circle faucet](https://faucet.circle.com/)).
3. Export its private key and put it in `.env` as `AGENT_PRIVATE_KEY`. Never commit it.

Details: [x402 Solana Wallet Guide](https://github.com/giovannajasmin/x402-solana-wallet-guide).

### Step 2: Install the official packages

```bash
npm install @x402/fetch @x402/svm @solana/kit @scure/base dotenv
```

### Step 3: Give the agent a wallet and a payment layer

```js
import "dotenv/config";
import { x402Client, wrapFetchWithPayment } from "@x402/fetch";
import { ExactSvmScheme } from "@x402/svm/exact/client";
import { createKeyPairSignerFromBytes } from "@solana/kit";
import { base58 } from "@scure/base";

const signer = await createKeyPairSignerFromBytes(base58.decode(process.env.AGENT_PRIVATE_KEY));

const client = new x402Client();
client.setSpendControls({ maxAmountPerPayment: "$0.10" }); // hard cap per payment
client.register("solana:*", new ExactSvmScheme(signer));

export const payFetch = wrapFetchWithPayment(fetch, client);
```

`payFetch` works like `fetch`, but when a server replies `402` it pays (within the cap) and retries automatically.

### Step 4: Point it at a paid service

You need an x402 API to buy from. Build one in minutes with [x402-ai-bot-solana](https://github.com/giovannajasmin/x402-ai-bot-solana) (an AI API with `/ask` at $0.01 and `/ask-pro` at $0.05), then:

```js
const res = await payFetch("http://localhost:4021/ask", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ prompt: "Summarize today's SOL market in 3 bullets" }),
});
console.log(await res.json());
```

Your agent just bought an AI answer from another agent. 🎉

### Step 5: Connect the brain

Expose `payFetch` to your LLM as a **tool** (e.g. `buy_from_api(url, body)`), so the model decides *when* to call a paid service while your code enforces *how much* it can spend. Any framework with tool calling works; the payment logic stays in your code, not in the prompt.

## Make it budget-aware

A cap per payment isn't enough: an agent should also respect a **total budget** and **decide whether a service is worth it**.

```js
const BUDGET_USD = 0.50;
let spentUsd = 0;

// 1. Read the free catalog first (many x402 services publish prices on a free route)
const catalog = await (await fetch("http://localhost:4021/")).json();
const price = parseFloat(catalog.routes["POST /ask"].price.replace("$", ""));

// 2. Decide: within budget? worth it for this task?
if (spentUsd + price > BUDGET_USD) {
  console.log("⛔ Budget reached, stopping.");
} else {
  const res = await payFetch("http://localhost:4021/ask", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ prompt: "..." }),
  });
  if (res.ok) {
    spentUsd += price;
    console.log(`✅ Paid $${price}, total spent $${spentUsd.toFixed(2)} of $${BUDGET_USD}`);
  }
}
```

At the end of each task, have the agent report: **what it bought, from whom, for how much, and why**. That spending log is what makes a paying agent trustworthy.

## Design patterns from real projects

| Pattern | Seen in | Why it matters |
|---|---|---|
| **Free tier + pay for overage** | milo | Agents try for free, pay only for heavy use |
| **Quote before paying** | pay.sh | The agent (or human) approves each price |
| **One wallet, many services** | ClawRouter | No API keys to manage per provider |
| **Quality tiers** | milo (Standard/Pro/Ultra planned) | Pay more for a stronger model only when needed |
| **On-chain spending limits** | Wallet402 | Limits that hold even if the agent's code is compromised |
| **Single-use payment proofs** | milo | A payment can't be replayed for free requests |
| **Publish prices on a free route** | x402-ai-bot-solana | Agents can plan budgets before paying |

## Safety rules for paying agents

- 💳 **Dedicated wallet, small balance:** treat the agent wallet like a prepaid card.
- 🧱 **Hard caps in code:** `maxAmountPerPayment` + a total budget per task/day.
- ✅ **Allow-list services:** only pay domains you trust.
- 🧾 **Log every payment:** amount, service, reason.
- 🧪 **Devnet first:** test the whole loop with free devnet USDC.
- 🙋 **Human in the loop for big spends:** like pay.sh's quotes, or a confirmation above a threshold.
- 🔐 **Never** put a private key or seed phrase in a prompt.

## x402 agents today: the honest numbers

x402 works, and the tooling is mature, but **organic agent spending is still small**. An independent on-chain analysis (Dec 2026, not independently verified) estimates genuine small agent-to-API payments at **~$280/day** across chains, with much of the volume coming from contests and incentives. Early builders are laying the rails before the traffic. See [the case study](https://github.com/giovannajasmin/x402-case-study-milo#x402-today-the-real-numbers) for the full numbers.

## FAQ

**What is an x402 AI agent?**
An AI agent that can pay for APIs and services by itself, per request, using the x402 protocol (HTTP `402 Payment Required`) and stablecoins like USDC.

**Does the agent need SOL?**
In the standard x402 flow on Solana, no: a facilitator pays the network fee and the agent only needs USDC. Some manual flows (like milo's current overage payments) have the client send the transaction itself, which needs a little SOL.

**How do I stop my agent from overspending?**
Combine a per-payment cap (`setSpendControls`), a total budget in code, a dedicated low-balance wallet and an allow-list of services.

**Can my agent pay milo?**
milo charges agents via x402 for extra API messages today (manual proof flow) and plans standard x402 tiers with SDKs. See [milo's x402 docs](https://docs.andmilo.com/x402).

**Which LLM should the agent use?**
Any model with tool calling. Hosted open models via [Novita AI](https://novita.ai/?ref=nge4ndi&utm_source=affiliate) keep costs low; if you want your own GPU, rent one by the hour on [Vast.ai](https://cloud.vast.ai/?ref_id=879548).

**Where do I run the agent 24/7?**
Any Node.js server, e.g. [DigitalOcean](https://m.do.co/c/1b1362e951db).

## Resources

- [Intro to x402 on Solana (official)](https://solana.com/docs/payments/agentic-payments/intro-to-x402)
- [x402 protocol and SDKs](https://github.com/x402-foundation/x402)
- [solana.ai](https://solana.ai): Solana Foundation's AI hub
- [x402 Real-World Case Study: milo](https://github.com/giovannajasmin/x402-case-study-milo)
- [x402 AI Bot on Solana](https://github.com/giovannajasmin/x402-ai-bot-solana): build a paid AI API for your agent to buy from
- [Solana AI Agent Stack](https://github.com/giovannajasmin/solana-ai-agent-stack): earn with x402, pay with pay.sh, trade with milo
- [Awesome x402 Solana](https://github.com/giovannajasmin/awesome-x402-solana)
- [x402 Solana Wallet Guide](https://github.com/giovannajasmin/x402-solana-wallet-guide)

---

### Disclaimer

Independent community guide, not affiliated with the x402 Foundation, Solana Foundation, milo or any project listed. Code snippets are examples based on the official x402 packages: test on devnet first. Not financial advice. Some links may reward the author at no extra cost to you.

⭐ **Star this guide** if it helped you build your first paying agent.
