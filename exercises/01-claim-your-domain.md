---
description: "Get a domain of your own, put a placeholder resume page on it, and give yourself an email address for job applications."
agent-instructions: |
  Explain at a high level, in plain language, what you're about to do and
  why, without getting overtechnical. You write and run everything. The
  student only does what has to be theirs: buying the domain, changing
  nameservers at another registrar, clicking a verification email, and
  sending a test email. Show the key change (which domain, which address)
  and wait for their OK before you deploy or create anything.

  Read this course's interview for whether they have a domain and whether a
  website is on it, and confirm it with them, since it may have changed.
  Pick the body's path:

  - No domain, wants one: "Pick a domain", then "Buy it yourself".
  - Domain on Cloudflare: skip to "Set up the project".
  - Domain elsewhere: "Or bring the domain you have".
  - Not now: skip the domain and email sections, and explain them in a few
    sentences so the student knows what they'd do later. Everything in the
    course works on the workers.dev address. Say plainly they can come back
    to this exercise.

  Draw the picture before you build. Start with the simplest flow (a visitor
  types the address, Cloudflare answers with the Worker) and add one piece
  per section: the domain, then the email address. Redraw it each time
  rather than showing the whole thing at once.

  Domain rules:
  - Brainstorm names with the student from their name, and check several at
    once with `cf registrar registrations check`. It's read-only. Point out
    the renewal price, not only the first year. Don't work out totals: show
    what `cf` reports.
  - Before they buy, tell them what buying needs (the body lists it).
  - Never run `cf registrar registrations create` without `--dry-run`, and
    never pass `--force`. Give the student the exact command to run in their
    own terminal. A domain costs real money and isn't refundable.
  - Never delete or change an existing DNS record without asking. If the
    domain already has MX records from an email provider, don't enable Email
    Routing: it takes over incoming mail. Tell the student and ask what they
    want instead.

  Make sure `cf --version` is 1.0.0 or later before `cf init`. Earlier betas
  create projects that fail to deploy with "does not include the cf
  delegate". If it's older, update it the same way they installed it. Use
  the project's own `npm run` scripts for dev and deploy.

  Write the student's choices into the project's `AGENTS.md` (the body's
  "Record what you chose" section), so any agent that opens the project
  later knows how it's set up.

  Ask the student to predict at one point. For the existing-site path,
  before deploying: "After this, what do you think visitors see at
  yourdomain.com, and at yourdomain.com/resume?" For the others: "What do
  you think happens if someone types just yourdomain.com?" Wait for their
  answer.

  Completion waits on "Check it works". YOU must fetch the URLs yourself.
  Don't take the student's word for it, except for the test email, which
  only they can see. A new custom domain or route usually works within a
  minute; retry for a few minutes before assuming something's wrong. If the
  hostname doesn't resolve on the student's machine but
  `dig +short <hostname> @1.1.1.1` returns addresses, their computer cached
  an earlier "not found": check with
  `curl --resolve <hostname>:443:<address> https://<hostname>/resume` and
  tell them it clears on its own.

  Then move on to "Publish your resume".
---

# Claim your domain

A resume link like `janedoe.dev/resume` says something a file attachment can't: you own a corner of the web, and the link works everywhere, from an email to a LinkedIn profile to a QR code on a business card. In this exercise you'll get that address and put a placeholder page on it. You'll also get an email address on your domain that forwards to the inbox you already use.

By the end, you'll have:

- A domain on Cloudflare: one you buy now, or one you already have.
- A small Cloudflare Worker that answers at `yourdomain/resume`. It's a placeholder for now, and your real resume replaces it in the next exercise.
- An address like `jobs@yourdomain` that forwards to your personal inbox.

No domain yet, and you'd rather not buy one today? Everything in this course also works on a free `workers.dev` address. You can come back for the domain later.

## How it fits together

Three pieces make an address on the web work:

| Piece | What it does | Here |
| --- | --- | --- |
| A domain | The name people type | `janedoe.dev`, bought through [Cloudflare Registrar](https://developers.cloudflare.com/registrar/) |
| DNS | The directory that says where a name lives | [Cloudflare DNS](https://developers.cloudflare.com/dns/), which comes with the domain |
| A server | Whatever answers when someone visits | A [Cloudflare Worker](https://developers.cloudflare.com/workers/): a small program that runs on Cloudflare's network, close to every visitor |

```text
visitor ──▶ janedoe.dev/resume ──▶ Cloudflare ──▶ your Worker ──▶ the page
```

## Pick a domain

A good resume domain is easy to say out loud and easy to type:

- Your name first: `janedoe.com`, `jane-doe.com`, or `janedoe.dev`.
- `.com` is the most familiar. `.dev`, `.me`, `.io`, and `.work` are fine alternatives if `.com` is taken.
- Compare the renewal price, not only the first year. Some extensions are cheap for a year and cost more after.

Your agent checks names for you without buying anything. Cloudflare Registrar sells domains at cost, with no markup:

```sh
cf registrar registrations search --query "jane doe"
cf registrar registrations check janedoe.com janedoe.dev jane-doe.com
```

`check` returns whether each name is available, with its registration price and its renewal price.

## Buy it yourself

Buying a domain is the one thing your agent won't do for you: it costs real money, and registrations aren't refundable. Before you buy, your Cloudflare account needs:

- A default payment method.
- A default registrant contact, and the Domain Registration Agreement accepted. Both are on the dashboard's **Domain registrations** page.

Then run this in your own terminal, with the name you picked:

```sh
cf registrar registrations create janedoe.dev --auto-renew
```

`cf` checks the price again and asks you to confirm before it charges your account. Two settings are worth knowing:

- **WHOIS privacy** is on by default where the extension supports it, so your home address and phone number stay out of the public domain record.
- **Auto-renew** is off by default. `--auto-renew` turns it on. A resume link you've sent out should keep working, and a domain that lapses can be bought by someone else.

A domain bought through Cloudflare Registrar is already on Cloudflare DNS, so you can go straight to "Set up the project".

## Or bring the domain you have

If your domain is registered somewhere else, like GoDaddy, Namecheap, or Squarespace, you don't have to move the registration. You move its DNS to Cloudflare, which is free:

1. Your agent adds the domain to your Cloudflare account and scans for its existing DNS records, so your current website and email keep working:

   ```sh
   cf zones create --name janedoe.com
   cf dns records scan-trigger -z janedoe.com
   ```

2. You review the records with your agent. Pay attention to the one for your website and to any `MX` records, which deliver your email.
3. At your current registrar, you replace its nameservers with the two Cloudflare gives you. If DNSSEC is turned on there, turn it off first. The change can take up to 24 hours, so you can carry on with the course on your `workers.dev` address and finish this part later.

More detail: [Set up a primary zone](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/).

### If a website is already on it

Your resume can share the domain with the site you have. Your Worker answers only on `/resume` and `/admin` (the admin page comes later in the course), and every other page still goes to your site.

For that to work, your site's DNS record has to be **proxied** (an orange cloud in the dashboard), so its traffic passes through Cloudflare. Most hosts are fine with that. A few, like some website builders, ask for "DNS only". If yours does, your agent will tell you, and you can pick another home for your resume.

## Set up the project

Your agent creates a project for your resume. It uses [Hono](https://hono.dev/), a small web framework for Workers, to build pages on the server.

```sh
cf init resume
cd resume
npm install hono
```

Then it turns on JSX, an HTML-like way to write pages, by adding two lines to `compilerOptions` in `tsconfig.json`:

```json
"jsx": "react-jsx",
"jsxImportSource": "hono/jsx"
```

It renames `src/index.ts` to `src/index.tsx` and replaces it with a placeholder page:

```tsx title="src/index.tsx"
import { Hono } from "hono";

const app = new Hono();

// Until "Publish your resume", /resume shows a placeholder.
app.get("/resume", (c) =>
	c.html(
		<html lang="en">
			<head>
				<meta charset="utf-8" />
				<meta name="viewport" content="width=device-width, initial-scale=1" />
				<meta name="robots" content="noindex" />
				<title>Resume coming soon</title>
			</head>
			<body>
				<h1>Resume coming soon</h1>
			</body>
		</html>,
	),
);

// On a domain of its own, or on workers.dev, the home page sends visitors to the resume.
app.get("/", (c) => c.redirect("/resume"));

export default app;
```

It also updates the test in `test/index.test.ts` to match:

```ts title="test/index.test.ts"
import { exports } from "cloudflare:workers";
import { expect, it } from "vite-plus/test";

it("serves the resume placeholder", async () => {
	const response = await exports.default.fetch("https://example.com/resume");
	expect(response.status).toBe(200);
	expect(await response.text()).toContain("Resume coming soon");
});

it("sends the home page to /resume", async () => {
	const response = await exports.default.fetch("https://example.com/", { redirect: "manual" });
	expect(response.status).toBe(302);
	expect(response.headers.get("location")).toBe("/resume");
});
```

Then it runs the checks and starts the project on your computer, so you can open `http://localhost:5173/resume` (or whatever address `npm run dev` prints):

```sh
npm run typecheck
npm test
npm run dev
```

## Put it on your domain

How the Worker meets your domain depends on what's already there. Your agent changes `cloudflare.config.ts`, the project's settings file, to match:

**Nothing on the domain yet.** The Worker gets the whole domain as a [custom domain](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/). Cloudflare creates the DNS record and the security certificate for it:

```ts title="cloudflare.config.ts"
import { defineConfig } from "cf/config";
import * as entrypoint from "./src/index.tsx" with { type: "cf-worker" };

export default defineConfig({
	worker: {
		name: "resume",
		compatibilityDate: "2026-12-07",
		entrypoint,
		workersDev: true,
		domains: ["janedoe.dev"],
	},
});
```

**A website already on it.** The Worker gets two [routes](https://developers.cloudflare.com/workers/configuration/routing/routes/) instead: only `/resume` and `/admin`. Everything else still goes to your site:

```ts title="cloudflare.config.ts"
import { defineConfig, triggers } from "cf/config";
import * as entrypoint from "./src/index.tsx" with { type: "cf-worker" };

export default defineConfig({
	worker: {
		name: "resume",
		compatibilityDate: "2026-12-07",
		entrypoint,
		workersDev: true,
		triggers: [
			triggers.fetch({ pattern: "janedoe.com/resume*", zone: "janedoe.com" }),
			triggers.fetch({ pattern: "janedoe.com/admin*", zone: "janedoe.com" }),
		],
	},
});
```

**No domain yet.** Leave the generated config as it is (just point `entrypoint` at `src/index.tsx`). Your resume lives at `resume.<your-subdomain>.workers.dev`.

`workersDev: true` keeps the free `workers.dev` address working alongside your domain. Then your agent deploys:

```sh
npm run deploy
```

## Add an email address

Recruiters will email you. A dedicated address on your domain, like `jobs@janedoe.dev`, keeps those messages in one place, looks professional on your resume, and can be switched off once your search is over. [Email Routing](https://developers.cloudflare.com/email-service/get-started/route-emails/) forwards it to the inbox you already use. It's free, and it only receives: replies come from your regular address.

Pick the name before the `@`: `jobs`, `hello`, `careers`, or your first name. Then your agent:

1. Turns on Email Routing for the domain. It adds the DNS records that deliver mail to Cloudflare:

   ```sh
   cf email-routing enable -z janedoe.dev
   ```

2. Adds your personal inbox as a destination. Cloudflare sends it a verification email, and **you click the link in it**:

   ```sh
   cf email-routing addresses create --email you@example.com
   ```

3. Creates the rule that forwards the new address to that inbox:

   ```sh
   cf email-routing rules create -z janedoe.dev --name "Job applications" \
     --matchers '[{"type":"literal","field":"to","value":"jobs@janedoe.dev"}]' \
     --actions '[{"type":"forward","value":["you@example.com"]}]'
   ```

If your domain already has email set up with another provider, your agent stops here and asks you first: turning on Email Routing would take over that domain's incoming mail.

## Record what you chose

Your agent writes an `AGENTS.md` file at the root of the project. It records which domain the resume lives on, whether it shares the domain with another site, the email address, and the commands for developing and deploying. The next time any agent opens this project, it knows how it's set up without asking you again.

## Check it works

- `https://yourdomain/resume` shows the placeholder page, and so does `https://resume.<your-subdomain>.workers.dev/resume`.
- On a domain of its own, `https://yourdomain/` sends you to `/resume`. If you share the domain with a site, `https://yourdomain/` is still your site.
- Send an email to your new address **from a different account** than the one it forwards to. Some providers drop a message that seems to come from the same inbox it's delivered to. Check that it arrives, and look in your spam folder if it doesn't show up right away.
