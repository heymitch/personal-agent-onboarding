# Personal Agent Onboarding Page

This is the client-facing onboarding page for your personal agent business. After a
buyer pays, you send them here. On this one page they connect their apps (Gmail,
Slack, Notion, whatever they use) by clicking "Connect" and signing in. Each app they
connect gets wired to their personal agent automatically, so the first time they
message the agent, it already has access to their tools. No back-and-forth, no
copying API keys.

It is a small static web page plus three tiny serverless functions. It talks to
[Composio](https://composio.dev), which handles the actual app sign-ins (OAuth) for
you. You deploy it to Vercel and it just runs.

## What this is, in one picture

1. Buyer pays you (your own checkout, not part of this repo).
2. You open this page for them at a personal link: `/?user=<their id>` (more on that
   id below).
3. They pick their apps. Each "Connect" opens a Composio sign-in window tied to their
   id. They approve, the window closes.
4. The checklist on the page polls and ticks each app green as it goes live.
5. Their agent (provisioned separately) shares the same id, so it inherits every
   connection. First message = everything already connected.

## Prerequisites

You need free accounts for these. No coding experience required.

- **Composio account** (https://app.composio.dev) to get a Composio API key. This is
  the only secret the app needs.
- **Vercel account** (https://vercel.com) to host the page. Free tier is fine.
- **GitHub account** (https://github.com) to store this code (Vercel deploys from it).
- **Node.js 20+** installed on your computer (https://nodejs.org) so you can run the
  setup and the one check below before deploying.

## Setup and deploy

Run these in a terminal, in this folder.

```bash
# 1. Install the one dependency (Composio's SDK).
npm install

# 2. Make your env file from the template, then paste in your Composio key.
cp .env.example .env
#    Open .env and set COMPOSIO_API_KEY=... (your operator key from Composio).

# 3. Run the type check. This is the same gate Vercel runs on deploy.
#    If it passes with no output, you are good to deploy.
npm run typecheck

# 4. Deploy to Vercel. Install the CLI once if you do not have it: npm i -g vercel
vercel
```

The first `vercel` run asks a couple of questions (link to a project, pick the
folder) and gives you a live URL. After that, set your Composio key in Vercel too:
Vercel dashboard -> your project -> Settings -> Environment Variables -> add
`COMPOSIO_API_KEY`. Then run `vercel --prod` to ship the production URL.

Before you go live, open `index.html` and replace the placeholder ops email
(`ops@your-domain.com`, in Step 1) with the email address buyers should invite into
their Slack.

## The user-id linchpin (read this, it is the whole trick)

Everything hinges on one id. Each buyer gets a page link shaped like:

```
https://your-page.vercel.app/?user=<id>
```

where the id is derived from the buyer's email with this exact formula:

```
id = "wm-" + sha256(lowercased, trimmed email)   (first 24 hex characters)
```

That derivation lives in `lib/userid.ts` as `userIdForPurchase(email)`. Use it (or
the identical copy in your provisioning code) so you always produce the same id for
the same buyer.

Why it matters: the SAME id has to be passed to the agent's Composio tool-router
session when you provision the agent. The page binds the buyer's app connections to
`<id>`. The agent reads its tools from `<id>`. If the two ids do not match, the agent
will not see any of the connections the buyer just made, and the whole flow looks
broken. Match the ids and it just works. This is the single most important thing to
get right.

So the rule is: derive the id once from the buyer's email, put it in BOTH the page
URL (`/?user=<id>`) AND the agent's tool-router session (`--user <id>` or the
equivalent in your setup).

## What is stubbed (scaffold notes)

This is a working scaffold, not the final wired product. The live build session
connects these to your real provisioning backend. Until then, these parts are
placeholders:

- **Build-progress bar (Step 3):** the "Building your agent..." bar is a simulated
  animation on a timer. It does not reflect real provisioning. The real version polls
  your provisioning status and only flips to "live" when the agent is actually up.
- **White-labeling:** the Composio sign-in screens still say "Composio" by default.
  Branding them with your name is a setting in the Composio dashboard plus some UI
  polish, not done here.
- **Provisioning-status polling:** there is no endpoint yet that reports "agent N% built."
  Step 3 fakes it. Wiring it to real status is part of the live session.

The app-connection flow itself (pick app, OAuth, checklist ticks green) is real and
works against your Composio account.

## Files

- `index.html` -- the buyer-facing page: Slack invite step, app picker, tour. Vanilla
  HTML and JavaScript, no framework.
- `done.html` -- the "your agent is live" confirmation page.
- `api/toolkits.ts` -- serves the catalog of connectable apps.
- `api/connect-link.ts` -- mints a Composio Connect Link for one app and one buyer.
- `api/status.ts` -- reports which apps a buyer has connected (drives the checklist).
- `lib/composio.ts` -- the Composio calls behind those endpoints.
- `lib/userid.ts` -- the email-to-id derivation described above.

## Environment variables

The code reads exactly one variable. See `.env.example`.

- `COMPOSIO_API_KEY` -- your Composio operator API key.
