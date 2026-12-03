# GoHighLevel Marketplace AI Chatbot: How Installs Work, What Free vs Paid Really Means, and Which Agent to Pick (CloseBot Plans Compared)

The AI chatbots in the GoHighLevel Marketplace don't share a price list. They're templates and apps published by creators, and every listing carries its own price, set by whoever built it. Some are free, some are paid, and refunds follow the Marketplace policies in the Developer Portal rather than the terms of your HighLevel subscription.

So the useful questions aren't "how much does a HighLevel AI chatbot cost." They're: what does clicking Install actually put into my sub-account, who bills me afterwards, and does it hold up in a real client account. This piece covers those, then explains where a dedicated platform like CloseBot fits when you're deploying across client accounts and re-billing.

> **Quick pick.** One sub-account and one job to automate: install a free or low-cost Marketplace template and use the embedded chat preview to judge it before paying anything. Several client accounts, white-label, and re-billing: CloseBot's Agency plan bills a flat **$0.012 per message** that you re-bill at your own markup, and it starts with a 7-day trial. 👉 [Start the CloseBot Agency trial](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87)

## CloseBot's three plans, side by side

CloseBot isn't sold as a one-time Marketplace template. It's a separate platform with a native HighLevel integration, billed by message volume. Here's the current full plan set.

| Plan | Built for | Message pricing | Billing | Start |
| --- | --- | --- | --- | --- |
| **Free** | Testing it out, or one small business with low volume | **100 messages/month** included, then **$0.08 per message** | Monthly, no commitment | [Create a free CloseBot account](https://app.closebot.com/a?fpr=li87) |
| **Business** | A single business running live lead conversations | **500-message monthly ceiling** included; raise the ceiling for a higher monthly fee; overage at **2× the per-message rate**, drawn from your wallet | Monthly | [See the Business plan](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Agencies selling done-for-you AI agents | **$0.012 per message**, flat, re-billable at whatever markup you set | Monthly, 7-day trial | [Start the Agency plan](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

A few things the table can't show.

The free plan is a working account, not a demo. 100 messages a month is enough to build an agent, wire it to a calendar, and watch it handle a handful of real conversations. Going over costs $0.08 a message, which is fine occasionally and a signal to move up if it happens every month.

Business plans put message costs inside the monthly price until you hit the ceiling. Past that, overage bills at double the per-message rate from your wallet. That doubling is the number to watch: a heavy month costs more per message than a quiet one, so pick a ceiling above your normal peak rather than at your average.

The Agency plan runs on wallets. Clients top up a wallet that pays you through your own Stripe account, your wallet pays CloseBot, and the markup you configure is your margin. CloseBot doesn't add a surcharge on AI provider tokens, and you can bill subaccounts on token markup, message markup, or both. Knowledge library storage bills on the actual text size of an upload, so a video is charged on its transcript only; 1MB of text is roughly 1,000 pages. The plans page also lists a white-label client portal, unlimited team seats, unlimited training uploads, re-billing of all costs, and 50+ extra templates on the agency side.

One limitation worth knowing before you plan an integration: CloseBot doesn't allow bring-your-own-key. It states this is a security compliance decision, so if your stack depends on plugging in your own OpenAI or Anthropic key, that isn't an option here.

Also, ignore the flat monthly figures floating around in third-party reviews. CloseBot's own documentation describes a message ceiling you raise by paying more each month, with wallet-based overage on top. Confirm the current monthly figure for the ceiling you actually need rather than trusting a headline price. 👉 [Check the current CloseBot plans and message ceilings](https://app.closebot.com/a?fpr=li87)

## What Install actually puts in your sub-account

A template isn't a prompt with a nice avatar. HighLevel packages the agent together with the assets it needs to function: workflows, calendars, custom fields and custom values, and the knowledge base if the creator chose to include it when publishing. That packaging is the whole reason a template can go live in an afternoon instead of a week of rebuilding.

The buyer path inside a sub-account:

1. Open **AI agents**, then **Conversation AI** or **Voice AI**.
2. Choose **Create Bot/Agent**, then **Prompt Based Bot**, then **Marketplace Templates**.
3. Open a card to see the avatar, use case, description, install count, and ratings.
4. For Conversation AI, chat with the agent in the embedded preview widget before you commit.
5. Hit **Install**, then review the packaged assets it wants to create.

Agency owners and admins also control which templates each sub-account can see and install, which matters if you don't want a client experimenting with a half-configured voice agent on their own.

One line in the listing description deserves a second read: anything marked do-not-rename. Buyers can edit every asset after install, but workflows reference fields, stages, and custom values by name. Rename a key identifier and those references break, usually silently, usually a week later.

## Free and paid templates: who sets the price

HighLevel's own FAQ answers the free-versus-paid question in two words: both exist. Pricing is set by the creator and displayed on the listing, and billing and refund questions route to the Marketplace policies in the Developer Portal.

That means the same search results can contain three completely different commercial models, and it's worth seeing them side by side:

- **Abigail** (Phenom Leads) is listed as free, white-label, and verified, with no reviews yet. It's positioned at service businesses such as dental clinics, spas, and law firms, handling FAQs, pricing answers from a knowledge base, calendar booking, and lead capture with instant notifications.
- **Asyntai** runs a tiered subscription: a free tier with 50 AI replies a month and one website, then 800 replies and two sites, 15,000 and three, and 50,000 and 20. Every install starts with a 14-day Pro trial and no credit card. It works by dropping a snippet into each funnel's head tracking code, and captured chats land as tagged contacts with the transcript attached as a note.
- Plenty of listings sit in between, priced per month, per account, or as a one-time template purchase.

None of those price logics tells you anything about the others. Judge each listing on what it bundles, how many accounts it covers, and whether the preview conversation actually handles your use case. The install count and rating on the card are the closest thing to a quality signal, and both are thin on newer listings.

## The test that decides whether to keep it

Installation is the easy part. HighLevel's own developer guidance includes a Go/No-Go checklist that works just as well for a buyer evaluating a template:

- The agent completes its core task unaided **three times in a row**.
- Recovery paths work: it re-asks when it doesn't understand, escalates when asked, and hands off to a human cleanly.
- Workflows, calendars, and custom fields update correctly after each conversation.
- Failures produce clear feedback and a safe fallback rather than a dead end.

Then run the edge cases that break real deployments: a calendar with no available slots, an invalid email address, a question that needs three turns of clarification, and rate limits during a burst. Before going live on Conversation AI, update the training material, define goals and actions, and run **Test & Train**.

## Voice AI has no preview call yet

This is the gap most roundups skip. Conversation AI templates can be test-driven inside the Marketplace card through an embedded chat widget. Voice AI templates can't. Pre-install test calling is listed as planned, not available.

So a voice agent has to be installed before you can hear it. Budget for that: after install you set the language and voice, connect a phone number to activate it, and put a safe-hours schedule in place before routing live calls. Testing means calling from several devices and reviewing call history, including transcript, audio, and summary, then adjusting prompts and confirming transfers and bookings actually fire. If you're evaluating voice agents for a client, plan the install as part of the trial rather than treating it as a preview step.

## Adding WhatsApp or another custom channel

Conversation AI can reply through supported apps installed from the Marketplace, not just HighLevel's built-in SMS, Instagram, TikTok, Live Chat, and Chat Widget. Two conditions apply, and both trip people up.

First, **Conversations AI Channel Management** has to be switched on under Settings > Labs. With that Labs feature off, the custom channel options simply don't appear on the bot's Deploy tab.

Second, the app must explicitly support **Conversation Provider**. Not every Marketplace app does, and nothing in the listing makes this obvious unless you look for it.

Setup runs through the bot's **Deploy** tab: choose **Add channels from marketplace**, pick the app from the **Installed providers** dropdown, optionally add contact tag rules (has tags, doesn't have tags, combined with AND or OR), then **Add channel** and **Save**. Replies go back out through the same app the customer used, and the bot only answers contacts that match your tag rules.

What changed recently: custom messaging apps used to hang off the SMS or Email toggles, so you couldn't control them individually. Each supported app now gets its own card on the Deploy tab with its own on/off switch, and apps that were already active appear there automatically with their existing settings intact.

## Updates, duplicates, and moving agents between accounts

Marketplace apps that include AI agent templates now show an **Update available** tag when the creator ships a new version. Open the app, review what changed, and click Update. HighLevel's framing is that this lets buyers adopt template improvements through versioned updates instead of relying on direct live edits, which is the safer arrangement for anything running client conversations.

The **Installed Agents** tab, available in both agency and sub-account context, is where you manage what you've bought: deploy an agent to another sub-account, duplicate it, update it, or uninstall it. For Voice AI, removing the assigned phone number disables the agent while keeping the configuration dormant, which is a cleaner pause than deleting the build.

That redeploy capability is the strongest argument for templates over rebuilding per client. The weakest argument is assuming the redeployed copy needs no review. It does, because the second sub-account has different calendars, different pipelines, and different field names.

## Template or platform: how to choose

A Marketplace template is a packaged agent you buy once and adapt. CloseBot is a platform you subscribe to, with per-message billing, a white-label portal, and re-billing built in. They solve different problems.

Go with a Marketplace template when you have one or two sub-accounts, a defined job like lead qualification or booking, and no intention of reselling the agent as a service. Pick the listing with a working chat preview, run the three-in-a-row test, and keep the do-not-rename list handy.

Go with CloseBot when the agent is the product. The Agency plan's economics only make sense if you're billing clients: $0.012 per message billed to you, your markup billed to them, wallets handling both directions. A single business running its own conversations is better served by the Free or Business plan, and the Free plan's 100 messages will tell you within a week whether the conversation design is worth scaling.

If you mainly need website chat rather than SMS and voice, a lighter Marketplace app with a free tier covers that without a subscription. If you need an agent answering inbound calls, check whether the voice template you're eyeing has any pre-install testing at all, because most don't yet.

## Two things to confirm before you pay

**Who bills you, and under which policy.** A Marketplace template purchase is governed by the creator's listing and the Developer Portal's Marketplace policies. A CloseBot subscription is governed by CloseBot. Mixing those up is how people end up asking HighLevel for a refund on something HighLevel didn't sell.

**What happens at your volume.** Templates are typically one-time; platforms are metered. Run your expected monthly conversation count against the pricing before you commit, and for CloseBot specifically, confirm the monthly ceiling that matches your peak rather than your average, since overage bills at double the per-message rate.

If you're deploying across client accounts and want the re-billing and white-label layer handled for you, 👉 [start on the CloseBot plan that matches your client count](https://app.closebot.com/a?fpr=li87) and use the trial week to run the three-in-a-row test on your own calendar and pipeline setup.
