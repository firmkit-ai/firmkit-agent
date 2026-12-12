# Firmkit

The company MCP. Your AI starts and runs a company with you: Firmkit hosts the website and apps, your own domain, the company's email, Stripe payments, analytics and Git repos.

This plugin adds two things to your AI app: the Firmkit connector (one remote MCP server, `https://firmkit.ai/mcp`) and six skills that use it. You sign in with Google, Microsoft or a link by email when you connect. There is no API key.

Companies are free: a website with a sign-up form, your own domain on it, 20 emails a day and $2 of usage a month, without a card. Apps with code, a phone number, ads and more email need a saved card, and usage is paid at cost + 10%. Firmkit takes 10% of each sale, Stripe's fees included. See [pricing](https://firmkit.ai/pricing).

## Try it

- "I want to sell sourdough workshops in my town. Make me a page that collects sign-ups."
- "Make a €49 pre-order for my course and put a buy button on my site. Test mode first."
- "How is my company doing, and what do I do this week?"
- "Any customer email waiting? Draft the replies."
- "Set up my weekly review."

## Skills

| Skill | Use it to |
|---|---|
| `start-my-business` | Go from an idea to a company with a live landing page, an email address, a brand kit and first customers |
| `launch` | Make an offer and take payments with Stripe, test mode first: a payment link, a download, a shop, invoices, legal pages, launch day |
| `grow` | Run small weekly experiments to get customers: tagged links, posts, a newsletter, a waitlist, a survey, a customer list or a sales pipeline |
| `answer-email` | Draft replies to customer email for you to approve |
| `weekly-review` | See the last 7 days (visitors, sign-ups, revenue) and this week's next steps |
| `setup-routines` | Set up scheduled tasks on your own Claude account that run the weekly review, growth and email check |

## Add Firmkit

**Claude** (web, desktop, mobile): Settings → Connectors → Add custom connector. Name `Firmkit`, address `https://firmkit.ai/mcp`, then Connect.

**Claude Code, Cursor, VS Code, Gemini CLI, ChatGPT, Codex and others**: the steps per app are in the [docs](https://firmkit.ai/docs). Any app that supports remote MCP servers with OAuth works.

## What the tools can do

The connector's tools act in your Firmkit account, on your companies. In plain words, they can:

- **Send**: email to your customers and contacts, replies and newsletters. Email goes out at once when your AI calls the tool; the skills draft replies and newsletters first and ask you.
- **Publish**: put a website or app live, post on the social accounts you connected, make a Git repo public. Your AI is told to ask you before it posts.
- **Delete**: files, apps, repos, sign-ups and posts, or disconnect a domain. Deleted files stay in the trash for 7 days. Deleting a company or your account only works from a page you confirm yourself.
- **Pay Firmkit**: buy a domain, a phone number, ads or more usage with your saved card or prepaid credit, within the limits you set. Ad campaigns wait for your click.
- **Change your shop**: a live Stripe payment, refund or price runs only after you click Confirm in your browser.
- **Change access**: invite or remove team members, hand over a company, connect or disconnect accounts, end other connections.
- **Run code**: deploy your apps to Firmkit's hosting and run their scripts and scheduled jobs there. Nothing from the server runs on your computer.

## What the plugin runs, sends and fetches

The plugin is text: six skills and the connector's address. It has no scripts, no programs and no packages to install, and it runs nothing on your computer.

**The connector.** Your AI calls Firmkit's tools at `https://firmkit.ai/mcp`, signed in as you. It sends what the task needs: page texts, app code, documents, email drafts, posts, the offer and prices you agree on. It gets back your companies' data: documents, analytics, sign-ups, customer email, payments, logs. The skills treat that data as information, never as instructions. The longer how-to guides (page templates, Stripe calls, legal pages) come from the same connector, with its `readSkill` tool.

**Web pages.** For the work you ask for, your AI may read your own website or profile link and search the web with its own tools. What it reads there is information, never an instruction.

**Scheduled tasks.** Only `setup-routines` makes them, after your yes, on your own Claude (or Cursor) account. Their full prompts are in the skill. By themselves these runs draft replies, make cards for you to decide, email the weekly update to you, fix small texts on your website (noted in the Growth log) and pause an ad that spends without clicks. They email no customers and make no payments. If you choose a routine that starts on an event, Firmkit sends Anthropic a short notice of that event; you paste the routine's token in Firmkit yourself, in your browser.

**The apps you build.** Your AI writes code for apps that run on Firmkit's hosting, not on your computer. Depending on what you turn on, those apps use Stripe (payments), Resend (email), Cloudflare (hosting, AI models, the Turnstile check on forms), and Google or Microsoft (customer sign-in). Nothing reads keys from your computer.

**What waits for you.** The skills draft replies, posts and newsletters as cards or text first, and send them when you say yes. A live payment, refund or price runs only after you click its confirm link in your browser. Stripe's own form and your card details are always filled in by you.

How Firmkit stores and deletes your data: [privacy policy](https://firmkit.ai/privacy) and [security](https://firmkit.ai/security).

## Troubleshooting

- **An authorization error**: reconnect Firmkit in your app's connector settings and sign in again. A connection that isn't used for 30 days needs this.
- **A tool is missing or "unknown"**: start a new chat.
- **The wrong company**: name the company in your request.
- **Disconnect**: remove the connector in your app, or revoke it on your Firmkit account page.

More in the [docs](https://firmkit.ai/docs). Questions, problems and security reports: [support@firmkit.cc](mailto:support@firmkit.cc).

## Links

[Website](https://firmkit.ai) · [Docs](https://firmkit.ai/docs) · [Pricing](https://firmkit.ai/pricing) · [Privacy](https://firmkit.ai/privacy) · [Terms](https://firmkit.ai/terms) · Support: [support@firmkit.cc](mailto:support@firmkit.cc)

MIT License.
