# CloseBot GoHighLevel Tutorial: Connect the Sub-Account, Build a Booking Agent, and Budget for All Three Cost Layers (Full Plan Table + 5 Things That Break)

A CloseBot agent can be live on a GoHighLevel sub-account in under an hour if you copy the official walkthrough on a single scenario. A build you would actually point at paying leads takes longer: a third-party integration guide puts a full build at "several hours," which matches what happens once you add knowledge files, branching, a booking calendar and testing. Treat the one-hour figure as a demo build.

You need four things before you start: a GHL sub-account with an SMS-enabled number, a CloseBot account, an API key from at least one model provider, and edit access to the site where the chat widget goes. After launch you are paying three separate bills, not one. This CloseBot GoHighLevel tutorial walks the exact click path, then breaks down what the three cost layers actually add up to and where setups usually break.

> **Quick pick.** If you already run GoHighLevel and want one agent that qualifies and books on SMS and web chat, start on CloseBot's free plan: 100 AI replies a month, unlimited agent connections and unlimited source connections, including on the free tier. Paid Business plans start at $97/mo per CloseBot's September 2026 announcement. If all you need is an FAQ bot on a single location, HighLevel's built-in Conversation AI is already inside the account and cheaper to run. 👉 [Start free on CloseBot and connect your first sub-account](https://app.closebot.com/a?fpr=li87)

## What you need before you touch either dashboard

**A GoHighLevel sub-account with an SMS-enabled number.** The official build guide lists this as the first prerequisite, and the OAuth flow in step 1 asks you to pick a specific sub-account, not the agency as a whole.

**A CloseBot account.** A free tier exists with no credit card required according to third-party write-ups of the signup page. V2 is the current version in the help documentation, so any 2025 article describing V2 as "still in beta" is out of date.

**An API key from at least one LLM provider.** CloseBot's V2 help documentation states plainly that V2 requires your own API keys and that CloseBot does not cover AI provider token costs. Supported providers listed in the official material are OpenAI, Anthropic, DeepSeek, Grok and Gemini.

**Website edit access and a browser that allows pop-ups.** The GHL connection opens in a new window. Every third-party guide repeats the same warning: allow pop-ups first, or the OAuth screen never appears and the connection silently fails.

## CloseBot plans: what each tier actually includes

| Plan | Price | Included messages | What changes at this tier | Start |
| --- | --- | --- | --- | --- |
| Free | $0 | 100 AI replies/mo, then $0.08 per message | 1 seat, unlimited agents, unlimited source connections, unlimited uploads | [ Free plan](https://closebot.com/plans?fpr=li87) |
| Business | $97/mo, or $81/mo billed yearly | 500 messages included; ceiling can be raised to unlock bulk pricing; overage billed at 2x from your wallet | Seats and training uploads bundled in the September 2026 repackaging, advanced agent actions, templates, 24/7 human support | [ Business plan](https://closebot.com/plans?fpr=li87) |
| Agency | $0.012 per message, re-billable at your own markup | Wallet-funded; your client tops up their own wallet | White-label client portal, re-billing, 7-day agency trial | [ Agency plan](https://closebot.com/plans?fpr=li87) |
| Growth | Custom | Custom | HIPAA support, SLAs, quarterly audits, priority uptime | [ Request Growth pricing](https://closebot.com/plans?fpr=li87) |

CloseBot's own pages disagree on the entry price, and you should know that before you budget. A company post dated September 25, 2026 puts the Business plan at $97/mo, and the plans page shows $970/year, which works out to $81/mo with two months free. The same page's underlying markup still carries an older $64/mo "Core" price. Paid plans are month to month with a 7-day trial; one review flags that no refund policy is published, so use the trial as your evaluation window rather than planning to reverse a charge later.

There is one more billing detail buried in the plans page: one message equals one segment unless you use the Agent Node with its unlimited tool and instruction capacity, in which case you are billed token costs instead and a single message can consume several segments. A heavy, tool-stacked agent therefore costs more per message than the headline rate suggests.

## Step-by-step: the build, in the order that works

### 1. Connect HighLevel as a Source (CloseBot side)

Log in to CloseBot and open the **Sources** page. Click to add a new source, select **HighLevel Sub-Account** and click **Connect**. A pop-up OAuth window opens: choose the workspace or account you want to authorize, signing in first if you are not already. Switch to the permissions tab, scroll to the bottom and approve. Pick the sub-account you want to connect, come back to the CloseBot tab, click **Add Source**, and you land on the Sources list. Seeing the source listed is the confirmation that the connection worked.

Connecting a source is the hard sequence dependency in this whole build. Everything else has an order you can shuffle; this one does not. Every plan allows unlimited sources, so an agency on the free tier can attach every sub-account it manages.

### 2. Add your AI provider

Paste your key in the provider settings. If you want redundancy, a second provider can be added as fail-over, so a rate limit at OpenAI does not take the agent offline. A 2025 CloseBot blog post said free and Business accounts skip this step entirely, but the current V2 help documentation says the opposite. The help documentation is newer; confirm in your own dashboard before you buy, because the answer decides whether your real cost per conversation is one bill or two.

### 3. Build a persona

Go to **Agents › + New Persona**. The official example is "Sam, the Concierge," and its instruction block is worth reading as a template rather than a sample. It tells the model to never use the person's name, to avoid exclamation, and to *"Only answer questions that you know the answer to."* Then it defines an escalation ladder: mention frustration and the bot hands over support contact info, escalate further and it gives the support phone number, keep pushing and it hands over the owner's email.

That last part is the difference between an agent that annoys people and one that routes them. Write your own version before you write anything about your product.

A tutorial video from July 2025 also shows a typo-frequency slider from 0 to 100%, with the presenter recommending 0% for clinics and other settings where a typo reads as carelessness.

### 4. Build the job flow and filter the channels

Go to **Agents › + New Workflow**, choose **GoHighLevel** as the workflow type, attach your HighLevel source, and enable only the channels you want. The official example ticks **Live Chat** and **SMS** and nothing else. Choose **From Scratch**, then connect your persona to the flow.

Two constraints here. The workflow type cannot be changed after you create it, so a wrong selection means starting over. Tag filters can include or exclude contacts: a "response" tag can gate entry while a "handoff" tag blocks it, which is how you stop the bot from replying to threads a human has taken over.

The official example flow is a good model for branch design: first determine whether the person is an existing member or a new one, answer questions for members, collect first name and email from new ones, send a tour booking link whenever someone wants to visit, and send a day-pass purchase link when someone asks to buy one. Flows can be grouped into folders, which matters if you plan to reuse one build across client sub-accounts in the same niche.

Two tuning notes from the official guide: keep the short description short and specific, and set **Allow Skip** on any field you may already hold, so returning contacts are not asked their name a second time.

### 5. Load the knowledge library

Go to **Knowledge › + Add Files**. For your website, use **Web Crawl** with breadth 10 links and depth 2 levels, which the official guide calls plenty for most sites. Put dynamic facts in **Notes** rather than in uploaded documents: WiFi passwords, printer codes, the door code for the day-pass entrance. Notes are editable in place, so you stop deleting and re-uploading a PDF every time a password rotates.

Attach every item to the matching HighLevel source. Files that are uploaded but not attached to a source do nothing.

### 6. Add the booking action

Drag a **GoHighLevel Booking** action into the flow, give it a title and a short description such as "book a 60-minute tennis slot," then pick the calendar from the dropdown. If the calendar does not appear, switch to **use calendar ID** and copy the ID from the sub-account under **Calendars › Calendar settings**. Agencies running one flow for several clients should use the permanent calendar ID so the flow does not break when a calendar is recreated.

### 7. Publish and test

Click **Publish**. If no persona is attached, the "needs publishing" button throws an error rather than publishing, which is the most common first-time stumble. Then open the Test panel and hold a real conversation: ask a question that is in your knowledge base, one that is not, and one that should trigger a booking.

### 8. Put the chat widget on the site

CloseBot does not provide a chat window. In GoHighLevel, go to **Sites › + Chat Widget**, hit **Get Code**, and paste the snippet into your site builder. Until you do this, the live chat channel has nothing to talk through.

### 9. Turn SMS into a front-desk shortcut with a QR code

In GoHighLevel, go to **Sites › + QR Codes** and create a code that opens a text message to your number with text pre-filled, for example "I'm an existing member and need help." A member scans it, taps send, and the agent recognises the existing-member path immediately instead of starting a qualification script at someone standing in your lobby.

### 10. Add the housekeeping automation

A chat widget produces contacts who never share a phone number or email. The official guide recommends a HighLevel automation that deletes contacts older than 24 hours with neither field attached, which keeps your list and your billing clean.

## What it actually costs: three layers, not one

**Layer one, GoHighLevel.** A third-party compilation dated September 2026 lists Starter at $97/mo for one location, Unlimited at $297/mo with unlimited sub-accounts and a white-label desktop app, and SaaS Pro at $497/mo with SaaS Mode, rebilling and a branded mobile app. Email, SMS, calling and AI usage are billed on top.

**Layer two, CloseBot usage.** Free gives you 100 AI replies and then $0.08 each. Business includes 500 messages with a 2x overage rate drawn from a wallet. Agency is $0.012 per message and you set the markup you bill clients. Knowledge storage is billed by text volume only, and 1MB of text is roughly 1,000 pages, so this line stays small. For scale: an extra 1,000 messages costs $80 at the free-tier overage rate and $12 at the agency rate.

**Layer three, model tokens.** V2 requires your own provider keys, so every conversation also bills you at OpenAI, Anthropic or whichever provider you chose, at rates CloseBot does not control and does not publish. This is the layer that makes per-conversation cost hard to forecast, and the layer most tutorials skip.

That third layer is also where the documentation has been inconsistent. A 2025 CloseBot blog post said free and Business accounts did not need to enter a provider; the current V2 help documentation says V2 requires your own keys and that provider costs are not covered. A September 2026 third-party guide flags the same contradiction and advises confirming directly, since it changes your true cost per conversation. Get that answer in writing before you quote a client a monthly price. 👉 [Check the current plan prices and message allowances](https://closebot.com/plans?fpr=li87)

## Five things that break after launch

**Booking fails because of calendar data, not the bot.** Time zone mismatches and empty availability are the usual culprits. Open the reasoning or logs button on the flow to see exactly what data the agent had when it tried to book, then fix the calendar rather than rewriting the prompt.

**The OAuth connection drops.** Reviewers occasionally report connections that need reauthorising. If replies stop across every channel at once, check the Sources page before you debug the flow.

**Live chat cannot follow up.** Follow-ups can be scheduled on SMS, Facebook and email, with intervals like one hour and then two days. Live chat is excluded, so a visitor who abandons the widget is gone unless your GHL automation catches them.

**The free tier may cap your actions.** A July 2025 tutorial video notes that the free demo allowed only five actions in a flow. That came from a demo account, not an official pricing page, and it may have changed since. Design your first flow lean, and check the limit in your own account before you plan something elaborate.

**There is no voice channel.** CloseBot handles text: SMS, web chat, email and social messaging. It says it supports more than 40 languages, but if your leads call rather than type, this is not the layer that answers.

## CloseBot vs HighLevel's native Conversation AI

|  | Native Conversation AI | CloseBot |
| --- | --- | --- |
| Where it lives | Inside HighLevel | Separate platform, OAuth connection |
| Billing | Pay-per-use, or an AI Employee subscription (third-party listings put the entry tier around $50/mo per sub-account for 1,000 responses; HighLevel changes this often) | CloseBot usage-based pricing plus your own model token costs |
| How you build | Prompts and settings | Visual job flows with nodes and personas |
| Complex branching | Workable; practitioners report limits | Built for multi-branch conversations |
| Voice | Voice AI available | Text channels only |
| Setup effort | Lower | Higher, several hours for a full build |
| Best for | Simple FAQs, basic qualification, single-location businesses | Agencies running complex qualification and booking across many sub-accounts |

Third-party guides note that community discussions commonly cite short prompt limits, thin follow-up behaviour inside automations, and difficulty separating new leads from existing customers as reasons people add CloseBot on top. HighLevel ships AI updates often, so re-check the native toolset before you decide.

The rule that holds up: a single location answering FAQs and booking one calendar gets what it needs from the native tool. Multi-branch qualification, existing-customer routing, and one template deployed across a dozen client sub-accounts is where the extra platform earns its keep.

## FAQ

**Do I need my own OpenAI key?** The current V2 help documentation says yes, and that CloseBot does not cover provider costs. An older company blog post said free and Business accounts did not need one. Confirm in the dashboard before you buy.

**Can it connect to something other than GoHighLevel?** Yes. HubSpot, LeadConnector and custom CRMs are supported, and results write back as tags, custom field values and calendar appointments.

**Can it make phone calls?** No. Text only.

**Does it book straight into my GHL calendar?** Yes, through the GoHighLevel Booking action, and it can handle reschedules and cancellations in conversation.

**How many sub-accounts can I connect on the free plan?** Unlimited, per CloseBot's own build guide.

**How long does setup really take?** Under an hour for a single-scenario build following the official walkthrough; several hours for a full commercial build with knowledge, branching and testing.

## How to decide, and what to confirm first

Single location, FAQ plus one booking calendar, no complex routing: use HighLevel's native Conversation AI and skip the extra vendor. Several sub-accounts in one niche, qualification that branches on customer type, and a template you want to redeploy: build it in CloseBot and start on the free plan, which gives you 100 replies and unlimited source connections to test with. If you resell AI services, the Agency plan's $0.012 per message is re-billable at your own markup, which is the whole point of that tier.

Two things to confirm before you enter a card: whether your account requires your own provider keys (this decides whether your cost is one bill or two), and how your chosen plan meters messages, since a 500-message ceiling with 2x wallet overage behaves nothing like the free tier's $0.08 flat overage. Both answers change your cost per booked appointment, and neither is consistent across CloseBot's own pages right now.

👉 [Connect your first GoHighLevel sub-account on CloseBot's free plan](https://app.closebot.com/a?fpr=li87)
