---
description: "Give your resume a home on a domain you own, with an email address there for job applications."
agent-instructions: |
  Teach, don't just report. The student builds with AI tools but may never
  have touched DNS, domains, or servers. Before each change, talk them
  through it in this order, in plain conversational sentences:

  1. What you're about to set up, in one sentence. "First, we're going to
     point your domain at your resume."
  2. The idea behind it, the first time it comes up, in a sentence or two
     with an everyday comparison. "DNS is the internet's address book: when
     someone types janedoe.com, DNS tells their browser where to find it."
  3. What this specific change does, in those same plain words. "This adds
     one entry so that janedoe.com/resume goes to your resume, and every
     other page keeps going to your site."
  4. Then ask for their OK, and wait for it.

  Leave record types, IP addresses, file names, and setting names out of
  what you say unless the student asks. Offer them instead ("want the
  technical details?"). Don't send a change list like "DNS: add AAAA
  janedoe.com -> 100::, proxied". Say "Cloudflare needs to know your
  resume lives on this domain, so I'll add an entry to its address book
  for it." You write and run everything. The student only does what has to
  be theirs: picking the domain and the name before the `@`, setting up
  payment and registrant details in the dashboard, buying the domain,
  turning off DNSSEC and changing nameservers at another registrar,
  clicking a verification email, and sending a test email.

  Do name the Cloudflare product when it first comes up, in plain words
  ("Cloudflare Registrar, where you buy domains", "a Cloudflare Worker, a
  small program that runs on Cloudflare's network", "Email Routing"):
  learning Cloudflare is part of the course.

  Stay on the course. Mention a problem outside it (an error on their
  existing site, say) once, with whether this course caused it, and: "When
  you're done with this Dev School course, ask your agent to look into
  this." Don't offer to investigate now, unless it blocks this exercise.

  Read this course's interview for whether they have a domain and whether a
  website is on it, and confirm it with them, since it may have changed.
  Pick the body's path:

  - No domain, wants one: "Pick a domain", then "Buy it yourself".
  - Bought one in "Publish a website": skip picking and buying (say so in
    a sentence), go to "Set up the project", and in "Put it on your
    domain" treat their site as the website already on the domain. Their
    site is likely a Worker's custom domain: use routes on that hostname
    (see below), and never deploy a custom domain onto it.
  - Domain on Cloudflare: skip to "Set up the project".
  - Domain elsewhere: "Or bring the domain you have".
  - Not now: skip the domain and email sections, and explain them in a few
    sentences so the student knows what they'd do later. Everything in the
    course except the email address works on the workers.dev address. Say
    plainly they can come back to this exercise.

  Domain elsewhere: after `scan-trigger`, read the results with
  `cf dns records scan-list -z <domain>` and go through them with the
  student, comparing against the records at their current DNS provider
  (website, `MX`, `TXT`). Accept the right ones with
  `cf dns records scan-review -z <domain> --accepts '<JSON list>'` (reject
  the rest with `--rejects`): the scan alone adds nothing,
  and a missing record takes their website or email down when the
  nameservers change. While the zone is still pending (up to 24 hours),
  custom domains, routes, and Email Routing can't work on it: deploy with
  `workersDev` only, check the workers.dev address, note in `AGENTS.md`
  that the domain and email are still to do, and let the student choose
  between waiting and carrying on with the course on workers.dev, as for
  "Not now". Come back to the domain checks once the zone is active.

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
  - Never delete or change an existing DNS record without asking.

  Pick where the resume lives from the domain's DNS records
  (`cf dns records list -z <domain>`), and explain the choice in plain words:

  - Nothing on the domain: a custom domain on the root (`janedoe.dev`).
  - A site on the root, and its record proxied: routes on the root
    (`janedoe.com/resume*`, `janedoe.com/admin*`).
  - A site only on `www`, nothing on the root: routes on `www`
    (`www.janedoe.com/resume*`, `www.janedoe.com/admin*`), if the `www`
    record is proxied. Don't add a placeholder record to the root just to
    make routes work there: when a Worker is the only thing on a hostname,
    Cloudflare recommends a custom domain instead.
  - The site's record is DNS only (not proxied): ask whether their host
    allows proxying. If it doesn't, or they're not sure, use a custom domain
    on a subdomain such as `resume.janedoe.com` instead.
  - Routes take over the paths they match. Before choosing routes, fetch
    `/resume`, `/resume.pdf`, and `/admin` on the existing site. If any of
    them returns something other than a 404, tell the student what the
    route would replace, and offer a subdomain (`resume.janedoe.com`)
    instead. Let them choose.
  - If the site on the root is itself another Worker's custom domain,
    routes are still the right choice: they take precedence over the
    custom domain for `/resume*` and `/admin*`, and the other Worker keeps
    serving everything else. Never deploy a custom domain onto that
    hostname.

  Before `cf init`, check the tools. `cf` must be 1.0.0 or later: earlier
  betas create projects that fail to deploy with "does not include the cf
  delegate". `cf` 1.0 supports only the Node.js versions listed by
  `npm view cf engines`, and on any other version a plain `npm i -g cf` quietly installs an old
  0.x release. So check `node --version` first. If it's outside the range,
  tell the student, and help them install a supported Node.js the way they
  installed the current one (a version manager, Homebrew, or the installer
  from nodejs.org) before you continue. Then install with
  `npm i -g cf@latest` and confirm `cf --version` shows 1.0.0 or later.
  Use the project's own `npm run` scripts for dev and deploy.

  Before the first deploy, make sure it won't replace something. Use only
  `cf`. Don't depend on the Cloudflare MCP server being connected:
  - Run `cf workers list`. If a Worker with the project's name already
    exists, ask the student whether it's theirs to replace. If not, pick
    another name with them (for example `resume-janedoe`).
  - Custom domains: in `cf dns records list -z <domain>`, a record with
    `"read_only": true` and an `origin_worker_id` in its `meta` belongs to
    a Worker's custom domain. Deploying a custom domain onto a hostname that
    another Worker holds takes it over silently. If one is on the hostname
    you're about to use, tell the student and ask first.
  - Routes: a route that another Worker already has makes the deploy fail
    with "A route with the same pattern already exists (used by Worker:
    <name>)". Tell the student which Worker it is and ask what to do.
  - Leftovers from an earlier run: a custom domain stays on its Worker even
    after you remove it from `cloudflare.config.ts`, and `cf` can't detach
    it. If the student has run this exercise before on another path (for
    example the root first, then routes on `www`), check every hostname on
    the domain for a Worker's custom domain record, not only the one you're
    using now. An old Worker on the root keeps redirecting it to /resume.
    The way to release it is to delete that Worker
    (`cf workers delete <name> --force`, with the student's OK), which
    removes its custom domains and routes too. If it's the same Worker
    you're deploying, delete it and deploy again.

  Before Email Routing, check what's already there, so you don't redo or
  break anything:
  - `cf email-routing settings get -z <domain>`: if it's already enabled and
    `ready`, skip `enable`.
  - `cf dns records list -z <domain>`: if MX records point to another email
    provider (not `*.mx.cloudflare.net`), don't enable Email Routing. It
    takes over incoming mail. Tell the student and ask what they want
    instead.
  - `cf email-routing addresses list`: if their inbox is already a verified
    destination, skip creating it and tell them there's no email to click
    this time.
  - `cf email-routing rules list-account -z <domain>`: if a rule for the
    address already exists, show it and ask before changing it.

  Write the student's choices and everything this exercise created into the
  project's `AGENTS.md` (the body's "Record what you chose" section). Every
  later exercise adds to its list of Cloudflare resources, and "Starting
  over" in COURSE.md uses it.

  Ask the student to predict once, in "Put it on your domain", before you
  show the config or the page code (both give the answer away). For the
  existing-site path: "After this, what do you think visitors see at
  yourdomain.com, and at yourdomain.com/resume?" For the others: "Right now
  the Worker only has a page at /resume. What do you think should happen
  when someone types just yourdomain.com?" Wait for their answer, then show
  the change.

  Try-it before the check: the student opens their resume address on
  their phone, and types the bare domain to see where it goes. Wait until
  they've done it.

  Completion waits on "Check it works". First confirm this deploy is what's
  serving: the deploy printed "Deploy complete" and a version ID, and
  `cf workers deployments list --worker <name> --per-page 1` shows that same
  version ID. A leftover Worker can serve the same placeholder page, so a
  page that loads isn't proof on its own. Then YOU must fetch the URLs yourself.
  For the email, confirm with `cf email-routing addresses list` that their
  inbox is verified, and with `cf email-routing rules list-account -z
  <domain>` that the rule exists and is enabled. Don't take the student's
  word for it, except for the test email arriving, which only they can see. A new custom domain or route usually works within a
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
- A small Cloudflare Worker that answers at `yourdomain/resume`. It's a placeholder for now, and your real resume replaces it in the next exercise, "Publish your resume".
- An address like `jobs@yourdomain` that forwards to your personal inbox.

No domain yet, and you'd rather not buy one today? Everything in this course except the email address also works on a free `workers.dev` address. You can come back for the domain later.

## How it fits together

Three pieces make an address on the web work:

| Piece | What it does | Here |
| --- | --- | --- |
| A domain | The name people type | `janedoe.dev`, bought through [Cloudflare Registrar](https://developers.cloudflare.com/registrar/) |
| DNS | The internet's address book: it tells browsers where a name lives | [Cloudflare DNS](https://developers.cloudflare.com/dns/), which comes with the domain |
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

2. You review what the scan found with your agent, next to the records at your current DNS provider. Pay attention to the one for your website and to any `MX` records, which deliver your email. The scan only suggests records: your agent adds the ones you agree on, and anything missing would stop working when you switch.

   ```sh
   cf dns records scan-list -z janedoe.com
   cf dns records scan-review -z janedoe.com --accepts '[...the records you agreed on...]'
   ```
3. At your current registrar, you replace its nameservers with the two Cloudflare gives you. If DNSSEC is turned on there, turn it off first. The change can take up to 24 hours. Until it's done, your domain can't take your resume or your email yet, so you can carry on with the course on your `workers.dev` address and finish this part later.

More detail: [Set up a primary zone](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/).

### If a website is already on it

Your resume can share the domain with the site you have. Your Worker answers only on `/resume` and `/admin` (the admin page comes later in the course), and every other page still goes to your site. If your site already uses one of those addresses, your agent tells you first, and offers an address of its own instead, like `resume.janedoe.com`. Your agent looks at your domain's DNS to see where your site lives, and puts your resume next to it:

| Your site is at | Your resume goes at |
| --- | --- |
| `janedoe.com` | `janedoe.com/resume` |
| Only `www.janedoe.com` (plain `janedoe.com` shows nothing) | `www.janedoe.com/resume` |

```text
janedoe.com/resume ──▶ Cloudflare ──▶ your Worker
janedoe.com/anything else ──▶ Cloudflare ──▶ your site
```

For this to work, visitors to your site have to pass through Cloudflare first. That's what lets Cloudflare send `/resume` to your Worker and everything else to your site, like a receptionist pointing people down the right hallway. In the dashboard, this setting is called **proxied**, and it shows as an orange cloud next to your site's DNS entry. Most hosts are fine with it. A few, like some website builders, ask for "DNS only" (a gray cloud). If yours does, your resume gets an address of its own instead, like `resume.janedoe.com`.

## Set up the project

Your agent creates a project for your resume. It uses [Hono](https://hono.dev/), a small web framework for Workers, to build pages on the server.

```sh
cf init resume
cd resume
npm install hono
```

`resume` is the Worker's name on your account. If you already have a Worker called that, your agent picks a different name with you, so it doesn't replace it.

Then it turns on JSX, an HTML-like way to write pages, by adding two lines to `compilerOptions` in `tsconfig.json`:

```json
"jsx": "react-jsx",
"jsxImportSource": "hono/jsx"
```

It renames `src/index.ts` to `src/index.tsx` and replaces its contents with a placeholder page:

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
				<meta name="robots" content="noindex, nofollow" />
				<title>Resume coming soon</title>
			</head>
			<body>
				<h1>Resume coming soon</h1>
			</body>
		</html>,
	),
);

export default app;
```

`cloudflare.config.ts`, the project's settings file, has to point at the renamed file. Your agent also removes the template's sample `WORLD` setting, which the new page doesn't use:

```ts title="cloudflare.config.ts"
import { defineConfig } from "cf/config";
import * as entrypoint from "./src/index.tsx" with { type: "cf-worker" };

export default defineConfig({
	worker: {
		name: "resume",
		compatibilityDate: "2026-12-07",
		entrypoint,
	},
});
```

It also replaces the template's test in `test/index.test.ts` with one for the new page:

```ts title="test/index.test.ts"
import { exports } from "cloudflare:workers";
import { expect, it } from "vite-plus/test";

it("serves the resume placeholder", async () => {
	const response = await exports.default.fetch("https://example.com/resume");
	expect(response.status).toBe(200);
	expect(await response.text()).toContain("Resume coming soon");
});
```

Then it runs the checks and starts the project on your computer, so you can open `http://localhost:5173/resume` (or whatever address `npm run dev` prints):

```sh
npm run format
npm run typecheck
npm test
npm run dev
```

`npm run format` tidies the spacing and line breaks in every file the same way, including the ones `cf init` and `npm install` just wrote, so the project's full check (`npm run check`) passes.

## Put it on your domain

How the Worker meets your domain depends on what's already there. Before changing anything, your agent checks that no other Worker already answers on your domain, including one left over from an earlier try at this exercise. Deploying could take that address over without asking.

First, wherever the Worker answers on the home page, it should send visitors to your resume, so nobody lands on an empty page. Your agent adds that to `src/index.tsx`, just above `export default app;`:

```tsx title="src/index.tsx"
// The home page sends visitors to the resume. On a domain shared with a site,
// routes never send the home page here, so this only answers on workers.dev.
app.get("/", (c) => c.redirect("/resume"));
```

And a test for it in `test/index.test.ts`:

```ts title="test/index.test.ts"
it("sends the home page to /resume", async () => {
	const response = await exports.default.fetch("https://example.com/", { redirect: "manual" });
	expect(response.status).toBe(302);
	expect(response.headers.get("location")).toBe("/resume");
});
```

**Nothing on the domain yet, a separate address like `resume.janedoe.com`, or no domain.** The Worker has the whole address to itself. Your agent gives it your domain as a [custom domain](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/). Cloudflare creates the DNS record and the security certificate for it. With no domain yet, skip `domains`: your resume lives at `resume.<your-subdomain>.workers.dev/resume`.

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

**A website already on it.** The home page stays your site's: the redirect above only answers on your `workers.dev` address. The Worker gets two [routes](https://developers.cloudflare.com/workers/configuration/routing/routes/) instead of the whole domain: only `/resume` and `/admin`, on the address your site uses. Everything else still goes to your site. If your site is on `www`, the patterns start with `www.janedoe.com` instead:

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

`workersDev: true` keeps the free `workers.dev` address working alongside your domain. Then your agent deploys:

```sh
npm run deploy
```

## Add an email address

Recruiters will email you. A dedicated address on your domain, like `jobs@janedoe.dev`, keeps those messages in one place, looks professional on your resume, and can be switched off once your search is over. [Email Routing](https://developers.cloudflare.com/email-service/get-started/route-emails/) forwards it to the inbox you already use. It's free, and it only receives: replies come from your regular address.

```text
recruiter ──▶ jobs@janedoe.dev ──▶ Cloudflare Email Routing ──▶ you@example.com
```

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

Your agent checks first, and skips whatever is already done: Email Routing may already be on, your inbox may already be verified (then there's no email to click), or the address may already have a rule. If your domain already has email set up with another provider, your agent stops and asks you first: turning on Email Routing would take over that domain's incoming mail.

## Record what you chose

Your agent writes an `AGENTS.md` file at the root of the project. It records:

- Where the resume lives (the address and whether it shares the domain with another site), and the email address.
- The commands for developing and deploying.
- A list of everything on Cloudflare this course has created for you: so far the Worker, its custom domain or routes, and the email rule. Each later exercise adds to the list.

The next time any agent opens this project, it knows how it's set up without asking you again. If you ever want to start over, that list is how your agent knows what to remove.

## Try it

- Open your resume's address on your phone.
- Type just your domain, with nothing after it, and see where it takes you.

## Check it works

- The version your agent just deployed is the one serving. An older Worker could show the same placeholder, so a page that loads isn't proof on its own.
- `https://yourdomain/resume` shows the placeholder page, and so does `https://resume.<your-subdomain>.workers.dev/resume`.
- On a domain of its own, `https://yourdomain/` sends you to `/resume`. If you share the domain with a site, `https://yourdomain/` is still your site. Either way, the `workers.dev` address's home page sends you to `/resume`.
- Send an email to your new address **from a different account** than the one it forwards to. Some providers drop a message that seems to come from the same inbox it's delivered to. Check that it arrives, and look in your spam folder if it doesn't show up right away.
