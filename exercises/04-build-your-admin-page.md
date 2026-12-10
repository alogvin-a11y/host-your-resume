---
description: "Add a private admin page, locked with Cloudflare Access, where you add versions, edit them, and turn each one on or off."
agent-instructions: |
  Teach, don't just report. The student builds with AI tools but may never
  have touched DNS, domains, or servers. Before each change, talk them
  through it in this order, in plain conversational sentences:

  1. What you're about to set up, in one sentence. "Next, we're going to
     put a lock on your admin page."
  2. The idea behind it, the first time it comes up, in a sentence or two
     with an everyday comparison. "Cloudflare Access is like a doorman in
     front of one room of your site. Before anyone gets into /admin, it
     asks who they are and emails them a code to prove it."
  3. What this specific change does, in those same plain words. "This puts
     your email on the doorman's list, and only yours, at both of your
     addresses: your domain and your workers.dev one."
  4. Then ask for their OK, and wait for it.

  Leave record types, IP addresses, file names, and setting names out of
  what you say unless the student asks. Offer them instead ("want the
  technical details?"). Don't send a change list like "Created a
  self-hosted Access app with a one-time PIN policy and set previewUrls to
  false". Say "Only you can open /admin now: it asks for a code that's
  sent to your email." You write and run everything. The student only
  does what has to be theirs: turning on Zero Trust in the dashboard,
  picking the email that can sign in, signing in, and using the page.

  Stay on the course. If you notice a problem outside it, like an error on
  the student's existing site, mention it once, say plainly whether this
  course caused it, and say: "When you're done with this Dev School course,
  ask your agent to look into this." Don't offer to investigate now, and
  don't ask whether they want you to. Only deal with it now if it stops this
  exercise from working, and say that's why.

  This builds on the project from "Tailor it per company". Read its
  `AGENTS.md` for where the resume lives and keep that as it is. Routes on a
  shared site already include `/admin*`, so nothing changes there. Always
  say "subdirectory" for the part after `/resume/`, never "slug".

  Choices that are the student's, asked one at a time and waited for:
  - The email address that can sign in. Suggest the inbox their job email
    forwards to (it's in `AGENTS.md`). Exactly one address: never a whole
    email domain, never "everyone".
  - Their Zero Trust team name, if Zero Trust isn't set up yet (below).

  Order matters:
  1. "See the problem first": add only the placeholder `/admin` route and
     deploy. Ask the prediction question (below), then have them open it in
     a private window.
  2. Zero Trust. Run `cf zero-trust organization get`. If it returns an
     organization, it's already set up: reuse it and don't change its
     settings. If it doesn't, the student turns it on in the dashboard
     (you can't): they pick a team name and the Free plan. Tell them before
     they start that Cloudflare asks for payment details even on the Free
     plan, which costs nothing, and never suggest a paid plan. Wait until
     `cf zero-trust organization get` succeeds.
  3. One-time PIN. `cf zero-trust identity-providers list`: if there's no
     login method of type `onetimepin`, create one with
     `cf zero-trust identity-providers create --body '{"type":"onetimepin","name":"One-time PIN","config":{}}'`.
     Don't change any other login method.
  4. The Access app. First `cf zero-trust access applications list`, and
     look for an app that already covers any of the hostnames below. One
     from an earlier run of this exercise ("Resume admin"): ask, then
     update it rather than make a second. Anyone else's: leave it alone,
     tell the student, and ask. Never touch apps for other hostnames. Then
     create it with `cf zero-trust access applications create --body` as in
     the body, with one `destinations` entry per hostname the Worker
     answers on, each followed by `/admin`: the custom domain (root or
     subdomain) or the route host from `AGENTS.md`, and the `workers.dev`
     address (in `AGENTS.md`, or printed by `npm run deploy`). With no
     domain, only the `workers.dev` one. Use the `id` of the `onetimepin`
     login method in `allowed_idps`. Take `aud` from the response: it goes
     in `cloudflare.config.ts`.
  5. The Worker's own check, `previewUrls: false`, and the admin pages, then
     test and deploy. Access takes about a minute to start on a new app.

  Why both locks: Access only guards the hostnames in the app. Version
  preview addresses (`<version>-<worker>.<subdomain>.workers.dev`) aren't
  among them, and a request there reaches the Worker with no sign-in.
  `previewUrls: false` turns those off, and the check in `src/admin.tsx`
  refuses any request that Access didn't sign in to this app
  (`ctx.access` missing, or `aud` not the admin app's). Keep both.
  `ctx.access` is set by Cloudflare, not from request headers, so a
  made-up `Cf-Access-Jwt-Assertion` header can't fake it. It isn't passed
  to Workers that have Static Assets; this project has none, so don't add
  any.

  Never create a service token, a bypass policy, or any other way past the
  sign-in to test with. The student signs in themselves.

  Local development: the `access.dev` block in `cloudflare.config.ts` makes
  every local request look signed in, so `npm run dev` shows the admin
  page. It only applies on their computer; deploying ignores it, and the
  tests don't use it.

  Add to the project's `AGENTS.md` list of Cloudflare resources: the Access
  app (its name and ID; its sign-in rule is part of it and goes when it's
  deleted, with `cf zero-trust access applications delete <id>`). Note
  that Zero Trust itself, and the one-time PIN login method if you created
  it, are account-wide: starting over doesn't remove them unless the
  student asks.

  Predict, then try: after deploying the placeholder, ask "Right now, who
  do you think can open yourdomain/admin?" and wait. Then have them open
  it in a private window. Later, before they open `/admin` in a private
  window after the Access app is on, ask "What do you think you'll see
  this time?"

  Scenario question, once the admin page is live: "Say a recruiter at Acme
  saw your Acme link and tried yourdomain/admin. What happens?" (They get
  the sign-in page, and a code only goes to the student's email.) Then
  "And if they guessed /resume/globex while Globex is switched off?" ("Not
  found", the same as a company that never had a version.)

  Try-it before the check: the student signs in, turns their company's
  version off, opens its link in a private window, and turns it back on.
  Then they change the order of a highlight and reload the link.

  Completion waits on "Check it works". Confirm the deployed version is the
  one serving (`cf workers deployments list --worker <name> --per-page 1`
  matches the deploy's version ID). Then YOU fetch, without signing in:
  `/admin`, `/%61dmin`, and `/admin/versions/new` on every hostname in the
  app each return a 302 to `<team>.cloudflareaccess.com`, and so does
  `/admin` with a made-up `Cf-Access-Jwt-Assertion` header. Then the
  student signs in and turns their version off: confirm `/resume/<subdirectory>`
  returns 404 and `cf d1 query <database id> --sql "SELECT subdirectory,
  live FROM versions"` shows it with `live` 0, so it's still there. They
  turn it back on: confirm 200. Then confirm their edit shows on the
  version's page. Don't take the student's word for it.

  Then move on to "Export a PDF".
---

# Build your admin page

So far, your agent has added each company's version for you, with a database command. In this exercise you'll get your own page at `yourdomain/admin` where you add versions, edit them, and switch each one on or off. Only you can open it.

## How it works

The admin page has two locks. The first is [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/): before a request for `/admin` reaches your Worker, Cloudflare checks who's asking. If it isn't you, signed in, it shows a sign-in page instead, and the code to sign in only goes to your email. The second lock is in your Worker: it checks that Access really did sign the visitor in before it shows anything.

```text
yourdomain/admin ──▶ Cloudflare Access: is this you, signed in?
                          │ no ──▶ sign-in page (a code sent to your email)
                          │ yes
                          ▼
                     your Worker: did Access sign them in? ──▶ your admin page
```

Access is part of [Cloudflare Zero Trust](https://developers.cloudflare.com/cloudflare-one/), whose Free plan covers up to 50 people. You need one.

## See the problem first

Your agent adds a placeholder admin page to `src/index.tsx` and deploys it:

```tsx
// For now, anyone can open this. That's the problem this exercise fixes.
app.get("/admin", (c) =>
	c.html(
		<html lang="en">
			<head>
				<meta charset="utf-8" />
				<meta name="robots" content="noindex, nofollow" />
				<title>Admin</title>
			</head>
			<body>
				<h1>Admin</h1>
				<p>This page isn't private yet: anyone with the address can open it.</p>
			</body>
		</html>,
	),
);
```

Open `yourdomain/admin` in a private window, where you're not signed in to anything. It opens for anyone who has the address. Today it's a placeholder; by the end of this exercise it has the switches for your versions.

## Turn on Zero Trust

You do this part in the Cloudflare dashboard, once per account. If you've used Zero Trust before, your agent sees that and skips it.

1. Open [Zero Trust](https://one.dash.cloudflare.com/) and follow the [setup steps](https://developers.cloudflare.com/cloudflare-one/setup/).
2. Pick a team name. It becomes the address of your sign-in page, like `janedoe.cloudflareaccess.com`.
3. Choose the **Free** plan. Cloudflare asks for payment details even on the Free plan; it costs nothing.

## Lock /admin with Access

You pick the email address that can sign in, like the inbox your job email forwards to. Your agent makes sure Zero Trust can sign people in with a code sent by email (a "one-time PIN"), then creates an Access application for `/admin`:

```sh
cf zero-trust access applications create --body '{
  "type": "self_hosted",
  "name": "Resume admin",
  "destinations": [
    { "type": "public", "uri": "janedoe.dev/admin" },
    { "type": "public", "uri": "resume.janedoe.workers.dev/admin" }
  ],
  "allowed_idps": ["<the one-time PIN login method id>"],
  "auto_redirect_to_identity": true,
  "session_duration": "24h",
  "policies": [{
    "name": "Only me",
    "decision": "allow",
    "include": [{ "email": { "email": "you@example.com" } }]
  }]
}'
```

- `destinations` are the doors: `/admin` at every address your Worker answers on. Each one covers everything under it too, like `/admin/versions/new`. If your resume is on `www` or on a subdomain, that's the address listed.
- `policies` is the guest list: your email and nobody else's.
- `session_duration` is how long you stay signed in before it asks for a new code.

Open `yourdomain/admin` in a private window again.

## Double-check inside the Worker

Access only stands at the doors you listed. Cloudflare can also give every version of your Worker its own [preview address](https://developers.cloudflare.com/workers/versions-and-deployments/version-urls/), and those aren't on the list: a request there would reach the admin page with no sign-in. So your agent turns preview addresses off, and your Worker checks for itself.

When Access signs a visitor in, Cloudflare hands your Worker [`ctx.access`](https://developers.cloudflare.com/workers/configuration/cloudflare-access/#read-authenticated-user-identity-with-ctxaccess). Nothing a visitor sends can create it. Its `aud` (audience) names the Access application that let them in. Your Worker only shows the admin page when `ctx.access` is there and its `aud` is your admin app's.

Your agent puts the `aud` from the new Access app in `cloudflare.config.ts`. It isn't a secret: it names the app, and it can't be used to sign in. Keep `domains` or `triggers` as they were in "Claim your domain":

```ts title="cloudflare.config.ts"
import { bindings, defineConfig } from "cf/config";
import * as entrypoint from "./src/index.tsx" with { type: "cf-worker" };

// Which Access app guards /admin (its "Application Audience (AUD) Tag").
// It names the app; it isn't a secret.
const ADMIN_AUD = "<your Access app's AUD tag>";

export default defineConfig({
	worker: {
		name: "resume",
		compatibilityDate: "2026-12-07",
		entrypoint,
		workersDev: true,
		// No extra preview addresses: each one would be a way around the admin sign-in.
		previewUrls: false,
		domains: ["janedoe.dev"],
		// On your computer (npm run dev), act as if Access signed you in.
		access: {
			dev: {
				aud: ADMIN_AUD,
				identity: { email: "you@example.com" },
			},
		},
		env: {
			DB: bindings.d1({ id: "<your database id>" }),
			ADMIN_AUD: bindings.text(ADMIN_AUD),
		},
	},
});
```

The `access.dev` block only applies on your computer, so you can work on the admin page with `npm run dev` without signing in. Deploying ignores it.

## Build the admin page

The admin page is three new files and one new line in `src/index.tsx`. Everything works with plain forms, so there's no JavaScript running in your browser.

`src/adminData.ts` reads and saves versions in the database. Each highlight and skill gets a number box on the form: its place on the page, or empty to hide it. `pickInOrder` turns those numbers into the list a version stores, and `positionsFor` turns a stored list back into numbers for the form:

```ts title="src/adminData.ts"
import { env } from "cloudflare:workers";
import type { Version } from "./versions.ts";

// Every version, newest first, for the admin page.
export async function listVersions(): Promise<Version[]> {
	const { results } = await env.DB.prepare(
		"SELECT * FROM versions ORDER BY created_at DESC",
	).all<Version>();
	return results;
}

// One version, whether it's on or off, for editing.
export async function getVersion(subdirectory: string): Promise<Version | null> {
	return env.DB.prepare("SELECT * FROM versions WHERE subdirectory = ?")
		.bind(subdirectory)
		.first<Version>();
}

// Turns a version on or off. Off hides it from everyone; nothing is deleted.
export async function setLive(subdirectory: string, live: boolean): Promise<void> {
	await env.DB.prepare(
		"UPDATE versions SET live = ?, updated_at = datetime('now') WHERE subdirectory = ?",
	)
		.bind(live ? 1 : 0, subdirectory)
		.run();
}

// What the admin form saves. Empty text means "use what's in resume.json".
export interface VersionInput {
	company: string;
	headline: string;
	summary: string;
	theme: string;
	highlights: Record<string, string[]>;
	skills: string[] | null;
	live: boolean;
}

export async function createVersion(subdirectory: string, input: VersionInput): Promise<void> {
	await env.DB.prepare(
		`INSERT INTO versions (subdirectory, company, headline, summary, theme, highlights, skills, live)
		 VALUES (?, ?, ?, ?, ?, ?, ?, ?)`,
	)
		.bind(subdirectory, ...columns(input))
		.run();
}

export async function updateVersion(subdirectory: string, input: VersionInput): Promise<void> {
	await env.DB.prepare(
		`UPDATE versions SET company = ?, headline = ?, summary = ?, theme = ?, highlights = ?, skills = ?, live = ?,
		 updated_at = datetime('now') WHERE subdirectory = ?`,
	)
		.bind(...columns(input), subdirectory)
		.run();
}

function columns(input: VersionInput) {
	return [
		input.company,
		input.headline || null,
		input.summary || null,
		input.theme || null,
		Object.keys(input.highlights).length ? JSON.stringify(input.highlights) : null,
		input.skills ? JSON.stringify(input.skills) : null,
		input.live ? 1 : 0,
	] as const;
}

// The admin form gives each item a number: its place on the page, or blank to
// hide it. Returns the numbered items in that order. Returns null when nothing
// changed (every item numbered 1, 2, 3... in its original order), which means
// "show them as they are in resume.json".
export function pickInOrder(items: string[], positions: string[]): string[] | null {
	const picked = items
		.map((item, index) => ({ item, index, position: Number.parseInt(positions[index] ?? "", 10) }))
		.filter((p) => Number.isInteger(p.position) && p.position > 0)
		.sort((a, b) => a.position - b.position || a.index - b.index);
	const unchanged = picked.length === items.length && picked.every((p, i) => p.index === i);
	return unchanged ? null : picked.map((p) => p.item);
}

// The other way around, to fill in the form: each item's number, or blank if
// it's hidden. No list (null) means every item, in its original order.
export function positionsFor(items: string[], chosen: string[] | undefined): string[] {
	if (!Array.isArray(chosen)) return items.map((_, i) => String(i + 1));
	return items.map((item) => {
		const at = chosen.indexOf(item);
		return at === -1 ? "" : String(at + 1);
	});
}
```

`src/versions.ts` from "Tailor it per company" stays the same, except that `parseJson` is now exported so the admin page can use it:

```ts
// Reads a JSON column, or gives undefined if it's empty or broken.
export function parseJson<T>(text: string | null): T | undefined {
```

`src/AdminPages.tsx` is what you see: the list of your versions with an on/off switch for each, and the form for adding or editing one. If you've reworded a highlight in `resume.json` since you picked it for a version, the form tells you, because the old wording no longer matches anything and isn't shown:

```tsx title="src/AdminPages.tsx"
import type { Child } from "hono/jsx";
import { positionsFor } from "./adminData.ts";
import { resume } from "./resume.ts";
import { themes } from "./themes.ts";
import { jobKey, parseJson, SUBDIRECTORY, type Version } from "./versions.ts";

const styles = `
body { font-family: system-ui, sans-serif; max-width: 52rem; margin: 2rem auto; padding: 0 1rem; line-height: 1.5; }
table { border-collapse: collapse; width: 100%; }
th, td { text-align: left; padding: 0.5rem; border-bottom: 1px solid #ddd; vertical-align: top; }
label { display: block; margin-top: 1rem; font-weight: 600; }
input[type="text"], textarea, select { width: 100%; padding: 0.4rem; font: inherit; box-sizing: border-box; }
input[type="number"] { width: 4rem; }
fieldset { margin-top: 1rem; }
.item { display: flex; gap: 0.75rem; align-items: baseline; margin: 0.4rem 0; }
.hint { color: #555; font-size: 0.9rem; }
.error { color: #a00; }
button { font: inherit; padding: 0.3rem 0.8rem; cursor: pointer; }
`;

export function AdminLayout({ title, children }: { title: string; children: Child }) {
	return (
		<html lang="en">
			<head>
				<meta charset="utf-8" />
				<meta name="viewport" content="width=device-width, initial-scale=1" />
				<meta name="robots" content="noindex, nofollow" />
				<title>{title}</title>
				<style dangerouslySetInnerHTML={{ __html: styles }} />
			</head>
			<body>{children}</body>
		</html>
	);
}

// Your versions, each with its link and an on/off switch.
export function VersionList({ versions }: { versions: Version[] }) {
	return (
		<AdminLayout title="Admin">
			<h1>Your resume versions</h1>
			<p>
				<a href="/admin/versions/new">Add a version</a> · <a href="/resume">Your resume</a>
			</p>
			{versions.length === 0 ? (
				<p>No versions yet.</p>
			) : (
				<table>
					<thead>
						<tr>
							<th>Company</th>
							<th>Address</th>
							<th>Status</th>
							<th></th>
						</tr>
					</thead>
					<tbody>
						{versions.map((v) => (
							<tr>
								<td>
									<a href={`/admin/versions/${v.subdirectory}`}>{v.company}</a>
								</td>
								<td>
									<a href={`/resume/${v.subdirectory}`}>/resume/{v.subdirectory}</a>
								</td>
								<td>{v.live ? "On" : "Off"}</td>
								<td>
									<form method="post" action={`/admin/versions/${v.subdirectory}/live`}>
										<input type="hidden" name="live" value={v.live ? "0" : "1"} />
										<button type="submit">{v.live ? "Turn off" : "Turn on"}</button>
									</form>
								</td>
							</tr>
						))}
					</tbody>
				</table>
			)}
		</AdminLayout>
	);
}

// The form for adding a version (no version yet) or editing one.
export function VersionForm({ version, error }: { version: Version | null; error?: string }) {
	const title = version ? `Edit ${version.company}` : "Add a version";
	const action = version ? `/admin/versions/${version.subdirectory}` : "/admin/versions";
	const highlights = parseJson<Record<string, string[]>>(version?.highlights ?? null) ?? {};
	const skillNames = (resume.skills ?? []).map((s) => s.name);
	const skillPositions = positionsFor(skillNames, parseJson<string[]>(version?.skills ?? null));

	// Highlights this version picked that resume.json no longer has, word for word.
	const missing = Object.entries(highlights).flatMap(([key, chosen]) => {
		const job = resume.work?.find((j) => jobKey(j) === key);
		return Array.isArray(chosen) ? chosen.filter((h) => !job?.highlights?.includes(h)) : [];
	});

	return (
		<AdminLayout title={title}>
			<h1>{title}</h1>
			<p>
				<a href="/admin">Back to your versions</a>
				{version && (
					<>
						{" · "}
						<a href={`/resume/${version.subdirectory}`}>/resume/{version.subdirectory}</a>
					</>
				)}
			</p>
			<form method="post" action={action}>
				{error && <p class="error">{error}</p>}
				{missing.length > 0 && (
					<div class="error">
						<p>
							This version picked highlights that aren't in resume.json anymore, so they aren't
							shown. If you reworded them, number the new wording below and save:
						</p>
						<ul>
							{missing.map((h) => (
								<li>{h}</li>
							))}
						</ul>
					</div>
				)}

				<label for="company">Company</label>
				<input
					type="text"
					id="company"
					name="company"
					required
					maxlength={100}
					value={version?.company ?? ""}
				/>

				{!version && (
					<>
						<label for="subdirectory">Address</label>
						<input
							type="text"
							id="subdirectory"
							name="subdirectory"
							maxlength={64}
							pattern={SUBDIRECTORY.source}
						/>
						<p class="hint">
							The part after /resume/. Leave it empty to use the company name: "Acme Analytics"
							becomes acme-analytics. Lowercase letters, numbers, and hyphens.
						</p>
					</>
				)}

				<label for="headline">Headline</label>
				<input
					type="text"
					id="headline"
					name="headline"
					maxlength={200}
					value={version?.headline ?? ""}
				/>
				<p class="hint">Leave it empty to use: {resume.basics.label}</p>

				<label for="summary">Summary</label>
				<textarea id="summary" name="summary" rows={5} maxlength={2000}>
					{version?.summary ?? ""}
				</textarea>
				<p class="hint">Leave it empty to use the summary in resume.json.</p>

				<label for="theme">Theme</label>
				<select id="theme" name="theme">
					<option value="">The site's default</option>
					{Object.keys(themes).map((name) => (
						<option value={name} selected={version?.theme === name}>
							{name}
						</option>
					))}
				</select>

				<p class="hint">
					Highlights and skills: number them in the order you want them shown. Leave a box empty to
					hide that one.
				</p>
				{(resume.work ?? []).map((job, j) => {
					const items = job.highlights ?? [];
					const positions = positionsFor(items, highlights[jobKey(job)]);
					return (
						<fieldset>
							<legend>{jobKey(job)}</legend>
							{items.map((item, h) => (
								<div class="item">
									<input
										type="number"
										min={1}
										name={`h-${j}-${h}`}
										value={positions[h]}
										aria-label={item}
									/>
									<span>{item}</span>
								</div>
							))}
						</fieldset>
					);
				})}
				{skillNames.length > 0 && (
					<fieldset>
						<legend>Skills</legend>
						{skillNames.map((name, s) => (
							<div class="item">
								<input
									type="number"
									min={1}
									name={`s-${s}`}
									value={skillPositions[s]}
									aria-label={name}
								/>
								<span>{name}</span>
							</div>
						))}
					</fieldset>
				)}

				<label>
					<input
						type="checkbox"
						name="live"
						value="1"
						checked={version ? version.live === 1 : true}
					/>{" "}
					On: anyone with the link can see it
				</label>

				<p>
					<button type="submit">Save</button>
				</p>
			</form>
		</AdminLayout>
	);
}
```

`src/admin.tsx` is the admin page's routes. Before any of them, it checks `ctx.access`, refuses changes sent from any other website, and asks your browser not to keep a copy of the page:

```tsx title="src/admin.tsx"
import { env } from "cloudflare:workers";
import { Hono } from "hono";
import { csrf } from "hono/csrf";
import {
	createVersion,
	getVersion,
	listVersions,
	pickInOrder,
	setLive,
	updateVersion,
	type VersionInput,
} from "./adminData.ts";
import { VersionForm, VersionList } from "./AdminPages.tsx";
import { resume } from "./resume.ts";
import { isThemeName } from "./themes.ts";
import { jobKey, SUBDIRECTORY, toSubdirectory } from "./versions.ts";

export const admin = new Hono();

// Only let a request in if Cloudflare Access signed the visitor in to the
// admin app. Cloudflare sets ctx.access itself, so nothing a visitor sends can
// fake it, and aud says which Access app let them in.
admin.use("*", async (c, next) => {
	const access = c.executionCtx.access;
	if (!access || access.aud !== env.ADMIN_AUD) {
		return c.text("Not allowed. Open /admin on your own address to sign in.", 403);
	}
	await next();
});

// Only forms on the admin page itself can make changes.
admin.use("*", csrf());

// Keep admin pages out of the browser's cache.
admin.use("*", async (c, next) => {
	await next();
	c.header("Cache-Control", "no-store");
});

// Reads the form into what the database stores. Highlights and skills are
// picked by their place in resume.json, so nothing new can be added here.
function readForm(form: Record<string, unknown>): VersionInput {
	const text = (name: string, max: number) => {
		const value = form[name];
		return typeof value === "string" ? value.trim().slice(0, max) : "";
	};

	const highlights: Record<string, string[]> = {};
	(resume.work ?? []).forEach((job, j) => {
		const items = job.highlights ?? [];
		const picked = pickInOrder(
			items,
			items.map((_, h) => text(`h-${j}-${h}`, 4)),
		);
		if (picked) highlights[jobKey(job)] = picked;
	});

	const skillNames = (resume.skills ?? []).map((s) => s.name);
	const theme = text("theme", 50);
	return {
		company: text("company", 100),
		headline: text("headline", 200),
		summary: text("summary", 2000),
		theme: isThemeName(theme) ? theme : "",
		highlights,
		skills: pickInOrder(
			skillNames,
			skillNames.map((_, s) => text(`s-${s}`, 4)),
		),
		live: form.live === "1",
	};
}

admin.get("/", async (c) => c.html(<VersionList versions={await listVersions()} />));

admin.get("/versions/new", (c) => c.html(<VersionForm version={null} />));

admin.post("/versions", async (c) => {
	const form = await c.req.parseBody();
	const input = readForm(form);
	const typed = typeof form.subdirectory === "string" ? form.subdirectory.trim() : "";
	const subdirectory = typed || toSubdirectory(input.company);

	let problem: string | undefined;
	if (!input.company) problem = "Add the company's name.";
	else if (!SUBDIRECTORY.test(subdirectory))
		problem = "Use only lowercase letters, numbers, and hyphens in the address.";
	else if (await getVersion(subdirectory))
		problem = `There's already a version at /resume/${subdirectory}.`;
	if (problem) return c.html(<VersionForm version={null} error={problem} />, 400);

	await createVersion(subdirectory, input);
	return c.redirect("/admin", 303);
});

admin.get("/versions/:subdirectory", async (c) => {
	const version = await getVersion(c.req.param("subdirectory"));
	if (!version) return c.text("There's no version at that address.", 404);
	return c.html(<VersionForm version={version} />);
});

admin.post("/versions/:subdirectory", async (c) => {
	const version = await getVersion(c.req.param("subdirectory"));
	if (!version) return c.text("There's no version at that address.", 404);
	const input = readForm(await c.req.parseBody());
	if (!input.company)
		return c.html(<VersionForm version={version} error="Add the company's name." />, 400);

	await updateVersion(version.subdirectory, input);
	return c.redirect("/admin", 303);
});

// The on/off switch. Off hides the version from everyone and keeps it.
admin.post("/versions/:subdirectory/live", async (c) => {
	const version = await getVersion(c.req.param("subdirectory"));
	if (!version) return c.text("There's no version at that address.", 404);
	const form = await c.req.parseBody();
	await setLive(version.subdirectory, form.live === "1");
	return c.redirect("/admin", 303);
});
```

Your versions can't be deleted from here. Turning one off hides it from everyone and keeps it, so you can turn it back on later. To delete one for good, ask your agent.

`src/index.tsx` swaps the placeholder for the admin page. Everything else stays the same:

```tsx title="src/index.tsx"
import { Hono } from "hono";
import { admin } from "./admin.tsx";
import { NotFoundPage } from "./NotFoundPage.tsx";
import { resume } from "./resume.ts";
import { ResumePage } from "./ResumePage.tsx";
import { isThemeName, site } from "./themes.ts";
import { findLiveVersion, SUBDIRECTORY, tailor } from "./versions.ts";

const app = new Hono();

// Ask search engines not to list any page this Worker serves.
app.use("*", async (c, next) => {
	await next();
	c.header("X-Robots-Tag", "noindex, nofollow");
});

// Your resume. Add ?theme=modern (or another theme's name) to preview a look.
app.get("/resume", (c) => {
	const requested = c.req.query("theme");
	const theme = isThemeName(requested) ? requested : site.defaultTheme;
	return c.html(<ResumePage resume={resume} theme={theme} />);
});

// A company's version, like /resume/acme.
app.get("/resume/:subdirectory", async (c) => {
	const subdirectory = c.req.param("subdirectory");
	const version = SUBDIRECTORY.test(subdirectory) ? await findLiveVersion(subdirectory) : null;
	if (!version) return c.html(<NotFoundPage />, 404);

	const tailored = tailor(resume, version);
	return c.html(<ResumePage resume={tailored.resume} theme={tailored.theme} />);
});

// Your admin page. Cloudflare Access asks for sign-in before a request gets
// here, and admin.tsx checks that it did.
app.route("/admin", admin);

// The Worker has the whole domain, so the home page sends visitors to the resume.
app.get("/", (c) => c.redirect("/resume"));

export default app;
```

## Test it

The tests check both sides. Without Access, every admin address is refused, including a made-up Access header and other spellings of `/admin`. Signed in, the switch hides a version and keeps it, a form from another website is refused, and adding and editing versions work:

```ts title="test/admin.test.ts"
import { createExecutionContext } from "cloudflare:test";
import { env, exports } from "cloudflare:workers";
import { beforeEach, describe, expect, it } from "vite-plus/test";
import app from "../src/index.tsx";
import { resume } from "../src/resume.ts";
import { pickInOrder, positionsFor } from "../src/adminData.ts";
import { jobKey, type Version } from "../src/versions.ts";
import { escapeHtml } from "./html.ts";

const site = "https://example.com";
const firstJob = resume.work![0]!;

// A request that Cloudflare Access signed in, as the admin app (or another one).
async function signedIn(path: string, init: RequestInit = {}, aud: string = env.ADMIN_AUD) {
	const ctx = createExecutionContext();
	Object.defineProperty(ctx, "access", {
		value: { aud, getIdentity: async () => ({ email: "you@example.com" }) },
	});
	return app.fetch(new Request(site + path, { redirect: "manual", ...init }), env, ctx);
}

// A form sent from the admin page itself.
function post(path: string, fields: Record<string, string>, origin = site) {
	return signedIn(path, {
		method: "POST",
		headers: { Origin: origin, "Content-Type": "application/x-www-form-urlencoded" },
		body: new URLSearchParams(fields),
	});
}

function getRow(subdirectory: string) {
	return env.DB.prepare("SELECT * FROM versions WHERE subdirectory = ?")
		.bind(subdirectory)
		.first<Version>();
}

beforeEach(async () => {
	await env.DB.prepare("DELETE FROM versions").run();
	await env.DB.prepare(
		"INSERT INTO versions (subdirectory, company) VALUES ('acme', 'Acme')",
	).run();
});

describe("without Access sign-in", () => {
	it("refuses the admin page", async () => {
		const response = await exports.default.fetch(`${site}/admin`);
		expect(response.status).toBe(403);
	});

	it("ignores a made-up Access header", async () => {
		const response = await exports.default.fetch(`${site}/admin`, {
			headers: {
				"Cf-Access-Jwt-Assertion": "made-up",
				"Cf-Access-Authenticated-User-Email": "you@example.com",
			},
		});
		expect(response.status).toBe(403);
	});

	it("refuses changes too", async () => {
		const response = await exports.default.fetch(`${site}/admin/versions/acme/live`, {
			method: "POST",
			headers: { Origin: site, "Content-Type": "application/x-www-form-urlencoded" },
			body: "live=0",
		});
		expect(response.status).toBe(403);
		expect((await getRow("acme"))?.live).toBe(1);
	});

	it("refuses other spellings of the address", async () => {
		for (const path of ["/%61dmin", "/admin/", "/admin/versions/new", "/admin/versions/acme"]) {
			const response = await exports.default.fetch(site + path);
			expect(response.status, path).not.toBe(200);
		}
	});

	it("refuses a sign-in from a different Access app", async () => {
		const response = await signedIn("/admin", {}, "some-other-app");
		expect(response.status).toBe(403);
	});
});

describe("signed in", () => {
	it("lists your versions", async () => {
		const response = await signedIn("/admin");
		expect(response.status).toBe(200);
		expect(response.headers.get("cache-control")).toBe("no-store");
		const html = await response.text();
		expect(html).toContain("/resume/acme");
		expect(html).toContain('input[type="number"]');
	});

	it("turns a version off without deleting it", async () => {
		const response = await post("/admin/versions/acme/live", { live: "0" });
		expect(response.status).toBe(303);
		expect((await getRow("acme"))?.live).toBe(0);
		expect((await exports.default.fetch(`${site}/resume/acme`)).status).toBe(404);

		await post("/admin/versions/acme/live", { live: "1" });
		expect((await exports.default.fetch(`${site}/resume/acme`)).status).toBe(200);
	});

	it("refuses a form sent from another website", async () => {
		const response = await post("/admin/versions/acme/live", { live: "0" }, "https://evil.example");
		expect(response.status).toBe(403);
		expect((await getRow("acme"))?.live).toBe(1);
	});

	it("adds a version at the company's name, with the highlights you numbered", async () => {
		const response = await post("/admin/versions", {
			company: "Globex Corp",
			headline: "Designer for logistics tools",
			"h-0-1": "1",
			live: "1",
		});
		expect(response.status).toBe(303);

		const row = await getRow("globex-corp");
		expect(row?.company).toBe("Globex Corp");
		// Boxes left empty hide those highlights, so other jobs show none.
		expect(JSON.parse(row!.highlights!)[jobKey(firstJob)]).toEqual([firstJob.highlights![1]]);

		const html = await (await exports.default.fetch(`${site}/resume/globex-corp`)).text();
		expect(html).toContain("Designer for logistics tools");
		expect(html).toContain(escapeHtml(firstJob.highlights![1]));
		expect(html).not.toContain(escapeHtml(firstJob.highlights![0]));
	});

	it("won't reuse an address or accept a bad one", async () => {
		expect((await post("/admin/versions", { company: "Acme" })).status).toBe(400);
		expect(
			(await post("/admin/versions", { company: "Acme", subdirectory: "../acme" })).status,
		).toBe(400);
		expect((await post("/admin/versions", { company: "" })).status).toBe(400);
	});

	it("saves edits", async () => {
		const response = await post("/admin/versions/acme", {
			company: "Acme",
			summary: "Edited summary.",
			live: "1",
		});
		expect(response.status).toBe(303);
		const html = await (await exports.default.fetch(`${site}/resume/acme`)).text();
		expect(html).toContain("Edited summary.");
		const form = await (await signedIn("/admin/versions/acme")).text();
		expect(form).toContain(">Edited summary.</textarea>");
	});

	it("warns about picked highlights that resume.json no longer has", async () => {
		await env.DB.prepare("UPDATE versions SET highlights = ? WHERE subdirectory = 'acme'")
			.bind(JSON.stringify({ [jobKey(firstJob)]: ["Old wording of a highlight."] }))
			.run();
		const html = await (await signedIn("/admin/versions/acme")).text();
		expect(html).toContain("aren&#39;t in resume.json anymore");
		expect(html).toContain("Old wording of a highlight.");
	});

	it("shows what you typed as text, not as page code", async () => {
		await post("/admin/versions/acme", { company: "<script>alert(1)</script>", live: "1" });
		const html = await (await signedIn("/admin")).text();
		expect(html).not.toContain("<script>alert(1)</script>");
		expect(html).toContain("&lt;script&gt;");
	});
});

describe("pickInOrder", () => {
	const items = ["a", "b", "c"];

	it("means 'as in resume.json' when nothing changed", () => {
		expect(pickInOrder(items, ["1", "2", "3"])).toBeNull();
	});

	it("puts items in the order of their numbers and hides empty ones", () => {
		expect(pickInOrder(items, ["2", "", "1"])).toEqual(["c", "a"]);
	});

	it("hides everything when every box is empty", () => {
		expect(pickInOrder(items, ["", "", ""])).toEqual([]);
	});

	it("fills the form back in the same way", () => {
		expect(positionsFor(items, undefined)).toEqual(["1", "2", "3"]);
		expect(positionsFor(items, ["c", "a"])).toEqual(["2", "", "1"]);
	});
});
```

```sh
npm run format
npm run typecheck
npm test
```

## Publish it

```sh
npm run deploy
```

## Record what you added

Your agent adds the Access application (its name and ID) to the list of Cloudflare resources in your project's `AGENTS.md`. Zero Trust itself is for your whole account, so starting over leaves it in place unless you ask.

## Try it

- Open `yourdomain/admin` in a private window. Sign in with the code sent to your email.
- Turn your company's version off. Open its link in the private window, then turn it back on.
- Change the order of a highlight, save, and reload the version's link.

## Check it works

- Without signing in, `/admin` at each of your addresses shows the sign-in page.
- Signed in, `/admin` lists your versions.
- A version you turn off shows "Not found" to everyone and is still in your list. Turned back on, its link works again.
- What you change in the form shows on the version's page.
