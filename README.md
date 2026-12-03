# GoHighLevel Conversation AI review: what it really costs, are the $50 and $97 add-ons worth it, and what happens when you hit the cap? (real total costs, hidden limits, per-message alternative)

Conversation AI has three price tags, and none of them is the amount you actually pay. Pay-per-use bills by token with no monthly fee. AI Employee Growth is **$50 a month per sub-account** and includes 1,000 replies. AI Employee Unlimited is **$97 a month per sub-account** and removes the reply cap, subject to fair use. Every one of those sits on top of a $97, $297 or $497 platform subscription, so a single-location business on the cheapest plan is at **$147 a month before the first text message goes out**.

Below is the arithmetic behind that number, the account setting that decides whether your bill stops at the limit or keeps climbing, and where a per-message tool fits if you would rather not model token costs.

> **Quick read:** under roughly 2,000 AI replies a month, pay-per-use usually beats both add-ons. The $97 tier earns its keep past a few thousand replies, and it is still capped by fair use. If you want a flat per-message price layered on top of GoHighLevel instead, CloseBot starts free at 100 messages a month and bills per message segment after that. 👉 [See CloseBot's current plans and per-message pricing](https://app.closebot.com/a?fpr=li87)

## What Conversation AI does, in one screen

It is the messaging bot inside GoHighLevel. It answers inbound messages, qualifies leads, pulls answers from a knowledge base you feed it, books into a connected calendar, and hands the thread to a person when it runs out of road. Setup lives under AI Agents → Conversation AI, with fields for bot settings, training, brand voice, goals and additional instructions, plus agent logs so you can read back what it actually said.

Supported channels are SMS, website chat, Facebook Messenger, Instagram DMs and WhatsApp, all landing in one inbox. One review also lists email; HighLevel's help documentation and the other write-ups I checked list the five above. Don't buy on the assumption that email is covered.

Three response modes decide how much rope the bot gets: Off, Suggestive (it drafts, a human approves and sends) and Autopilot (it sends on its own). Most of the complaints about bad AI replies trace back to running Autopilot on a thin prompt.

## Three ways to pay, and what each one includes

| Billing mode | Price | What's included | When you exceed it |
| --- | --- | --- | --- |
| Pay-per-use | No monthly fee, billed per token | Nothing bundled | Input tokens $0.25–$2.00 per million, output tokens $1.60–$10.00 per million |
| AI Employee Growth | **$50/month per sub-account (location)** | 1,000 Conversation AI responses, 100 Voice AI minutes | Extra usage at pay-per-use token rates |
| AI Employee Unlimited | **$97/month per sub-account (location)** | Conversation AI with no message cap, subject to fair use | Fair-use throttling rather than a bill |

Token billing works the way you would expect once you see the inputs. The customer's message, the conversation history, your instructions, contact details and whatever the bot pulls from the knowledge base all count as input tokens, every single turn. The reply is output tokens. Long prompts and fat knowledge bases raise the input side on every message, which is why two businesses on pay-per-use with similar volumes can land on very different bills.

You will see **$0.02 to $0.05 per AI message** quoted in reviews, including on GoHighLevel affiliate sites. HighLevel's own pricing article does not publish a per-message rate. Those figures are third-party conversions from token costs, and they move with the model behind the bot.

## The bill that isn't on the pricing page

The $50 or $97 is the smallest line item for a lot of accounts.

**Platform fee first.** $97, $297 or $497 a month, depending on the tier. The AI add-on never replaces it.

**Usage charges, on every plan.** SMS is billed per segment, and a segment is 160 characters, so a long link or a two-part reminder becomes two charges. Email runs about **$0.675 per 1,000 sends**.

**Voice is now separate.** Since 20 May 2026, Voice AI bills as $0.045 per minute for the engine, $0.015 to $0.170 per minute for the voice, plus model tokens and the phone minutes themselves. Growth includes 100 voice minutes. Third-party estimates put an all-in five-minute call at roughly $0.65 to $1.30.

**Agency math.** Ten client sub-accounts on Growth is **$500 a month on top of your platform fees**, before a single SMS or voice minute. That is the number to run past your retainer model before you promise AI reception to anyone.

**Light usage is genuinely cheap.** A business handling about 500 inbound messages a month lands near $10 to $25 on pay-per-use, according to third-party calculations. At that volume the $97 tier is a straight loss.

Where is the crossover? Third-party estimates cluster between **2,000 and 3,500 AI messages a month**, and they disagree with each other, so treat it as a band rather than a threshold. One estimate notes that 1,000 replies cost only $20 to $30 on pay-per-use, which means the $50 Growth tier is really being bought for the bundled voice minutes and the rest of the AI Employee bundle, not for the messages.

## The limits that decide whether your bill stops

This is the part that costs people money, and it is buried in help documentation rather than the pricing page.

**There is no spending cap by default.** Every sub-account starts on "Keep AI running, just notify." The AI keeps replying after it passes the limit and you get an alert. Overage is billed at pay-per-use rates. The alternative setting is "Block AI at the limit," which pauses the bot until you raise the limit or the next calendar month starts.

**The ceilings are $1,000 per sub-account per month and $500 per user per month.** Limits exist at agency, sub-account and user level, and a sub-account setting overrides the agency default. Agency admins can watch AI spend, token usage and pay-per-use charges in the agency-level AI Suite.

**"Unlimited" is not unlimited.** The $97 tier is subject to fair use, and the terms allow throttling, restrictions, an upgrade request or termination of access for what HighLevel considers excessive use.

**Three smaller ones worth knowing before you build:**

- The bot **cannot take payment during booking**. Deposits have to sit on the booking page or arrive as a later link.
- Uploaded files are read as text only. **Images inside a PDF or Word file are ignored**, so a price list saved as a screenshot teaches the bot nothing.
- A2P 10DLC SMS registration does not necessarily travel with a phone number. HighLevel's own migration guide says "Do not assume it does."

## Two businesses, same $97, different results

The bot's output is a function of the prompt and the knowledge base, not the subscription tier. The prompt checklist that shows up repeatedly in practitioner write-ups comes down to four things people leave out:

1. **What you don't offer.** A line saying "we do not do orthodontics, implants or oral surgery, and here is what to say instead" prevents the bot from agreeing to work you can't deliver. It is the single most useful sentence in the whole prompt.
2. **Handoff rules with a trigger.** Not "escalate when needed," but "if the contact asks about pricing above $500, insurance, or mentions a complaint, send this exact line, stop replying and notify the team."
3. **10 to 15 FAQ pairs.** Each one removes a category of bad answer.
4. **The booking link**, written out, with instructions on when to send it.

Two more habits that separate working setups from expensive ones: don't point the crawler at your whole website as the main knowledge source, because it drags in navigation, footers and blog posts, and keep the prompt under about 500 words. Then run Suggestive mode for the first two weeks, correct the drafts, and only then consider Autopilot. For B2B lead conversations, several practitioners recommend staying in Suggestive permanently.

## What independent reviews actually say

The recurring criticism is nuance. One review notes that the bot handles straightforward questions well but struggles when a customer asks a multi-part question, uses industry jargon or phrases something unusually, and that context drifts in long threads.

A December 2025 independent roundup described the product as "promising but not ready for prime time" and called it the least defined part of the AI Employee bundle. That assessment is now a year old and the product has changed since, so weigh it as history rather than a current verdict.

Worth disclosing on the reviewers' side: at least two of the write-ups ranking for this topic state plainly that they have not used the product and worked from official documentation, and several of the rest sell competing tools or earn affiliate commission on GoHighLevel itself. Read the pricing sections closely and the verdicts loosely.

## CloseBot, for people who want a per-message price

CloseBot is the other way to put an AI agent on a GoHighLevel account. It integrates natively with HighLevel and HubSpot, and it bills per message segment instead of per token, which makes forecasting a lot easier when you're quoting a client.

The catch is that CloseBot V2 requires **your own OpenAI or Anthropic API key**. Token costs go to the model provider, not to CloseBot, so the per-message fee is not your whole cost. Knowledge library storage is billed on text volume, where 1MB of text is roughly 1,000 pages. If you unlock unlimited prompt size on an Agent Node, that node switches to token billing.

| Plan | Who it fits | Messages included | Per-message cost and overage | Get started |
| --- | --- | --- | --- | --- |
| Free | Small business, low volume, testing | 100 per month | $0.08 per message above 100 | [Start on the free plan](https://app.closebot.com/a?fpr=li87) |
| Business | A single business running its own agent | 500 at the base ceiling, raisable for bulk pricing | Included up to the ceiling, then a 2× overage rate drawn from your wallet | [Compare Business plan ceilings](https://app.closebot.com/a?fpr=li87) |
| Agency | Agencies reselling AI agents to clients | Set by your plan | $0.006 per message in CloseBot's docs, $0.012 on its plans page, so confirm in-account before quoting | [Start the 7-day Agency trial](https://app.closebot.com/a?fpr=li87) |

The Agency tier is the one with the actual business model attached: you set your own markup, clients top up a wallet that pays your Stripe account, and the plan adds white-label client portal and cost re-billing. CloseBot says 1,000+ agencies use it, which is a vendor figure. Reviewers on G2 mention fast setup and built-in spam and aggression detection; those are user comments, not tested findings.

Where it makes sense: you already run on GoHighLevel, you want a predictable per-message number, and you are comfortable managing an API key. Where it doesn't: you want one vendor to invoice you for everything, or you need the model costs bundled into a single line.

## How the standalone options compare

| Option | Entry price | Model |
| --- | --- | --- |
| GoHighLevel Conversation AI | Token billing, or $50 / $97 per sub-account | Inside the CRM, calendar and pipeline |
| CloseBot | Free to 100 messages, then per segment | Inside GoHighLevel or HubSpot, your own API key |
| Intercom Fin | From $0.99 per Fin outcome | Standalone, no seats required |
| ManyChat Pro | From $29/month | Standalone, 2,500 contacts, then priced by contact count |

Intercom and ManyChat are good at what they do and neither is a CRM with a calendar and a phone system behind it. If your business already runs on another CRM, a standalone bot is the smaller change. If you are still choosing a platform, the bot is one of the stronger reasons to pick GoHighLevel, and the billing detail above is the part to get right.

## Questions people actually ask before buying

**Does it reply on its own?** Only in Autopilot. In Suggestive it drafts and waits for a human, and you can switch it off per channel.

**Can it book appointments?** Yes, once booking goals and calendar settings are configured. It checks availability, offers slots, books, reschedules and cancels. It cannot collect payment mid-booking, and multi-calendar routing needs a prompt-driven bot.

**Does Instagram work?** Yes, Instagram DMs are a supported channel. Meta's 24-hour messaging window applies, so long follow-ups usually need to move to SMS.

**Is 1,000 responses enough?** For most single-location service businesses, yes, and the $50 tier also carries 100 voice minutes and the rest of the AI Employee bundle. If you only need chat replies and you're under 1,000 a month, pay-per-use is cheaper.

**Is unlimited really unlimited?** No. It is uncapped in the ordinary sense and subject to fair use, with throttling available to the vendor.

**Does it work for an agency with ten clients?** It works, and the AI line alone is $500 a month on Growth. Price that into your retainers before you sell the service.

## Which one to buy

- **Under about 2,000 AI replies a month:** stay on pay-per-use. Set the limit behaviour to "Block AI at the limit" so a runaway prompt can't run up a bill, and watch the agent logs for the first two weeks.
- **Past a few thousand replies, or you want the voice minutes:** Growth at $50, then Unlimited at $97 only once you're consistently past the 2,000 to 3,500 band. Check what the bundle includes before assuming the messages justify it.
- **Running SMS and web chat with paid traffic behind them:** you will likely cross the band within a few months, so budget for the add-on from the start rather than discovering it in month three.
- **B2B lead conversations:** keep it in Suggestive. The cost of a wrong reply to a $20,000 deal dwarfs the subscription.
- **Agency with several client accounts:** compare a per-message tool against $50 per client before you commit. On ten sub-accounts that's a $500 monthly decision. 👉 [Check CloseBot's per-message plans here](https://app.closebot.com/a?fpr=li87)

Two things to confirm inside your own account before you pay: the live price of the tier you're choosing, because HighLevel tells customers to verify in-app pricing rather than quote from a blog, and the spending-limit behaviour on each sub-account, because the default keeps the AI running and bills you for it.
