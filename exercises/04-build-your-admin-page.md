---
description: "Get a private admin page, locked with Cloudflare Access, where you manage every version of your resume and edit your own wording."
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

  Do name the Cloudflare product when it first comes up, in plain words
  ("Cloudflare D1, Cloudflare's database", "Cloudflare Access", "R2,
  Cloudflare's file storage"): learning Cloudflare is part of the course.

  The admin page is where the student edits their own words, in the master
  template. That's theirs: never type into it for them, and never suggest
  rewording. The admin page has one look (the warm "paper" one in the
  body); don't offer others.

  Stay on the course. Mention a problem outside it (an error on their
  existing site, say) once, with whether this course caused it, and: "When
  you're done with this Dev School course, ask your agent to look into
  this." Don't offer to investigate now, unless it blocks this exercise.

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
     (the plan and payment step is dashboard-only): they pick a team name and the Free plan. Tell them before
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

  The admin page's JavaScript is an extra, not a requirement: every page
  works with plain forms (number boxes for the order, a Preview button that
  opens in a new tab). Keep it that way when you change anything.

  The main resume has an on/off switch like every version. Switched off,
  `/resume`, its PDF later on, and (with a domain of its own) the home page
  all show "Not found". Mention it once, so the student knows they can
  share only company versions, and suggest leaving it on otherwise.

  When the student adds a version, mention the role option the address
  box offers (`acme-designer`); the choice is theirs, and the address
  can't be changed after saving.

  Company versions can also be deleted, from the bottom of their page,
  after ticking "Yes, delete it". The main resume has no delete, only its
  switch. Deleting is the student's to do on the page; don't delete a
  version for them, and when they're unsure, suggest switching it off
  instead, since that can be undone.

  Keep both locks ("Double-check inside the Worker" says why). `ctx.access`
  isn't passed to Workers that have Static Assets; this project has none,
  so don't add any.

  Never create a service token, a bypass policy, or any other way past the
  sign-in to test with. The student signs in themselves.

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
  this time?" and wait.

  Redraw the picture from "Tailor it per company", adding Access in front
  of `/admin`, and the admin page reading and saving the same D1 data the
  resume pages read.

  Scenario question, once the admin page is live, using their real
  company names from `versions`: "Say a recruiter at Acme saw your Acme
  link and tried yourdomain/admin. What happens?" (They get the sign-in
  page, and a code only goes to the student's email.) Then "And if they
  guessed /resume/globex while Globex is switched off?" ("Not found", the
  same as a company that never had a version.) Wait for their answers,
  but don't hold up the exercise on them.

  Try-it before the check: the student signs in, turns their company's
  version off, opens its link in a private window, and turns it back on.
  Then, in their company's version, they move a bullet up, open the
  preview, save, and reload the link. Then, in the master template, they
  reword one bullet in their own words, save, and reload the link again.
  Last, they add a throwaway version (company "Test", address left
  empty), then delete it. Wait until they say they've done each one.
  While they switch their version off, confirm the 404 and the D1 row
  below, so the check doesn't make them do it twice.

  Completion waits on "Check it works". Confirm the deployed version is the
  one serving (`cf workers deployments list --worker <name> --per-page 1`
  matches the deploy's version ID). Then YOU fetch, without signing in:
  `/admin`, `/%61dmin`, and `/admin/versions/new` on every hostname in the
  app each return a 302 to `<team>.cloudflareaccess.com`, and so does
  `/admin` with a made-up `Cf-Access-Jwt-Assertion` header. While the
  student's version is off (during the try-it; wait for them), confirm
  `/resume/<subdirectory>` returns 404 and `cf d1 query <database id> --sql "SELECT subdirectory,
  live FROM versions"` shows it with `live` 0, so it's still there. They
  turn it back on: confirm 200. Then confirm their new order and their
  reworded bullet show on the version's page, and that the test version
  is gone: no row for it in `versions` (subdirectory `test` unless they
  typed another), and its link returns 404. Don't take the student's word
  for it.

  Then move on to "Export a PDF".
---

# Build your admin page

So far, your agent has added each company's version for you, with a database command. In this exercise you'll get your own page at `yourdomain/admin`. Only you can open it, and it has three parts:

- **Versions**: your main resume and each company's version, with an on/off switch for each. A company's version you no longer need can be deleted.
- **The version editor**: tick what a version shows and drag things into the order you want, with a live preview of the page.
- **The master template**: your whole resume, where you change your own wording. Reword a bullet once and every version that shows it changes with it.

## How it works

The admin page has two locks. The first is [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/access-controls/): before a request for `/admin` reaches your Worker, Cloudflare checks who's asking. If it isn't you, signed in, it shows a sign-in page instead, and the code to sign in only goes to your email. The second lock is in your Worker: it checks that Access really did sign the visitor in before it shows anything.

```text
yourdomain/admin ──▶ Cloudflare Access: is this you, signed in?
                          │ no ──▶ sign-in page (a code sent to your email)
                          │ yes
                          ▼
                     your Worker: did Access sign them in? ──▶ your admin page
                                                                    │
yourdomain/resume/acme ──▶ your Worker ──▶ Acme's page              │ saves
                               ▲                                    ▼
                               └──────────── D1: master template + versions
```

Access is part of [Cloudflare Zero Trust](https://developers.cloudflare.com/cloudflare-one/), whose Free plan covers up to 50 people. You'll set it up next; it's free.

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

You do this part in the Cloudflare dashboard, once per account. Your agent checks first, and skips it if you've used Zero Trust before:

```sh
cf zero-trust organization get
```

1. Open [Zero Trust](https://one.dash.cloudflare.com/) (the dashboard may call it Cloudflare One) and follow the [setup steps](https://developers.cloudflare.com/cloudflare-one/setup/). You can skip the guides for other uses, like devices.
2. Pick a team name. It becomes the address of your sign-in page, like `janedoe.cloudflareaccess.com`.
3. Choose the **Free** plan. Cloudflare asks for payment details even on the Free plan; it costs nothing.

## Lock /admin with Access

You pick the email address that can sign in, like the inbox your job email forwards to. Your agent makes sure Zero Trust can sign people in with a code sent by email (a "one-time PIN"), adding that login method only if it isn't there yet:

```sh
cf zero-trust identity-providers list
cf zero-trust identity-providers create --body '{"type":"onetimepin","name":"One-time PIN","config":{}}'
```

It checks that no Access application covers these addresses already (`cf zero-trust access applications list`), then creates one for `/admin`:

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

The admin page is a handful of new files and two new lines in `src/index.tsx`. It works with plain forms, like any web page from twenty years ago. A little JavaScript on top makes it nicer: you can drag things into order and see a live preview. If the JavaScript doesn't run, every page still works, with number boxes for the order and a preview that opens in a new tab.

### Reading and saving

`src/adminData.ts` reads and saves versions and the master template. The version form sends a "show" tick for every section, job, and bullet you want, and a number for each one's place. `layoutFromForm` turns those into a version's list, and can only pick things that are in your master template. `rowsFor` goes the other way, to fill in the form: what the version shows first, in its order, then the rest, with anything added to the master template since the version was saved marked as new. `masterFromForm` reads the master template form, keeping every ID as it was so versions keep pointing at the same bullets:

```ts title="src/adminData.ts"
import { env } from "cloudflare:workers";
import { type Bullet, idsIn, type Layout, type Master, newId } from "./master.ts";
import { type Section, SECTIONS } from "./resume.ts";
import { MAIN, parseJson, type Version } from "./versions.ts";

// ---- Versions ----

// Every version for the admin page: your main resume first, then newest first.
export async function listVersions(): Promise<Version[]> {
	const { results } = await env.DB.prepare(
		"SELECT * FROM versions ORDER BY subdirectory = '' DESC, created_at DESC",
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

// Deletes a company's version for good. Your main resume is never deleted.
export async function deleteVersion(subdirectory: string): Promise<void> {
	if (subdirectory === MAIN) return;
	await env.DB.prepare("DELETE FROM versions WHERE subdirectory = ?").bind(subdirectory).run();
}

// What the version form saves. Empty text means "use the master template's".
export interface VersionInput {
	company: string;
	headline: string;
	summary: string;
	theme: string;
	layout: Layout;
	live: boolean;
}

// Saving a version also notes every ID the master template has right now, so
// anything added to it later shows up as new in this version's form.
export async function createVersion(subdirectory: string, input: VersionInput, master: Master) {
	await env.DB.prepare(
		`INSERT INTO versions (subdirectory, company, headline, summary, theme, layout, live, known)
		 VALUES (?, ?, ?, ?, ?, ?, ?, ?)`,
	)
		.bind(subdirectory, ...columns(input), JSON.stringify(idsIn(master)))
		.run();
}

export async function updateVersion(subdirectory: string, input: VersionInput, master: Master) {
	await env.DB.prepare(
		`UPDATE versions SET company = ?, headline = ?, summary = ?, theme = ?, layout = ?, live = ?,
		 known = ?, updated_at = datetime('now') WHERE subdirectory = ?`,
	)
		.bind(...columns(input), JSON.stringify(idsIn(master)), subdirectory)
		.run();
}

function columns(input: VersionInput) {
	return [
		input.company,
		input.headline || null,
		input.summary || null,
		input.theme || null,
		JSON.stringify(input.layout),
		input.live ? 1 : 0,
	] as const;
}

// What you typed, as a version, to fill the form back in or to preview it.
export function asVersion(
	input: VersionInput,
	master: Master,
	base: Version | null,
	subdirectory = "",
): Version {
	return {
		subdirectory: base?.subdirectory ?? subdirectory,
		company: input.company,
		headline: input.headline,
		summary: input.summary,
		theme: input.theme,
		layout: JSON.stringify(input.layout),
		known: base?.known ?? JSON.stringify(idsIn(master)),
		live: input.live ? 1 : 0,
		created_at: base?.created_at ?? "",
		updated_at: base?.updated_at ?? "",
	};
}

// ---- Reading forms ----

// A form as Hono reads it with parseBody({ all: true }): a name sent more
// than once (like every ticked "show" box) arrives as a list.
export type Form = Record<string, unknown>;

// Every value sent under a name, as text.
export function values(form: Form, name: string): string[] {
	const value = form[name];
	const list = Array.isArray(value) ? value : [value];
	return list.filter((v): v is string => typeof v === "string");
}

// One value, trimmed and cut to a maximum length. Empty if it wasn't sent.
export function text(form: Form, name: string, max: number): string {
	return (values(form, name)[0] ?? "").trim().slice(0, max);
}

// Each row in the forms has a number box, pos-<id>, for its place in its
// list. (With JavaScript on, dragging a row fills these in for you.)
// Rows without a number keep their place, after the numbered ones.
function byPosition<T>(form: Form, items: T[], id: (item: T) => string): T[] {
	const position = (item: T) => {
		const n = Number.parseFloat(text(form, `pos-${id(item)}`, 8));
		return Number.isFinite(n) ? n : Number.MAX_VALUE;
	};
	return items
		.map((item, index) => ({ item, index, at: position(item) }))
		.sort((a, b) => a.at - b.at || a.index - b.index)
		.map((x) => x.item);
}

// The version form: a "show" box for every section, entry, and bullet, and a
// number box for each one's place. Only what's ticked goes in the layout, so
// a version can only pick from the master template.
export function layoutFromForm(master: Master, form: Form): Layout {
	const shown = new Set(values(form, "show"));
	const pick = <T>(items: T[], id: (item: T) => string) =>
		byPosition(form, items, id).filter((item) => shown.has(id(item)));

	return pick([...SECTIONS], (s) => s).map((section) => ({
		section,
		entries: pick<Master[Section][number]>(master[section], (e) => e.id).map((entry) => ({
			id: entry.id,
			...("highlights" in entry && {
				bullets: pick(entry.highlights, (b) => b.id).map((b) => b.id),
			}),
		})),
	}));
}

// What the version form lists: everything in the master template, with
// what this version shows first, in its order, then the rest. Anything added
// to the master template since the version was saved is marked new.
export interface Row<T> {
	item: T;
	shown: boolean;
	isNew: boolean;
}

export function rowsFor(master: Master, version: Version | null) {
	const layout = version ? (parseJson<Layout>(version.layout) ?? []) : [];
	const known = new Set(version ? (parseJson<string[]>(version.known) ?? []) : idsIn(master));
	const arrange = <T extends { id: string }>(items: T[], shownIds: string[]): Row<T>[] => {
		const shown = shownIds.flatMap((id) => items.find((i) => i.id === id) ?? []);
		return [
			...shown.map((item) => ({ item, shown: true, isNew: false })),
			...items
				.filter((i) => !shown.includes(i))
				.map((item) => ({ item, shown: false, isNew: version !== null && !known.has(item.id) })),
		];
	};

	// A new version starts out showing everything.
	const sectionsShown = version ? layout.map((s) => s.section) : [...SECTIONS];
	const ordered = [...new Set([...sectionsShown, ...SECTIONS])].filter((s) => SECTIONS.includes(s));
	return ordered.map((section) => {
		const placed = layout.find((s) => s.section === section);
		const entriesShown = version
			? (placed?.entries ?? []).map((e) => e.id)
			: master[section].map((e) => e.id);
		return {
			section,
			shown: sectionsShown.includes(section),
			entries: arrange<Master[Section][number]>(master[section], entriesShown).map((row) => {
				const entry = row.item;
				if (!("highlights" in entry)) return { ...row, bullets: [] as Row<Bullet>[] };
				const bulletsShown = version
					? (placed?.entries.find((e) => e.id === entry.id)?.bullets ?? [])
					: entry.highlights.map((b) => b.id);
				return { ...row, bullets: arrange(entry.highlights, bulletsShown) };
			}),
		};
	});
}

// ---- The master template ----

export async function saveMaster(master: Master): Promise<void> {
	await env.DB.prepare("UPDATE master SET resume = ?, updated_at = datetime('now') WHERE id = 1")
		.bind(JSON.stringify(master))
		.run();
}

// The boxes each kind of entry has on the master template form. The first
// one is required. Dates are like 2021-03, or just 2021.
export const FIELDS = {
	work: [
		["position", "Title"],
		["name", "Company"],
		["startDate", "Started"],
		["endDate", "Ended"],
		["location", "Where"],
		["summary", "About the role"],
	],
	projects: [
		["name", "Name"],
		["url", "Link"],
		["startDate", "Started"],
		["endDate", "Ended"],
		["description", "About it"],
	],
	education: [
		["institution", "School"],
		["studyType", "Degree"],
		["area", "Subject"],
		["startDate", "Started"],
		["endDate", "Ended"],
	],
	certificates: [
		["name", "Name"],
		["issuer", "Issued by"],
		["date", "Date"],
	],
	skills: [
		["name", "Group"],
		["keywords", "Skills, separated by commas"],
	],
} as const satisfies Record<Section, readonly (readonly [string, string])[]>;

const DATE = /^\d{4}(-(0[1-9]|1[0-2]))?$/;
const LONG = new Set(["summary", "description"]);

// Reads one entry's boxes. A box that wasn't sent keeps what was there, a
// required box left empty keeps what was there, and a date that isn't a date
// is left out.
function readEntry<S extends Section>(
	form: Form,
	section: S,
	prefix: string,
	old: Record<string, unknown>,
): Record<string, unknown> {
	const entry: Record<string, unknown> = { ...old };
	FIELDS[section].forEach(([key], i) => {
		const name = `${prefix}.${key}`;
		if (!(name in form)) return;
		const value = text(form, name, LONG.has(key) ? 2000 : 200);
		if (!value && i === 0) return;
		if (key === "keywords") {
			const list = value
				.split(",")
				.map((k) => k.trim())
				.filter(Boolean);
			if (list.length) entry.keywords = list;
			else delete entry.keywords;
		} else if (value && (!/Date$|^date$/.test(key) || DATE.test(value))) {
			entry[key] = value;
		} else {
			delete entry[key];
		}
	});
	return entry;
}

// The master template form, read into a new master template. IDs stay as
// they were, so versions keep pointing at the same entries and bullets.
// Each list ends with an empty row for adding one more.
export function masterFromForm(master: Master, form: Form): Master {
	const removed = new Set(values(form, "remove"));
	const field = (name: string, max: number, old?: string) =>
		name in form ? text(form, name, max) || undefined : old;

	const networks = values(form, "profile-network");
	const urls = values(form, "profile-url");
	const old = master.basics;
	const basics: Master["basics"] = {
		name: field("name", 100, old.name) || old.name,
		label: field("label", 200, old.label),
		email: field("email", 200, old.email),
		phone: field("phone", 50, old.phone),
		url: field("url", 200, old.url),
		summary: field("summary", 2000, old.summary),
		location: {
			city: field("city", 100, old.location?.city),
			region: field("region", 100, old.location?.region),
		},
		profiles:
			"profile-network" in form
				? networks.flatMap((network, i) => {
						const url = (urls[i] ?? "").trim().slice(0, 200);
						return network.trim() && url ? [{ network: network.trim().slice(0, 50), url }] : [];
					})
				: old.profiles,
	};

	const next = { basics } as Master;
	for (const section of SECTIONS) {
		const kept = master[section]
			.filter((e) => !removed.has(e.id))
			.map((e) => {
				const entry = readEntry(form, section, e.id, e);
				if (!("highlights" in e)) return entry;
				const bullets = e.highlights
					.filter((b) => !removed.has(b.id))
					.map((b) => ({ id: b.id, text: b.id in form ? text(form, b.id, 500) : b.text }))
					.filter((b) => b.text);
				const added = values(form, `new-${e.id}`)
					.map((t) => t.trim().slice(0, 500))
					.filter(Boolean)
					.map((t) => ({ id: newId(), text: t }));
				return { ...entry, highlights: [...byPosition(form, bullets, (b) => b.id), ...added] };
			});

		// The empty row at the end of the section, if you filled it in.
		const fresh = readEntry(form, section, `new-${section}`, {});
		const [first] = FIELDS[section][0];
		const added = fresh[first]
			? [
					{
						...fresh,
						id: newId(),
						...(section === "work" || section === "projects" ? { highlights: [] } : {}),
					},
				]
			: [];

		(next as Record<Section, unknown[]>)[section] = [
			...byPosition(form, kept, (e) => String(e.id)),
			...added,
		];
	}
	return next;
}

// For each entry and bullet, the versions that show it, so the form can
// warn you before you remove something a version uses.
export function usage(versions: Version[]): Map<string, string[]> {
	const used = new Map<string, string[]>();
	const note = (id: string, name: string) => used.set(id, [...(used.get(id) ?? []), name]);
	for (const v of versions) {
		for (const { entries } of parseJson<Layout>(v.layout) ?? []) {
			for (const e of entries) {
				note(e.id, v.company);
				for (const b of e.bullets ?? []) note(b, v.company);
			}
		}
	}
	return used;
}
```

### How it looks

`src/AdminLayout.tsx` is the frame around every admin page: the bar along the top, and the drag handle and arrows for reordering a row:

```tsx title="src/AdminLayout.tsx"
import { raw } from "hono/html";
import type { Child } from "hono/jsx";
import { script } from "./adminScript.ts";
import { styles } from "./adminStyles.ts";

// The links along the top of every admin page.
const NAV = [
	{ href: "/admin", label: "Versions" },
	{ href: "/admin/master", label: "Master template" },
];

// Every admin page: the top bar, then the page itself.
export function AdminLayout({
	title,
	current,
	name,
	children,
}: {
	title: string;
	// Which top link is this page's.
	current: string;
	// Your name, for the initials in the corner.
	name: string;
	children: Child;
}) {
	const initials = name
		.split(/\s+/)
		.map((word) => word[0] ?? "")
		.join("")
		.slice(0, 2)
		.toUpperCase();
	return (
		<>
			{raw("<!DOCTYPE html>")}
			<html lang="en">
				<head>
					<meta charset="utf-8" />
					<meta name="viewport" content="width=device-width, initial-scale=1" />
					<meta name="robots" content="noindex, nofollow" />
					<title>{`${title} – Resume admin`}</title>
					<style dangerouslySetInnerHTML={{ __html: styles }} />
				</head>
				<body>
					<nav class="nav">
						<a class="brand" href="/admin">
							<span class="mark">{initials}</span>
							<span>Resume admin</span>
						</a>
						<div class="links">
							{NAV.map((link) => (
								<a href={link.href} class={link.href === current ? "active" : ""}>
									{link.label}
								</a>
							))}
						</div>
						<a class="out" href="/resume" target="_blank">
							Your resume ↗
						</a>
					</nav>
					<main class="main">{children}</main>
					<script dangerouslySetInnerHTML={{ __html: script }} />
				</body>
			</html>
		</>
	);
}

// Reordering a row: with JavaScript on, a drag handle at the start of the
// row and arrows at the end (<Moves>). Without it, the row's number box,
// its place in the list, does the same job.
export function Handle({ id, place, label }: { id: string; place: number; label: string }) {
	return (
		<>
			<span class="handle" title="Drag to reorder" aria-hidden="true">
				⋮⋮
			</span>
			<input
				class="pos"
				type="number"
				min={1}
				name={`pos-${id}`}
				value={String(place)}
				aria-label={`Place of ${label}`}
			/>
		</>
	);
}

export function Moves({ label }: { label: string }) {
	return (
		<span class="moves">
			<button type="button" data-move="up" aria-label={`Move ${label} up`}>
				↑
			</button>
			<button type="button" data-move="down" aria-label={`Move ${label} down`}>
				↓
			</button>
		</span>
	);
}

// "2026-12-14 09:30:00" -> "Dec 14"
export function shortDate(when: string): string {
	const date = new Date(`${when.replace(" ", "T")}Z`);
	return Number.isNaN(date.getTime())
		? when
		: date.toLocaleDateString("en-US", { month: "short", day: "numeric", timeZone: "UTC" });
}
```

`src/adminStyles.ts` is the admin page's look: warm paper colors, serif headings, one calm column. It's only for the admin page; your resume keeps its own themes:

```ts title="src/adminStyles.ts"
// How the admin page looks: warm paper colors, serif headings, one calm
// column. Only the admin page uses this; your resume has its own themes.
export const styles = `
:root {
	--font: ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
	--font-head: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif;
	--mono: ui-monospace, "SF Mono", Menlo, monospace;
	--bg: #f7f3ec; --surface: #fffdf9; --surface-2: #efe8dc; --hover: #faf6ef;
	--text: #2a2520; --muted: #857a6d;
	--border: #e6dccd; --border-soft: #efe7da; --border-strong: #d2c4ae;
	--accent: #b4532a; --accent-strong: #9a4420; --accent-soft: #f6e6dc; --accent-text: #fffaf5;
	--switch-off: #d9cdbb; --warn: #9a6a12; --warn-soft: #f7ecd2; --danger: #b4332a;
	--radius: 14px; --radius-sm: 9px;
}
*, *::before, *::after { box-sizing: border-box; }
body { margin: 0; background: var(--bg); color: var(--text); font: 14px/1.5 var(--font); -webkit-font-smoothing: antialiased; }
button, input, textarea, select { font: inherit; color: inherit; }
a { color: var(--accent); text-decoration: none; }
h1, h2, h3 { font-family: var(--font-head); margin: 0; line-height: 1.2; font-weight: 600; }
.muted { color: var(--muted); }
ol { list-style: none; margin: 0; padding: 0; }

.nav { position: sticky; top: 0; z-index: 5; display: flex; align-items: center; gap: 24px; height: 60px; padding: 0 32px;
	background: rgba(247, 243, 236, 0.92); backdrop-filter: blur(8px); border-bottom: 1px solid var(--border); }
.nav .brand { display: flex; align-items: center; gap: 10px; color: var(--text); font: 600 17px var(--font-head); }
.nav .mark { display: grid; place-items: center; width: 28px; height: 28px; border-radius: 50%; background: var(--accent); color: var(--accent-text); font-size: 13px; }
.nav .links { display: flex; gap: 4px; }
.nav .links a { padding: 7px 12px; border-radius: var(--radius-sm); color: var(--muted); }
.nav .links a:hover { background: var(--surface-2); color: var(--text); }
.nav .links a.active { background: var(--accent-soft); color: var(--accent-strong); font-weight: 600; }
.nav .out { margin-left: auto; color: var(--muted); }
.main { max-width: 920px; margin: 0 auto; padding: 32px 40px 80px; }

.page-head { display: flex; justify-content: space-between; align-items: flex-end; gap: 24px; margin-bottom: 24px; }
.page-head h1 { font-size: 34px; letter-spacing: -0.01em; }
.page-head .sub { margin: 6px 0 0; color: var(--muted); max-width: 60ch; }
.back { display: inline-block; font-size: 13px; color: var(--muted); margin-bottom: 6px; }
.head-actions { display: flex; align-items: center; gap: 10px; }
.notice { padding: 10px 14px; border-radius: var(--radius-sm); background: var(--warn-soft); color: var(--warn); margin: 0 0 16px; }
.notice.error { background: #f8e1dd; color: var(--danger); }
.hint { color: var(--muted); font-size: 13px; margin: 0 0 10px; }

.btn { display: inline-flex; align-items: center; gap: 6px; padding: 8px 14px; border-radius: var(--radius-sm);
	border: 1px solid var(--border); background: var(--surface); font-weight: 550; cursor: pointer; white-space: nowrap; color: var(--text); }
.btn:hover { border-color: var(--border-strong); }
.btn.primary { background: var(--accent); border-color: var(--accent); color: var(--accent-text); }
.btn.ghost { background: transparent; }
.btn.small { padding: 5px 10px; font-size: 13px; }
.btn.danger { background: var(--danger); border-color: var(--danger); color: #fff; }
.card.delete { display: flex; flex-wrap: wrap; align-items: center; gap: 10px 16px; margin-top: 28px; }
.card.delete h2 { width: 100%; font-size: 17px; }
.card.delete .hint { width: 100%; margin: 0; }
.confirm { display: inline-flex; align-items: center; gap: 6px; cursor: pointer; }
:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }

/* A switch is a checkbox (or, on the versions list, a button) dressed up. */
.switch { position: relative; display: inline-block; flex: none; width: 36px; height: 20px; padding: 0; border: 0;
	border-radius: 999px; background: var(--switch-off); cursor: pointer; transition: background 0.15s; }
.switch input { position: absolute; inset: 0; margin: 0; opacity: 0; cursor: pointer; }
.switch span { position: absolute; top: 2px; left: 2px; width: 16px; height: 16px; border-radius: 50%; background: #fff;
	box-shadow: 0 1px 2px rgba(0, 0, 0, 0.25); transition: transform 0.15s; pointer-events: none; }
.switch[aria-checked="true"], .switch:has(input:checked) { background: var(--accent); }
.switch[aria-checked="true"] span, .switch:has(input:checked) span { transform: translateX(16px); }
.switch:has(input:focus-visible) { outline: 2px solid var(--accent); outline-offset: 2px; }
.check { position: relative; display: inline-grid; place-items: center; flex: none; cursor: pointer; }
.check input { position: absolute; inset: 0; margin: 0; opacity: 0; cursor: pointer; }
.check span { pointer-events: none; width: 18px; height: 18px; border-radius: 5px; border: 1.5px solid var(--border-strong); background: var(--surface); display: grid; place-items: center; }
.check input:checked + span { background: var(--accent); border-color: var(--accent); }
.check input:checked + span::after { content: ""; width: 9px; height: 5px; border: 2px solid var(--accent-text); border-top: 0; border-right: 0; transform: rotate(-45deg) translate(1px, -1px); }
.check input:focus-visible + span { outline: 2px solid var(--accent); outline-offset: 2px; }
.badge { display: inline-flex; font: 600 11px/1 var(--font); padding: 4px 7px; border-radius: 999px; background: var(--warn-soft); color: var(--warn); flex: none; }

.card, .vcard, .section { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); }
.card { padding: 18px 20px; margin-bottom: 16px; }
.field { display: flex; flex-direction: column; gap: 6px; margin-bottom: 14px; min-width: 0; }
.field > span { font-weight: 600; font-size: 13px; }
.field input, .field textarea, .field select { width: 100%; padding: 8px 10px; border: 1px solid var(--border); border-radius: var(--radius-sm); background: var(--surface); }
.field input:focus, .field textarea:focus, .m-item input:focus, .m-item textarea:focus { outline: none; border-color: var(--accent); box-shadow: 0 0 0 3px var(--accent-soft); }
.field input::placeholder, .field textarea::placeholder { color: var(--muted); opacity: 0.8; }
.field-row { display: grid; grid-template-columns: 1fr 1fr; gap: 0 14px; }
.field-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 0 14px; }

/* Versions */
.vlist { display: grid; gap: 12px; }
.vcard { display: flex; flex-wrap: wrap; align-items: center; gap: 14px 20px; padding: 16px 20px; }
.vcard header { flex: 1 1 260px; display: flex; align-items: center; gap: 14px; }
.vcard h2 { font-size: 20px; }
.vcard .path { font: 13px var(--mono); }
.vcard.is-off { opacity: 0.72; }
.vcard.is-off h2::after { content: "Off"; margin-left: 8px; position: relative; top: -2px; font: 600 11px/1 var(--font); padding: 4px 7px; border-radius: 999px; background: var(--surface-2); color: var(--muted); }
.stats { flex: 2 1 360px; display: grid; grid-template-columns: repeat(auto-fit, minmax(100px, 1fr)); gap: 8px; margin: 0; }
.stats dt { font-size: 11px; text-transform: uppercase; letter-spacing: 0.06em; color: var(--muted); }
.stats dd { margin: 2px 0 0; font-weight: 550; font-size: 13px; }
.vcard footer { flex: 1 1 100%; display: flex; align-items: center; gap: 6px; border-top: 1px solid var(--border-soft); padding-top: 12px; }
.vcard footer .muted { margin-right: auto; font-size: 12.5px; }

/* Tables, like the application tracker's */
table { width: 100%; border-collapse: separate; border-spacing: 0; background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); overflow: hidden; }
th, td { text-align: left; padding: 10px 14px; border-bottom: 1px solid var(--border-soft); vertical-align: top; }
th { font-size: 11px; text-transform: uppercase; letter-spacing: 0.06em; color: var(--muted); font-weight: 600; }
tr:last-child td { border-bottom: 0; }

/* The version editor */
.sections { display: flex; flex-direction: column; gap: 12px; }
.section-head { display: flex; align-items: center; gap: 10px; padding: 12px 16px; }
.section > .section-head { border-bottom: 1px solid var(--border); }
.section > .section-head:last-child { border-bottom-color: transparent; }
.section-head h3 { font-size: 18px; flex: 1; }
.section:has(> .section-head input[name="show"]:not(:checked)) > .section-head { border-bottom-color: transparent; }
.section:has(> .section-head input[name="show"]:not(:checked)) > .section-head h3 { color: var(--muted); }
.section:has(> .section-head input[name="show"]:not(:checked)) > .items { display: none; }
.item { border-top: 1px solid var(--border-soft); }
.item:first-child { border-top: 0; }
.item-head { display: flex; align-items: center; gap: 10px; padding: 10px 16px; }
.item-title { flex: 1; min-width: 0; }
.dates { color: var(--muted); font-size: 12.5px; white-space: nowrap; }
.item:has(> .item-head input[name="show"]:not(:checked)) > .item-head .item-title { opacity: 0.55; }
.item:has(> .item-head input[name="show"]:not(:checked)) > .bullets { display: none; }
.bullets { padding: 0 16px 10px 44px; }
.bullet { display: flex; align-items: flex-start; gap: 10px; padding: 6px 8px; border-radius: var(--radius-sm); }
.bullet .check { margin-top: 1px; }
.bullet:hover, .item-head:hover { background: var(--hover); }
.bullet .text { flex: 1; }
.bullet:has(input[name="show"]:not(:checked)) .text { color: var(--muted); }

/* Reordering: number boxes without JavaScript; arrows and dragging with it. */
.pos { width: 3.5rem; padding: 3px 6px; border: 1px solid var(--border); border-radius: 6px; background: var(--surface); flex: none; }
.handle, .moves { display: none; }
.js .pos, .js .no-js { display: none; }
html:not(.js) .js-only { display: none; }
.js .handle { display: inline; width: 14px; flex: none; color: var(--muted); cursor: grab; letter-spacing: -3px; opacity: 0; user-select: none; }
.js .moves { display: inline-flex; gap: 2px; opacity: 0; }
.moves button { border: 0; background: transparent; color: var(--muted); cursor: pointer; padding: 1px 5px; border-radius: 5px; font-size: 12px; }
.moves button:hover { background: var(--surface-2); color: var(--text); }
li:hover > * > .handle, li:hover > .handle, li:hover > * > .moves, li:hover > .moves, .moves:focus-within { opacity: 0.8; }
.dragging { opacity: 0.4; }

/* The preview slides in from the side. */
.drawer { position: fixed; inset: 0; z-index: 20; pointer-events: none; }
.drawer .scrim { position: absolute; inset: 0; background: rgba(20, 16, 10, 0.32); opacity: 0; transition: opacity 0.2s; }
.drawer .preview { position: absolute; top: 0; right: 0; bottom: 0; width: min(640px, 94vw); display: flex; flex-direction: column;
	padding: 16px; background: var(--surface-2); box-shadow: -12px 0 32px rgba(0, 0, 0, 0.12); transform: translateX(100%); transition: transform 0.22s ease; }
.drawer .preview-bar { display: flex; justify-content: space-between; align-items: center; font-weight: 600; padding-bottom: 10px; }
.drawer iframe { flex: 1; width: 100%; border: 1px solid var(--border); border-radius: 2px; background: #fff; }
.drawer.open { pointer-events: auto; }
.drawer.open .scrim { opacity: 1; }
.drawer.open .preview { transform: none; }
.drawer:not(.open) .preview { box-shadow: none; }

/* The master template */
.card > h3 { margin-bottom: 12px; font-size: 18px; }
.m-item { border: 1px solid var(--border-soft); border-radius: var(--radius-sm); padding: 10px 12px; margin-bottom: 10px; }
.m-item-head { display: flex; align-items: center; gap: 8px; margin-bottom: 6px; }
.m-item-head .remove { margin-left: auto; }
.m-fields { display: grid; grid-template-columns: repeat(auto-fill, minmax(140px, 1fr)); gap: 6px 10px; }
.m-fields label { display: flex; flex-direction: column; font-size: 12px; color: var(--muted); }
.m-fields label.wide { grid-column: 1 / -1; }
.m-item input, .m-item textarea { width: 100%; border: 1px solid var(--border-soft); background: var(--surface); border-radius: 6px; padding: 5px 7px; color: var(--text); }
.m-bullets { padding: 8px 0 0 18px; }
.m-bullet { display: flex; align-items: flex-start; gap: 8px; padding: 2px 0; }
.m-bullet textarea, .m-item textarea.new { resize: vertical; line-height: 1.45; }
.m-item textarea.new { margin: 4px 0 0 18px; width: calc(100% - 18px); border-style: dashed; }
.remove { display: inline-flex; align-items: center; gap: 4px; font-size: 12px; color: var(--muted); cursor: pointer; white-space: nowrap; }
.m-item:has(> .m-item-head .remove input:checked), .m-bullet:has(.remove input:checked) { opacity: 0.45; text-decoration: line-through; }
.m-add summary { cursor: pointer; color: var(--accent); font-weight: 550; margin: 4px 0; }
.profiles { display: grid; grid-template-columns: 1fr 2fr; gap: 6px 10px; }
.profiles input { padding: 6px 8px; border: 1px solid var(--border); border-radius: 6px; background: var(--surface); }

@media (max-width: 760px) {
	.nav { padding: 0 16px; gap: 12px; }
	.nav .brand span:last-child, .nav .out { display: none; }
	.main { padding: 20px 16px 60px; }
	.page-head { flex-direction: column; align-items: stretch; }
	.field-row, .field-grid { grid-template-columns: 1fr; }
	.js .handle, .js .moves { opacity: 0.8; }
}
`;
```

`src/adminScript.ts` is the admin page's only JavaScript. It runs in your browser and never sends anything anywhere except your own admin page:

```ts title="src/adminScript.ts"
// The admin page's only JavaScript. Everything works without it; this makes
// a few things nicer: dragging rows (or using the arrows) instead of typing
// numbers, a live preview of a version as you change it, an extra empty
// bullet box whenever you fill the last one, and a warning before you remove
// something that a version shows.
export const script = `
document.documentElement.classList.add("js");

// Puts each row's number box back in step with where the row is now, then
// tells the form something changed (which refreshes the preview).
function renumber(list) {
	[...list.children].forEach((row, i) => {
		const pos = row.querySelector(".pos");
		if (pos) pos.value = i + 1;
	});
	list.dispatchEvent(new Event("input", { bubbles: true }));
}

// The arrows move a row up or down its list.
document.addEventListener("click", (event) => {
	const button = event.target.closest("[data-move]");
	if (!button) return;
	const row = button.closest("li");
	const list = row.parentElement;
	if (button.dataset.move === "up" && row.previousElementSibling) {
		list.insertBefore(row, row.previousElementSibling);
	}
	if (button.dataset.move === "down" && row.nextElementSibling) {
		list.insertBefore(row.nextElementSibling, row);
	}
	button.focus();
	renumber(list);
});

// Dragging a row by its handle moves it within its own list.
let dragged = null;
for (const row of document.querySelectorAll("[data-sortable] > li")) {
	const handle = row.querySelector(".handle");
	handle?.addEventListener("pointerdown", () => (row.draggable = true));
	row.addEventListener("dragstart", (event) => {
		event.stopPropagation();
		dragged = row;
		row.classList.add("dragging");
	});
	row.addEventListener("dragend", () => {
		row.draggable = false;
		row.classList.remove("dragging");
		renumber(row.parentElement);
		dragged = null;
	});
	row.addEventListener("dragover", (event) => {
		if (!dragged || dragged === row || dragged.parentElement !== row.parentElement) return;
		event.preventDefault();
		event.stopPropagation();
		const box = row.getBoundingClientRect();
		const after = event.clientY > box.top + box.height / 2;
		row.parentElement.insertBefore(dragged, after ? row.nextElementSibling : row);
	});
}

// The live preview: the Preview button opens it, and while it's open every
// change to the form shows in it a moment later. Nothing is saved.
const form = document.querySelector("form[data-preview]");
const drawer = document.getElementById("preview");
if (form && drawer) {
	const frame = drawer.querySelector("iframe");
	let timer;
	const refresh = async () => {
		const response = await fetch(form.dataset.preview, { method: "POST", body: new FormData(form) });
		frame.srcdoc = await response.text();
	};
	form.querySelector("[data-open-preview]").addEventListener("click", (event) => {
		event.preventDefault();
		drawer.classList.add("open");
		refresh();
	});
	for (const close of drawer.querySelectorAll("[data-close]")) {
		close.addEventListener("click", () => drawer.classList.remove("open"));
	}
	form.addEventListener("input", () => {
		if (!drawer.classList.contains("open")) return;
		clearTimeout(timer);
		timer = setTimeout(refresh, 300);
	});
}

// A new empty bullet box appears when you start typing in the last one.
document.addEventListener("input", (event) => {
	const box = event.target;
	if (box.matches("textarea.new") && box.value && !box.nextElementSibling?.matches("textarea.new")) {
		const more = box.cloneNode();
		more.value = "";
		box.after(more);
	}
});

// Removing something a version shows asks first.
document.addEventListener("change", (event) => {
	const box = event.target;
	if (box.name !== "remove" || !box.checked || !box.dataset.usedIn) return;
	const ok = confirm("Shown in: " + box.dataset.usedIn + ". When you save, it's removed from those versions too. Remove it?");
	if (!ok) box.checked = false;
});
`;
```

### The three pages

`src/VersionList.tsx` is the Versions page: your main resume first, then the companies, each with its switch, its link, and how much it shows:

```tsx title="src/VersionList.tsx"
import { AdminLayout, shortDate } from "./AdminLayout.tsx";
import type { Layout } from "./master.ts";
import { themes } from "./themes.ts";
import { MAIN, parseJson, type Version } from "./versions.ts";

// Where a version lives, and where you edit it.
export const pathOf = (v: Version) =>
	v.subdirectory === MAIN ? "/resume" : `/resume/${v.subdirectory}`;
export const editPathOf = (v: Version) =>
	v.subdirectory === MAIN ? "/admin/main" : `/admin/versions/${v.subdirectory}`;

// "2 jobs · 5 bullets": how much of your experience a version shows.
function shows(v: Version): string {
	const work = (parseJson<Layout>(v.layout) ?? []).find((s) => s.section === "work");
	const jobs = work?.entries.length ?? 0;
	const bullets = work?.entries.reduce((n, e) => n + (e.bullets?.length ?? 0), 0) ?? 0;
	return `${jobs} ${jobs === 1 ? "job" : "jobs"} · ${bullets} ${bullets === 1 ? "bullet" : "bullets"}`;
}

// Your versions, each with its link and an on/off switch.
export function VersionList({ versions, name }: { versions: Version[]; name: string }) {
	return (
		<AdminLayout title="Versions" current="/admin" name={name}>
			<header class="page-head">
				<div>
					<h1>Versions</h1>
					<p class="sub">
						Your main resume, and one per company. Switch one off and its link shows "Not found" to
						everyone.
					</p>
				</div>
				<a class="btn primary" href="/admin/versions/new">
					+ New version
				</a>
			</header>
			<div class="vlist">
				{versions.map((v) => (
					<article class={v.live ? "vcard" : "vcard is-off"}>
						<header>
							<form method="post" action={`${editPathOf(v)}/live`}>
								<input type="hidden" name="live" value={v.live ? "0" : "1"} />
								<button
									type="submit"
									class="switch"
									role="switch"
									aria-checked={v.live ? "true" : "false"}
									aria-label={`${v.company}: ${v.live ? "on, turn off" : "off, turn on"}`}
								>
									<span></span>
								</button>
							</form>
							<div>
								<h2>{v.company}</h2>
								<a class="path" href={pathOf(v)} target="_blank">
									{pathOf(v)}
								</a>
							</div>
						</header>
						<dl class="stats">
							<div>
								<dt>Shows</dt>
								<dd>{shows(v)}</dd>
							</div>
							<div>
								<dt>Theme</dt>
								<dd>
									{v.theme && v.theme in themes
										? themes[v.theme as keyof typeof themes].label
										: "Default"}
								</dd>
							</div>
						</dl>
						<footer>
							<span class="muted">Edited {shortDate(v.updated_at)}</span>
							<a class="btn ghost" href={pathOf(v)} target="_blank">
								Open ↗
							</a>
							<a class="btn primary" href={editPathOf(v)}>
								Edit
							</a>
						</footer>
					</article>
				))}
			</div>
		</AdminLayout>
	);
}
```

`src/VersionForm.tsx` is the version editor. Every section, job, and bullet in your master template is listed, with a tick box. What the version shows comes first, in its order, then the rest. A new version also asks for its address: leave it empty to use the company's name (`/resume/acme`), or add the role (`/resume/acme-designer`) if you might apply for more than one role there. The address can't be changed later; to move a version, add a new one and delete the old:

```tsx title="src/VersionForm.tsx"
import { AdminLayout, Handle, Moves } from "./AdminLayout.tsx";
import { rowsFor } from "./adminData.ts";
import type { Master } from "./master.ts";
import { type Section, SECTION_TITLES } from "./resume.ts";
import { dateRange } from "./ResumePage.tsx";
import { themes } from "./themes.ts";
import { MAIN, SUBDIRECTORY, type Version } from "./versions.ts";
import { editPathOf, pathOf } from "./VersionList.tsx";

// How an entry is named in the form: its title, where, and when.
function describe(section: Section, entry: Record<string, unknown>) {
	const s = (key: string) => (typeof entry[key] === "string" ? (entry[key] as string) : "");
	const when = dateRange(s("startDate") || undefined, s("endDate") || undefined);
	switch (section) {
		case "work":
			return { title: s("position"), where: s("name"), when };
		case "projects":
			return { title: s("name"), where: "", when };
		case "education":
			return {
				title: [s("studyType"), s("area")].filter(Boolean).join(", "),
				where: s("institution"),
				when,
			};
		case "certificates":
			return { title: s("name"), where: s("issuer"), when: s("date") };
		case "skills":
			return {
				title: s("name"),
				where: Array.isArray(entry.keywords) ? entry.keywords.join(", ") : "",
				when: "",
			};
	}
}

// The form for a new version (no version yet), a company's version, or your
// main resume. `draft` is what to fill it in with, when it's sent back to fix
// something.
export function VersionForm({
	master,
	version,
	draft,
	error,
}: {
	master: Master;
	version: Version | null;
	draft?: Version;
	error?: string;
}) {
	const shown = draft ?? version;
	const isMain = version?.subdirectory === MAIN;
	const title = version ? version.company : "New version";
	const action = version ? editPathOf(version) : "/admin/versions";
	const rows = rowsFor(master, shown);

	return (
		<AdminLayout title={title} current="/admin" name={master.basics.name}>
			<form method="post" action={action} data-preview="/admin/preview">
				<header class="page-head">
					<div>
						<a class="back" href="/admin">
							← Versions
						</a>
						<h1>{title}</h1>
						{version && (
							<p class="sub">
								<a class="path" href={pathOf(version)} target="_blank">
									{pathOf(version)}
								</a>
							</p>
						)}
					</div>
					<div class="head-actions">
						<label class="switch" title="On: anyone with the link can see it">
							<input
								type="checkbox"
								name="live"
								value="1"
								checked={shown ? shown.live === 1 : true}
								aria-label="On: anyone with the link can see it"
							/>
							<span></span>
						</label>
						<button
							type="submit"
							class="btn ghost"
							formaction="/admin/preview"
							formtarget="_blank"
							data-open-preview
						>
							Preview
						</button>
						<button type="submit" class="btn primary">
							Save
						</button>
					</div>
				</header>

				{error && <p class="notice error">{error}</p>}

				<section class="card">
					{isMain ? (
						<input type="hidden" name="company" value="Main resume" />
					) : (
						<div class="field-row">
							<label class="field">
								<span>Company</span>
								<input
									type="text"
									name="company"
									required
									maxlength={100}
									value={shown?.company ?? ""}
								/>
							</label>
							{!version && (
								<label class="field">
									<span>Address: /resume/…</span>
									<input
										type="text"
										name="subdirectory"
										maxlength={64}
										pattern={SUBDIRECTORY.source}
										value={draft?.subdirectory ?? ""}
										placeholder="Leave empty to use the company's name"
									/>
								</label>
							)}
						</div>
					)}
					{!isMain && !version && (
						<p class="hint">
							Applying for more than one role at this company? Add the role to the address, like
							acme-designer: each role gets its own version, and the address is harder to guess.
						</p>
					)}
					<label class="field">
						<span>Headline under your name</span>
						<input
							type="text"
							name="headline"
							maxlength={200}
							value={shown?.headline ?? ""}
							placeholder={master.basics.label ?? ""}
						/>
					</label>
					<label class="field">
						<span>Summary</span>
						<textarea
							name="summary"
							rows={3}
							maxlength={2000}
							placeholder={master.basics.summary ?? ""}
						>
							{shown?.summary ?? ""}
						</textarea>
					</label>
					<label class="field">
						<span>Theme</span>
						<select name="theme">
							<option value="">The site's default</option>
							{Object.entries(themes).map(([name, theme]) => (
								<option value={name} selected={shown?.theme === name}>
									{theme.label}
								</option>
							))}
						</select>
					</label>
					<p class="hint">Leave the headline or summary empty to use your master template's.</p>
				</section>

				<p class="hint">
					Tick what this version shows.{" "}
					<span class="js-only">Drag rows, or use the arrows, to change the order.</span>
					<span class="no-js">Number the rows to change the order.</span> Anything added to your
					master template after you last saved this version is marked New, and stays hidden until
					you tick it.
				</p>
				<ol class="sections" data-sortable>
					{rows.map((section, s) => {
						const heading = SECTION_TITLES[section.section];
						return (
							<li class="section" data-id={section.section}>
								<header class="section-head">
									<Handle id={section.section} place={s + 1} label={heading} />
									<h3>{heading}</h3>
									{section.entries.length === 0 && (
										<span class="muted">Nothing here yet: add some in your master template.</span>
									)}
									<Moves label={heading} />
									<label class="switch">
										<input
											type="checkbox"
											name="show"
											value={section.section}
											checked={section.shown}
											aria-label={`Show ${heading}`}
										/>
										<span></span>
									</label>
								</header>
								{section.entries.length > 0 && (
									<ol class="items" data-sortable>
										{section.entries.map((entry, e) => {
											const { title: name, where, when } = describe(section.section, entry.item);
											return (
												<li class="item" data-id={entry.item.id}>
													<div class="item-head">
														<Handle id={entry.item.id} place={e + 1} label={name} />
														<label class="check">
															<input
																type="checkbox"
																name="show"
																value={entry.item.id}
																checked={entry.shown}
																aria-label={`Show ${name}`}
															/>
															<span></span>
														</label>
														<div class="item-title">
															<strong>{name}</strong>
															{where && <span class="muted"> · {where}</span>}
														</div>
														{entry.isNew && (
															<span
																class="badge"
																title="Added to your master template after you last saved this version"
															>
																New
															</span>
														)}
														{when && <span class="dates">{when}</span>}
														<Moves label={name} />
													</div>
													{entry.bullets.length > 0 && (
														<ol class="bullets" data-sortable>
															{entry.bullets.map((bullet, b) => (
																<li class="bullet" data-id={bullet.item.id}>
																	<Handle id={bullet.item.id} place={b + 1} label="this bullet" />
																	<label class="check">
																		<input
																			type="checkbox"
																			name="show"
																			value={bullet.item.id}
																			checked={bullet.shown}
																			aria-label={`Show: ${bullet.item.text}`}
																		/>
																		<span></span>
																	</label>
																	<span class="text">{bullet.item.text}</span>
																	{bullet.isNew && (
																		<span
																			class="badge"
																			title="Added to your master template after you last saved this version"
																		>
																			New
																		</span>
																	)}
																	<Moves label="this bullet" />
																</li>
															))}
														</ol>
													)}
												</li>
											);
										})}
									</ol>
								)}
							</li>
						);
					})}
				</ol>
			</form>

			{version && !isMain && (
				<form method="post" action={`${editPathOf(version)}/delete`} class="card delete">
					<h2>Delete this version</h2>
					<p class="hint">
						Removes {version.company}'s version and its link for good. Your master template isn't
						touched. To hide it for now and keep it, switch it off instead.
					</p>
					<label class="confirm">
						<input type="checkbox" name="confirm" value="1" required /> Yes, delete it
					</label>
					<button type="submit" class="btn danger">
						Delete version
					</button>
				</form>
			)}

			<div class="drawer" id="preview">
				<div class="scrim" data-close></div>
				<aside class="preview">
					<div class="preview-bar">
						<span>Preview (not saved)</span>
						<button type="button" class="btn ghost small" data-close>
							Close
						</button>
					</div>
					<iframe title="Preview of this version"></iframe>
				</aside>
			</div>
		</AdminLayout>
	);
}
```

`src/MasterForm.tsx` is the master template. Each job, project, school, certification, and skill group has its boxes, each bullet has its own, and every list ends with an empty one for adding more. Removing something that a version shows asks first:

```tsx title="src/MasterForm.tsx"
import { AdminLayout, Handle, Moves } from "./AdminLayout.tsx";
import { FIELDS } from "./adminData.ts";
import type { Master } from "./master.ts";
import { type Section, SECTION_TITLES, SECTIONS } from "./resume.ts";

const ADD: Record<Section, string> = {
	work: "a job",
	projects: "a project",
	education: "a school",
	certificates: "a certification",
	skills: "a skill group",
};

// One entry's boxes. `prefix` is its ID, or new-<section> for the empty one.
function Fields({
	section,
	prefix,
	entry,
}: {
	section: Section;
	prefix: string;
	entry?: Record<string, unknown>;
}) {
	return (
		<div class="m-fields">
			{FIELDS[section].map(([key, label], i) => {
				const raw = entry?.[key];
				const value = Array.isArray(raw) ? raw.join(", ") : typeof raw === "string" ? raw : "";
				const long = key === "summary" || key === "description" || key === "keywords";
				const date = /Date$|^date$/.test(key);
				return (
					<label class={long ? "wide" : ""}>
						{label}
						{long ? (
							<textarea name={`${prefix}.${key}`} rows={2}>
								{value}
							</textarea>
						) : (
							<input
								type="text"
								name={`${prefix}.${key}`}
								value={value}
								required={i === 0 && entry !== undefined}
								placeholder={date ? (key === "endDate" ? "Empty: still there" : "2021-03") : ""}
								pattern={date ? "\\d{4}(-\\d{2})?" : undefined}
							/>
						)}
					</label>
				);
			})}
		</div>
	);
}

function Remove({ id, usedIn, label }: { id: string; usedIn?: string[]; label: string }) {
	return (
		<label class="remove">
			<input
				type="checkbox"
				name="remove"
				value={id}
				data-used-in={usedIn?.join(", ")}
				aria-label={`Remove ${label}`}
			/>
			Remove
		</label>
	);
}

// The master template: everything on your resume. Versions pick from it, and
// it's never shown as it is. `usedIn` lists, for each entry and bullet, the
// versions that show it.
export function MasterForm({
	master,
	usedIn,
	saved,
}: {
	master: Master;
	usedIn: Map<string, string[]>;
	saved?: boolean;
}) {
	const b = master.basics;
	const basic = (name: string, label: string, value: string | undefined, required = false) => (
		<label class="field">
			<span>{label}</span>
			<input type="text" name={name} value={value ?? ""} required={required} maxlength={200} />
		</label>
	);
	return (
		<AdminLayout title="Master template" current="/admin/master" name={b.name}>
			<form method="post" action="/admin/master">
				<header class="page-head">
					<div>
						<h1>Master template</h1>
						<p class="sub">
							Everything you've done, every bullet. It's never public: versions pick from it. Reword
							a bullet here and every version that shows it changes with it.
						</p>
					</div>
					<button type="submit" class="btn primary">
						Save
					</button>
				</header>
				{saved && (
					<p class="notice">Saved. Every version that shows what you changed has it now.</p>
				)}

				<section class="card">
					<h3>About you</h3>
					<div class="field-grid">
						{basic("name", "Name", b.name, true)}
						{basic("label", "Headline", b.label)}
						{basic("email", "Email", b.email)}
						{basic("phone", "Phone", b.phone)}
						{basic("city", "City", b.location?.city)}
						{basic("region", "Region", b.location?.region)}
					</div>
					{basic("url", "Website", b.url)}
					<label class="field">
						<span>Summary</span>
						<textarea name="summary" rows={3} maxlength={2000}>
							{b.summary ?? ""}
						</textarea>
					</label>
					<div class="field">
						<span>Profiles (the last row adds one)</span>
						<div class="profiles">
							{[...(b.profiles ?? []), { network: "", url: "" }].map((p) => (
								<>
									<input
										type="text"
										name="profile-network"
										value={p.network}
										placeholder="LinkedIn"
										aria-label="Site"
									/>
									<input
										type="url"
										name="profile-url"
										value={p.url}
										placeholder="https://"
										aria-label="Address"
									/>
								</>
							))}
						</div>
					</div>
				</section>

				{SECTIONS.map((section) => (
					<section class="card m-section">
						<h3>{SECTION_TITLES[section]}</h3>
						<ol class="m-items" data-sortable>
							{master[section].map((entry, e) => {
								const first = (entry as Record<string, unknown>)[FIELDS[section][0][0]];
								const name = typeof first === "string" ? first : "";
								return (
									<li class="m-item" data-id={entry.id}>
										<div class="m-item-head">
											<Handle id={entry.id} place={e + 1} label={name} />
											<strong>{name}</strong>
											<Moves label={name} />
											<Remove id={entry.id} usedIn={usedIn.get(entry.id)} label={name} />
										</div>
										<Fields section={section} prefix={entry.id} entry={entry} />
										{"highlights" in entry && (
											<>
												<ol class="m-bullets" data-sortable>
													{entry.highlights.map((bullet, i) => (
														<li class="m-bullet" data-id={bullet.id}>
															<Handle id={bullet.id} place={i + 1} label="this bullet" />
															<textarea
																name={bullet.id}
																rows={2}
																maxlength={500}
																aria-label="Bullet"
															>
																{bullet.text}
															</textarea>
															<Moves label="this bullet" />
															<Remove
																id={bullet.id}
																usedIn={usedIn.get(bullet.id)}
																label="this bullet"
															/>
														</li>
													))}
												</ol>
												<textarea
													class="new"
													name={`new-${entry.id}`}
													rows={1}
													maxlength={500}
													placeholder="+ Add a bullet"
													aria-label="Add a bullet"
												></textarea>
											</>
										)}
									</li>
								);
							})}
						</ol>
						<details class="m-add">
							<summary>+ Add {ADD[section]}</summary>
							<div class="m-item">
								<Fields section={section} prefix={`new-${section}`} />
							</div>
						</details>
					</section>
				))}
			</form>
		</AdminLayout>
	);
}
```

### The routes

`src/admin.tsx` is the admin page's routes. Before any of them, it checks `ctx.access`, refuses changes sent from any other website, asks your browser not to keep a copy of the page, and reads the master template:

```tsx title="src/admin.tsx"
import { env } from "cloudflare:workers";
import { type Context, Hono } from "hono";
import { csrf } from "hono/csrf";
import {
	asVersion,
	createVersion,
	deleteVersion,
	type Form,
	getVersion,
	layoutFromForm,
	listVersions,
	masterFromForm,
	saveMaster,
	setLive,
	text,
	updateVersion,
	usage,
	type VersionInput,
} from "./adminData.ts";
import { MasterForm } from "./MasterForm.tsx";
import type { Master } from "./master.ts";
import { ResumePage } from "./ResumePage.tsx";
import { isThemeName } from "./themes.ts";
import { VersionForm } from "./VersionForm.tsx";
import { VersionList } from "./VersionList.tsx";
import { getMaster, MAIN, SUBDIRECTORY, tailor, toSubdirectory } from "./versions.ts";

// Every admin page can read the master template from c.var.master.
export type AdminEnv = { Variables: { master: Master } };
export const admin = new Hono<AdminEnv>();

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

// Every admin page needs the master template.
admin.use("*", async (c, next) => {
	const master = await getMaster();
	if (!master) return c.text("Your master template hasn't been imported yet. Ask your agent.", 500);
	c.set("master", master);
	await next();
});

// Reads the version form into what the database stores. The layout can only
// pick from the master template, so nothing new can be added here.
function readForm(master: Master, form: Form): VersionInput {
	const theme = text(form, "theme", 50);
	return {
		company: text(form, "company", 100),
		headline: text(form, "headline", 200),
		summary: text(form, "summary", 2000),
		theme: isThemeName(theme) ? theme : "",
		layout: layoutFromForm(master, form),
		live: text(form, "live", 1) === "1",
	};
}

const parse = (c: Context) => c.req.parseBody({ all: true });

admin.get("/", async (c) =>
	c.html(<VersionList versions={await listVersions()} name={c.var.master.basics.name} />),
);

admin.get("/versions/new", (c) => c.html(<VersionForm master={c.var.master} version={null} />));

admin.post("/versions", async (c) => {
	const master = c.var.master;
	const form = await parse(c);
	const input = readForm(master, form);
	const subdirectory = text(form, "subdirectory", 64) || toSubdirectory(input.company);

	let problem: string | undefined;
	if (!input.company) problem = "Add the company's name.";
	else if (!SUBDIRECTORY.test(subdirectory))
		problem = "Use only lowercase letters, numbers, and hyphens in the address.";
	else if (await getVersion(subdirectory))
		problem = `There's already a version at /resume/${subdirectory}.`;
	if (problem) {
		const draft = asVersion(input, master, null, text(form, "subdirectory", 64));
		return c.html(
			<VersionForm master={master} version={null} draft={draft} error={problem} />,
			400,
		);
	}

	await createVersion(subdirectory, input, master);
	return c.redirect("/admin", 303);
});

// Your main resume and each company's version are edited the same way.
async function editForm(c: Context<AdminEnv>, subdirectory: string) {
	const version = await getVersion(subdirectory);
	if (!version) return c.text("There's no version at that address.", 404);
	return c.html(<VersionForm master={c.var.master} version={version} />);
}

async function saveEdit(c: Context<AdminEnv>, subdirectory: string) {
	const master = c.var.master;
	const version = await getVersion(subdirectory);
	if (!version) return c.text("There's no version at that address.", 404);
	const input = readForm(master, await parse(c));
	if (subdirectory === MAIN) input.company = version.company;
	if (!input.company) {
		const draft = asVersion(input, master, version);
		return c.html(
			<VersionForm
				master={master}
				version={version}
				draft={draft}
				error="Add the company's name."
			/>,
			400,
		);
	}
	await updateVersion(subdirectory, input, master);
	return c.redirect("/admin", 303);
}

// The on/off switch. Off hides the version from everyone and keeps it.
async function switchLive(c: Context<AdminEnv>, subdirectory: string) {
	const version = await getVersion(subdirectory);
	if (!version) return c.text("There's no version at that address.", 404);
	await setLive(subdirectory, text(await parse(c), "live", 1) === "1");
	return c.redirect("/admin", 303);
}

admin.get("/main", (c) => editForm(c, MAIN));
admin.post("/main", (c) => saveEdit(c, MAIN));
admin.post("/main/live", (c) => switchLive(c, MAIN));
admin.get("/versions/:subdirectory", (c) => editForm(c, c.req.param("subdirectory")));
admin.post("/versions/:subdirectory", (c) => saveEdit(c, c.req.param("subdirectory")));
admin.post("/versions/:subdirectory/live", (c) => switchLive(c, c.req.param("subdirectory")));

// Deletes a company's version for good, once you've ticked the box to say so.
// Your main resume has no delete: switch it off instead.
admin.post("/versions/:subdirectory/delete", async (c) => {
	const version = await getVersion(c.req.param("subdirectory"));
	if (!version || version.subdirectory === MAIN) {
		return c.text("There's no version at that address.", 404);
	}
	if (text(await parse(c), "confirm", 1) !== "1") {
		const error = "Tick “Yes, delete it” to delete this version.";
		return c.html(<VersionForm master={c.var.master} version={version} error={error} />, 400);
	}
	await deleteVersion(version.subdirectory);
	return c.redirect("/admin", 303);
});

// The preview: the version form as it is right now, as a page. Nothing is saved.
admin.post("/preview", async (c) => {
	const master = c.var.master;
	const input = readForm(master, await parse(c));
	const tailored = tailor(master, asVersion(input, master, null));
	return c.html(
		<ResumePage resume={tailored.resume} order={tailored.order} theme={tailored.theme} />,
	);
});

admin.get("/master", async (c) =>
	c.html(
		<MasterForm
			master={c.var.master}
			usedIn={usage(await listVersions())}
			saved={c.req.query("saved") === "1"}
		/>,
	),
);

admin.post("/master", async (c) => {
	await saveMaster(masterFromForm(c.var.master, await parse(c)));
	return c.redirect("/admin/master?saved=1", 303);
});
```

There are two ways to take a version down. Turning it off hides it from everyone and keeps it, so you can turn it back on later. Deleting it, at the bottom of its page, removes it for good: you tick "Yes, delete it" first, so one stray click can't do it. Your main resume can only be turned off, never deleted. Either way, your master template isn't touched.

`src/index.tsx` swaps the placeholder `/admin` page for the real one: one import and one `app.route` line. Everything else stays the same:

```tsx title="src/index.tsx"
import { type Context, Hono } from "hono";
import { admin } from "./admin.tsx";
import { NotFoundPage } from "./NotFoundPage.tsx";
import { ResumePage } from "./ResumePage.tsx";
import { isThemeName } from "./themes.ts";
import { findLiveVersion, getMaster, MAIN, SUBDIRECTORY, tailor } from "./versions.ts";

const app = new Hono();

// Ask search engines not to list any page this Worker serves.
app.use("*", async (c, next) => {
	await next();
	c.header("X-Robots-Tag", "noindex, nofollow");
});

// Shows a live version, or "Not found" if it's switched off or doesn't exist.
async function show(c: Context, subdirectory: string, theme?: string) {
	const version = await findLiveVersion(subdirectory);
	const master = version && (await getMaster());
	if (!version || !master) return c.html(<NotFoundPage />, 404);

	const tailored = tailor(master, version);
	return c.html(
		<ResumePage
			resume={tailored.resume}
			order={tailored.order}
			theme={isThemeName(theme) ? theme : tailored.theme}
		/>,
	);
}

// Your main resume. Add ?theme=modern (or another theme's name) to preview a look.
app.get("/resume", (c) => show(c, MAIN, c.req.query("theme")));

// A company's version, like /resume/acme.
app.get("/resume/:subdirectory", (c) => {
	const subdirectory = c.req.param("subdirectory");
	if (!SUBDIRECTORY.test(subdirectory)) return c.html(<NotFoundPage />, 404);
	return show(c, subdirectory);
});

// Your admin page. Cloudflare Access asks for sign-in before a request gets
// here, and admin.tsx checks that it did.
app.route("/admin", admin);

// The home page sends visitors to your main resume, or says "Not found" while
// it's switched off. On a domain shared with a site, routes never send the
// home page here, so this only answers on workers.dev.
app.get("/", async (c) =>
	(await findLiveVersion(MAIN)) ? c.redirect("/resume") : c.html(<NotFoundPage />, 404),
);

export default app;
```

## Test it

The tests check both sides. Without Access, every admin address is refused, including a made-up Access header and other spellings of `/admin`. Signed in, the switch hides a version and keeps it, deleting a version only works once you've ticked the box and never deletes your main resume, a form from another website is refused, versions save only what's in your master template and in your order, the preview saves nothing, and a reworded bullet shows everywhere while a new one stays hidden until you pick it:

```ts title="test/admin.test.ts"
import { createExecutionContext } from "cloudflare:test";
import { env, exports } from "cloudflare:workers";
import { describe, expect, it } from "vite-plus/test";
import app from "../src/index.tsx";
import type { Layout, Master } from "../src/master.ts";
import type { Version } from "../src/versions.ts";
import { escapeHtml } from "./html.ts";
import { master } from "./seed.ts";

const site = "https://example.com";
const [acme, brightside] = master.work;

// A request that Cloudflare Access signed in, as the admin app (or another one).
async function signedIn(path: string, init: RequestInit = {}, aud: string = env.ADMIN_AUD) {
	const ctx = createExecutionContext();
	Object.defineProperty(ctx, "access", {
		value: { aud, getIdentity: async () => ({ email: "you@example.com" }) },
	});
	return app.fetch(new Request(site + path, { redirect: "manual", ...init }), env, ctx);
}

// A form sent from the admin page itself. A list sends the name once per value.
function post(path: string, fields: Record<string, string | string[]>, origin = site) {
	const body = new URLSearchParams();
	for (const [name, value] of Object.entries(fields)) {
		for (const v of Array.isArray(value) ? value : [value]) body.append(name, v);
	}
	return signedIn(path, {
		method: "POST",
		headers: { Origin: origin, "Content-Type": "application/x-www-form-urlencoded" },
		body,
	});
}

function getRow(subdirectory: string) {
	return env.DB.prepare("SELECT * FROM versions WHERE subdirectory = ?")
		.bind(subdirectory)
		.first<Version>();
}

async function savedMaster(): Promise<Master> {
	const row = await env.DB.prepare("SELECT resume FROM master").first<{ resume: string }>();
	return JSON.parse(row!.resume);
}

async function page(path: string) {
	return (await exports.default.fetch(site + path)).text();
}

async function addAcme() {
	await env.DB.prepare(
		"INSERT INTO versions (subdirectory, company, layout, known) VALUES ('acme', 'Acme', '[]', '[]')",
	).run();
}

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
		const response = await exports.default.fetch(`${site}/admin/main/live`, {
			method: "POST",
			headers: { Origin: site, "Content-Type": "application/x-www-form-urlencoded" },
			body: "live=0",
		});
		expect(response.status).toBe(403);
		expect((await getRow(""))?.live).toBe(1);
	});

	it("refuses other spellings of the address", async () => {
		for (const path of [
			"/%61dmin",
			"/admin/",
			"/admin/master",
			"/admin/main",
			"/admin/versions/new",
		]) {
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
	it("lists your versions, main resume first", async () => {
		await addAcme();
		const response = await signedIn("/admin");
		expect(response.status).toBe(200);
		expect(response.headers.get("cache-control")).toBe("no-store");
		const html = await response.text();
		expect(html.indexOf("Main resume")).toBeLessThan(html.indexOf("/resume/acme"));
	});

	it("turns a version off without deleting it, main resume included", async () => {
		await addAcme();
		expect((await post("/admin/versions/acme/live", { live: "0" })).status).toBe(303);
		expect((await getRow("acme"))?.live).toBe(0);
		expect((await exports.default.fetch(`${site}/resume/acme`)).status).toBe(404);

		await post("/admin/main/live", { live: "0" });
		expect((await exports.default.fetch(`${site}/resume`)).status).toBe(404);
		await post("/admin/main/live", { live: "1" });
		expect((await exports.default.fetch(`${site}/resume`)).status).toBe(200);
	});

	it("deletes a company's version once you tick the box, never your main resume", async () => {
		await addAcme();
		expect((await post("/admin/versions/acme/delete", {})).status).toBe(400);
		expect(await getRow("acme")).not.toBeNull();

		expect((await post("/admin/versions/acme/delete", { confirm: "1" })).status).toBe(303);
		expect(await getRow("acme")).toBeNull();
		expect((await exports.default.fetch(`${site}/resume/acme`)).status).toBe(404);

		expect((await post("/admin/main/delete", { confirm: "1" })).status).toBe(404);
		expect((await post("/admin/versions//delete", { confirm: "1" })).status).toBe(404);
		expect(await getRow("")).not.toBeNull();
	});

	it("refuses a form sent from another website", async () => {
		const response = await post("/admin/main/live", { live: "0" }, "https://evil.example");
		expect(response.status).toBe(403);
		expect((await getRow(""))?.live).toBe(1);
	});

	it("adds a version with what you ticked, in the order you numbered", async () => {
		const response = await post("/admin/versions", {
			company: "Globex Corp",
			headline: "Designer for logistics tools",
			show: [
				"work",
				"skills",
				brightside!.id,
				acme!.id,
				acme!.highlights[1]!.id,
				master.skills[0]!.id,
			],
			"pos-skills": "1",
			"pos-work": "2",
			[`pos-${brightside!.id}`]: "1",
			[`pos-${acme!.id}`]: "2",
			live: "1",
		});
		expect(response.status).toBe(303);

		const row = await getRow("globex-corp");
		expect(row?.company).toBe("Globex Corp");
		expect(JSON.parse(row!.layout)).toEqual([
			{ section: "skills", entries: [{ id: master.skills[0]!.id }] },
			{
				section: "work",
				entries: [
					{ id: brightside!.id, bullets: [] },
					{ id: acme!.id, bullets: [acme!.highlights[1]!.id] },
				],
			},
		] satisfies Layout);

		const html = await page("/resume/globex-corp");
		expect(html).toContain("Designer for logistics tools");
		expect(html).toContain(escapeHtml(acme!.highlights[1]!.text));
		expect(html).not.toContain(escapeHtml(acme!.highlights[0]!.text));
		expect(html.indexOf("Skills")).toBeLessThan(html.indexOf("Experience"));
	});

	it("never picks something that isn't in the master template", async () => {
		await post("/admin/versions", { company: "Initech", show: ["work", acme!.id, "made-up"] });
		const layout: Layout = JSON.parse((await getRow("initech"))!.layout);
		expect(JSON.stringify(layout)).not.toContain("made-up");
	});

	it("won't reuse an address or accept a bad one", async () => {
		await addAcme();
		expect((await post("/admin/versions", { company: "Acme" })).status).toBe(400);
		expect(
			(await post("/admin/versions", { company: "Acme", subdirectory: "../acme" })).status,
		).toBe(400);
		expect((await post("/admin/versions", { company: "" })).status).toBe(400);
	});

	it("saves edits to your main resume", async () => {
		const response = await post("/admin/main", {
			company: "Something else",
			summary: "Edited summary.",
			show: ["work", acme!.id, acme!.highlights[0]!.id],
			live: "1",
		});
		expect(response.status).toBe(303);
		expect((await getRow(""))?.company).toBe("Main resume");
		const html = await page("/resume");
		expect(html).toContain("Edited summary.");
		expect(html).not.toContain(escapeHtml(brightside!.name));
		const form = await (await signedIn("/admin/main")).text();
		expect(form).toContain(">Edited summary.</textarea>");
	});

	it("previews the form without saving it", async () => {
		const response = await post("/admin/preview", {
			company: "Acme",
			headline: "Just a preview",
			show: ["work", acme!.id],
		});
		expect(await response.text()).toContain("Just a preview");
		expect(await getRow("acme")).toBeNull();
	});

	it("shows what you typed as text, not as page code", async () => {
		await post("/admin/versions", { company: "<script>alert(1)</script>", subdirectory: "x" });
		const html = await (await signedIn("/admin")).text();
		expect(html).not.toContain("<script>alert(1)</script>");
		expect(html).toContain("&lt;script&gt;");
	});
});

describe("the master template", () => {
	it("rewords a bullet everywhere it's shown, keeping its ID", async () => {
		const bullet = acme!.highlights[0]!;
		const response = await post("/admin/master", { [bullet.id]: "Reworded bullet." });
		expect(response.status).toBe(303);
		expect((await savedMaster()).work[0]!.highlights[0]).toEqual({
			id: bullet.id,
			text: "Reworded bullet.",
		});
		expect(await page("/resume")).toContain("Reworded bullet.");
	});

	it("adds a bullet that versions don't show until you tick it", async () => {
		await post("/admin/master", { [`new-${acme!.id}`]: ["A brand new bullet.", ""] });
		const added = (await savedMaster()).work[0]!.highlights.at(-1)!;
		expect(added.text).toBe("A brand new bullet.");
		expect(await page("/resume")).not.toContain("A brand new bullet.");

		const form = await (await signedIn("/admin/main")).text();
		expect(form).toContain("A brand new bullet.");
		expect(form).toContain(">New<");
	});

	it("adds an entry from the empty row, and removes one", async () => {
		await post("/admin/master", {
			"new-certificates.name": "Certified Usability Analyst",
			"new-certificates.date": "2022",
			remove: brightside!.id,
		});
		const saved = await savedMaster();
		expect(saved.certificates).toMatchObject([
			{ name: "Certified Usability Analyst", date: "2022" },
		]);
		expect(saved.work.map((j) => j.id)).toEqual([acme!.id]);
		expect(await page("/resume")).not.toContain(escapeHtml(brightside!.name));
	});

	it("keeps a required box and a real date when they're left wrong", async () => {
		await post("/admin/master", {
			[`${acme!.id}.position`]: "",
			[`${acme!.id}.startDate`]: "last spring",
		});
		const job = (await savedMaster()).work[0]!;
		expect(job.position).toBe(acme!.position);
		expect(job.startDate).toBeUndefined();
	});

	it("reorders entries and bullets by their numbers", async () => {
		const [first, second] = acme!.highlights;
		await post("/admin/master", {
			[`pos-${acme!.id}`]: "2",
			[`pos-${brightside!.id}`]: "1",
			[`pos-${first!.id}`]: "2",
			[`pos-${second!.id}`]: "1",
		});
		const saved = await savedMaster();
		expect(saved.work.map((j) => j.id)).toEqual([brightside!.id, acme!.id]);
		expect(saved.work[1]!.highlights.map((b) => b.id)).toEqual([second!.id, first!.id]);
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
- Optional: in the Zero Trust dashboard, find **Resume admin** under **Access** > **Applications**, and its "Only me" rule.
- Turn your company's version off. Open its link in the private window, then turn it back on.
- Edit your company's version: move a bullet up, press Preview, then Save, and reload the version's link.
- In the master template, reword one of your bullets, save, and reload the version's link again.
- Add a version for a made-up company called "Test" (leave its address empty), then delete it from the bottom of its page.

## Check it works

- Without signing in, `/admin` at each of your addresses shows the sign-in page.
- Signed in, `/admin` lists your main resume and your versions.
- A version you turn off shows "Not found" to everyone and is still in your list. Turned back on, its link works again.
- What you pick and reorder in a version shows on its page.
- A bullet you reword in the master template changes in every version that shows it.
- A version you delete is gone from your list, and its link shows "Not found".
