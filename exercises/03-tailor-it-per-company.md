---
description: "Move your resume into a Cloudflare D1 database as a master template, and publish a version of it for one company at its own subdirectory, like yourdomain/resume/acme."
agent-instructions: |
  Teach, don't just report. The student builds with AI tools but may never
  have touched DNS, domains, or servers. Before each change, talk them
  through it in this order, in plain conversational sentences:

  1. What you're about to set up, in one sentence. "Next, we're going to
     give your resume a version for Acme."
  2. The idea behind it, the first time it comes up, in a sentence or two
     with an everyday comparison. "Your resume is moving into Cloudflare
     D1, Cloudflare's database. A database is like a spreadsheet that
     lives right next to your Worker. Your whole resume goes in one row,
     and each version is a row that says which parts of it to show."
  3. What this specific change does, in those same plain words. "This adds Acme's
     row: your new headline, and the three highlights you picked, in your
     order."
  4. Then ask for their OK, and wait for it.

  Leave record types, IP addresses, file names, and setting names out of
  what you say unless the student asks. Offer them instead ("want the
  technical details?"). Don't send a change list like "Added a D1
  binding, created migration 0001, applied it remotely". Say "Your
  resume now lives in your D1 database, and it's ready for its first
  company version." You write and run everything. The student only does
  what has to be theirs: picking the company, its address, the headline,
  and what to feature.

  Do name the Cloudflare product when it first comes up, in plain words
  ("Cloudflare D1, Cloudflare's database", "Cloudflare Access", "R2,
  Cloudflare's file storage"): learning Cloudflare is part of the course.

  Stay on the course. Mention a problem outside it (an error on their
  existing site, say) once, with whether this course caused it, and: "When
  you're done with this Dev School course, ask your agent to look into
  this." Don't offer to investigate now, unless it blocks this exercise.

  This builds on the project from "Publish your resume". Read its
  `AGENTS.md` for where the resume lives and keep that as it is. Routes on a
  shared site already cover `/resume/<company>`, so nothing changes there.
  Always say "subdirectory" for the part after `/resume/`, never "slug".

  Two new ideas, each explained once, in plain words: the master template
  (the whole resume, kept in the database, never shown as it is) and a
  version (a list of what to show from it, in order). The main resume at
  `/resume` is a version too: the one that shows everything. Never show
  the student IDs; talk about "your second Acme highlight", not `3f9a1c2e`.

  Choices that are the student's, asked one at a time and waited for:
  - The first company. Suggest one they named in the interview, or
    another they're actually applying to.
  - Its subdirectory. Default to the company name made into an address
    (`toSubdirectory`: "Acme Analytics" becomes `acme-analytics`). They can
    shorten it (`acme`). When you suggest it, also say: if they might apply
    for more than one role at this company, add the role, like
    `acme-designer`, so each role can have its own version. It also makes
    the address harder to guess than the company name alone. Let them
    choose; either is fine.
  - The headline under their name. They can keep their own or write a new
    one. This and the summary are the only text a version can replace:
    don't write it for them, but you can offer two or three short options
    built only from words and facts already in their resume.
  - What to show, and in what order: which sections, which jobs (and
    other entries), and which highlights of each job. Show them the list
    from their resume to pick from. Default to everything, in the
    resume's order, and ask what to leave out or move up.
  - The theme, if they kept more than one in "Publish your resume".

  Redraw the picture from "Publish your resume", adding only one piece:
  D1, holding the master template and the versions, feeding the Worker.

  The order of things matters. Deploy first (it creates the database),
  then apply the migration
  (`cf d1 migrations apply <database id> < /dev/null`), then import the
  master template right away with
  `cf d1 query <database id> --batch "$(node scripts/import-resume.ts)"`.
  Until the migration is applied, `/resume` returns a 500 (no tables yet),
  and until the import is done it shows "Not found" (the main resume is a
  row the import adds), so don't stop between these steps. Save
  `/resume`'s HTML before the first deploy, fetch it afterwards, and
  confirm the resume reads exactly as before. Importing
  twice fails on purpose: the master template is already there.

  Then add the version with `cf d1 query <database id> --sql "INSERT ..."
  --params ...`, always with `?` placeholders, never by pasting values into
  the SQL. Build its `layout` JSON yourself from their picks, using the IDs
  in the master template (read it with `cf d1 query <database id> --sql
  "SELECT resume FROM master"`): one entry per section to show, in order,
  each listing its entries by `id` in order, and for jobs and projects the
  `bullets` to show by ID, in order. Anything left out is hidden. Set
  `known` to every ID in the master template, as a JSON list.

  If "Publish your resume" added fields to `resume.json` that aren't in
  the body's example (bullets grouped under subheadings, say), extend
  `Resume`, `Master`, `fromResume`, and `build` so a version can pick
  from those too, and add a test for it, rather than squeezing the resume
  into the example's shape. Do it before the import.

  From now on the resume lives in the database. Add to the project's
  `AGENTS.md` that `src/resume.json` was only the starting point (and the
  tests' sample resume): editing it changes nothing on the site. Until the
  admin page in the next exercise, if the student wants to change their
  resume's wording, they give you the exact words and you put them in the
  master template (read it, change only those words, write it back with
  `UPDATE master SET resume = ?, updated_at = datetime('now') WHERE id = 1`),
  keeping every ID as it is. Never reword anything yourself.

  `cf d1 migrations apply` asks "continue?" and, with no person at the
  keyboard (stdin closed), answers yes by itself. That's expected; don't
  stop to ask about it.

  Do "Set up your local copy" as the body describes, and add its commands
  to the project's `AGENTS.md`. `cf d1 query` has no local version; the
  local explorer endpoint is the way in.

  Add the D1 database (its name and ID) to the project's `AGENTS.md` list
  of Cloudflare resources. Note there that deleting the database deletes the master template,
  which from the next exercise on can hold edits that aren't in
  `resume.json`. When starting over, offer to save it first: write the
  output of `cf d1 query <database id> --sql "SELECT resume FROM master"`
  to a file in the project folder, and tell the student where it is.

  Predict, then try: before you open `/resume/nobody` (or any company they
  haven't made), ask "What do you think someone sees if they type in a
  company you haven't made a version for?" and wait. Then fetch it
  together.

  Be honest about privacy, as the body's "Who can see it" does. Ask one
  scenario question and wait: "Say you send your Acme link to Acme, and
  their recruiter wonders what you sent Globex. What could they try?"
  (Typing `/resume/globex`, since subdirectories are company names.) Then
  explain that's why the next exercise adds an on/off switch.

  Try-it before the check: have the student open their company's link and
  `/resume` side by side and point out what's different.

  Completion waits on "Check it works". Confirm the deployed version is the
  one serving (`cf workers deployments list --worker <name> --per-page 1`
  matches the deploy's version ID). Then YOU fetch: `/resume/<subdirectory>`
  returns 200 with their headline and their picks in their order;
  `/resume/nobody` returns 404; `/resume` shows everything, as before;
  on a domain of its own, `/` still redirects to `/resume`.
  Confirm the rows with `cf d1 query <database id> --sql "SELECT
  subdirectory, company, live FROM versions"`: the main resume (an empty
  subdirectory) and their company. Don't take the student's word for it.

  Then move on to "Build your admin page".
---

# Tailor it per company

Different jobs care about different parts of your experience. A design role at a data company wants your dashboard work up front; a health-tech company wants the patient app. In this exercise you'll publish a version of your resume for one company, at its own subdirectory like `yourdomain/resume/acme`, without copying your resume.

A version changes how your resume is presented, never what's in it:

| A version can | A version can't |
| --- | --- |
| Replace the headline under your name | Add a job, a skill, or a highlight that isn't in your resume |
| Replace your summary | Change your dates, titles, or companies |
| Choose which sections, jobs, and highlights to show, and their order | |
| Use a different theme | |

`/resume` stays your full resume, exactly as it is.

## How it works

Your resume moves into a database, where it becomes your **master template**: everything you've done, every bullet, with a label (an ID) on each entry (a job, a degree, a skill group...) and each bullet. The master template itself is never shown to anyone.

A **version** is a short list of what to show from the master template, in order: these sections, these jobs, these bullets. Your main resume at `/resume` is a version too, the one that shows everything. When someone opens `/resume/acme`, the Worker looks up the `acme` version, picks those parts out of the master template, and builds the page:

```text
visitor ──▶ yourdomain/resume/acme ──▶ Cloudflare ──▶ your Worker ──▶ Acme's page
                                                           ▲
                                     D1: your master template + the "acme" version
```

Because versions point at labels rather than copying your words, a bullet you reword later changes in every version that shows it. In the next exercise you'll get a page where you can do that yourself.

The database is [D1](https://developers.cloudflare.com/d1/), Cloudflare's SQL database. Think of it as a spreadsheet that lives next to your Worker. Your Worker reaches it through a [binding](https://developers.cloudflare.com/workers/runtime-apis/bindings/), a connection Cloudflare sets up for it, so there's no password in your code.

## Add the database

Your agent adds a database binding called `DB` to `cloudflare.config.ts`:

```ts
env: {
	DB: bindings.d1(),
},
```

The first deploy creates the database for you, named after your Worker (`resume-db`). After that, your agent adds its ID to the binding, so local development knows which database it is, and deploys again so the live Worker's settings match the file:

```ts title="cloudflare.config.ts"
import { bindings, defineConfig } from "cf/config";
import * as entrypoint from "./src/index.tsx" with { type: "cf-worker" };

export default defineConfig({
	worker: {
		name: "resume",
		compatibilityDate: "2026-12-07",
		entrypoint,
		workersDev: true,
		domains: ["janedoe.dev"],
		env: {
			DB: bindings.d1({ id: "<your database id>" }),
		},
	},
});
```

Keep `domains` or `triggers` as they were in "Claim your domain". Then your agent regenerates the project's types, so the code knows about `DB`:

```sh
cf workers types
```

## Describe the tables

The tables are written as a [migration](https://developers.cloudflare.com/d1/reference/migrations/): a numbered file of instructions for setting up the database. Migrations run in order, each one only once, so you can add a column later without losing what's already there.

```sh
cf d1 migrations create "create versions"
```

```sql title="migrations/0001_create_versions.sql"
-- Your master template: your whole resume, with an ID on every entry and
-- bullet. There's only ever one row, and it's never shown as it is.
CREATE TABLE master (
  id INTEGER PRIMARY KEY CHECK (id = 1),
  -- JSON: your resume, with the IDs.
  resume TEXT NOT NULL,
  updated_at TEXT NOT NULL DEFAULT (datetime('now'))
);

-- One row per version: your main resume, and one for each company.
CREATE TABLE versions (
  -- The part of the address after /resume/, like "acme" in /resume/acme.
  -- Empty for your main resume, at /resume.
  subdirectory TEXT PRIMARY KEY,
  -- The company's name, or "Main resume".
  company TEXT NOT NULL,
  -- Replaces the title under your name. Empty means "use the master template's".
  headline TEXT,
  -- Replaces your summary. Empty means "use the master template's".
  summary TEXT,
  -- Which theme this version uses. Empty means the site's default.
  theme TEXT,
  -- JSON: which sections, entries, and bullets to show, in order, by ID.
  layout TEXT NOT NULL,
  -- JSON: every ID the master template had when this version was last saved.
  -- Anything added to the master template after that is new to this version.
  known TEXT NOT NULL DEFAULT '[]',
  -- 1 means anyone with the link can see it, 0 means it's switched off.
  live INTEGER NOT NULL DEFAULT 1,
  created_at TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at TEXT NOT NULL DEFAULT (datetime('now'))
);
```

- `master` has one row: your whole resume, as JSON.
- `versions` has one row per version. Your main resume is the row with an empty subdirectory. `layout` is the list of what to show, by ID.
- `known` is for the next exercise: when you add a bullet to your master template later, each version can tell it's new, and keeps it hidden until you pick it.
- `live` is for the next exercise's on/off switch. Every version starts out on.

## Bring your resume in

`src/master.ts` turns `resume.json` into a master template, giving every entry and bullet an ID, and builds a version's resume from a layout. `build` only picks from the master template: if a layout names an ID that isn't there, it's skipped, so a version can never show something you didn't write.

```ts title="src/master.ts"
import { type Resume, type Section, SECTIONS } from "./resume.ts";

// Your master template: everything on your resume, with an ID on every entry
// (a job, a project, a degree...) and every bullet, so versions can pick them
// by ID. Reword a bullet and every version that shows it changes with it.
// The master template itself is never shown to anyone.

export interface Bullet {
	id: string;
	text: string;
}

type Entry<S extends Section> = NonNullable<Resume[S]>[number];
type WithId<T> = T & { id: string };
type WithBullets<T> = Omit<T, "highlights"> & { id: string; highlights: Bullet[] };

export interface Master {
	basics: Resume["basics"];
	work: WithBullets<Entry<"work">>[];
	projects: WithBullets<Entry<"projects">>[];
	education: WithId<Entry<"education">>[];
	certificates: WithId<Entry<"certificates">>[];
	skills: WithId<Entry<"skills">>[];
}

// What a version shows: which sections, which entries in each, and for jobs
// and projects, which bullets. All in the order they appear on the page.
export type Layout = { section: Section; entries: { id: string; bullets?: string[] }[] }[];

// A short random ID, like "3f9a1c2e".
export function newId(): string {
	return crypto.randomUUID().slice(0, 8);
}

// Turns resume.json into a master template, giving everything an ID.
export function fromResume(resume: Resume): Master {
	const bullets = (highlights: string[] = []) => highlights.map((text) => ({ id: newId(), text }));
	return {
		basics: resume.basics,
		work: (resume.work ?? []).map((job) => ({
			...job,
			id: newId(),
			highlights: bullets(job.highlights),
		})),
		projects: (resume.projects ?? []).map((project) => ({
			...project,
			id: newId(),
			highlights: bullets(project.highlights),
		})),
		education: (resume.education ?? []).map((e) => ({ ...e, id: newId() })),
		certificates: (resume.certificates ?? []).map((c) => ({ ...c, id: newId() })),
		skills: (resume.skills ?? []).map((s) => ({ ...s, id: newId() })),
	};
}

// A layout that shows everything in the master template, in its own order.
export function everything(master: Master): Layout {
	return SECTIONS.map((section) => ({
		section,
		entries: master[section].map((entry) => ({
			id: entry.id,
			...("highlights" in entry && { bullets: entry.highlights.map((b) => b.id) }),
		})),
	}));
}

// Every ID in the master template: entries and bullets.
export function idsIn(master: Master): string[] {
	return SECTIONS.flatMap((section) =>
		master[section].flatMap((entry) => [
			entry.id,
			...("highlights" in entry ? entry.highlights.map((b) => b.id) : []),
		]),
	);
}

// Builds the resume a layout describes, ready for the page, and the order of
// its sections. It can only pick from the master template: an ID that isn't
// there is skipped, so a version can never show something you didn't write.
export function build(master: Master, layout: Layout): { resume: Resume; order: Section[] } {
	const resume: Resume = { basics: master.basics };
	const order: Section[] = [];

	for (const { section, entries } of Array.isArray(layout) ? layout : []) {
		if (!SECTIONS.includes(section) || order.includes(section)) continue;
		order.push(section);
		const shown = Array.isArray(entries) ? entries : [];
		if (section === "work") resume.work = withBullets(master.work, shown);
		if (section === "projects") resume.projects = withBullets(master.projects, shown);
		if (section === "education") resume.education = plain(master.education, shown);
		if (section === "certificates") resume.certificates = plain(master.certificates, shown);
		if (section === "skills") resume.skills = plain(master.skills, shown);
	}
	return { resume, order };
}

type Shown = Layout[number]["entries"];

// The entries a layout names, in its order, each one once.
function pick<T extends { id: string }>(items: T[], shown: Shown) {
	const seen = new Set<string>();
	return shown.flatMap((s) => {
		const item = items.find((i) => i.id === s?.id);
		if (!item || seen.has(item.id)) return [];
		seen.add(item.id);
		return [{ item, bullets: Array.isArray(s.bullets) ? s.bullets : [] }];
	});
}

function plain<T extends { id: string }>(items: T[], shown: Shown): T[] {
	return pick(items, shown).map(({ item }) => item);
}

// Jobs and projects, with only the bullets the layout picked, in its order.
function withBullets<T extends { id: string; highlights: Bullet[] }>(items: T[], shown: Shown) {
	return pick(items, shown).map(({ item, bullets }) => ({
		...item,
		highlights: [...new Set(bullets)].flatMap(
			(b) => item.highlights.find((h) => h.id === b)?.text ?? [],
		),
	}));
}
```

`scripts/import-resume.ts` copies `resume.json` into the database once, and sets up your main resume to show all of it:

```ts title="scripts/import-resume.ts"
// Copies resume.json into the database as your master template, and sets up
// your main resume at /resume to show all of it. It prints the database
// commands; your agent runs them once, with:
//   cf d1 query <database id> --batch "$(node scripts/import-resume.ts)"
// Running it again does nothing: the master template is already there.
import { everything, fromResume, idsIn } from "../src/master.ts";
import { resume } from "../src/resume.ts";

const master = fromResume(resume);

console.log(
	JSON.stringify([
		{
			sql: "INSERT INTO master (id, resume) VALUES (1, ?)",
			params: [JSON.stringify(master)],
		},
		{
			sql: "INSERT INTO versions (subdirectory, company, layout, known) VALUES ('', 'Main resume', ?, ?)",
			params: [JSON.stringify(everything(master)), JSON.stringify(idsIn(master))],
		},
	]),
);
```

Your agent adds `scripts` to the folders the typecheck covers, in `tsconfig.json`:

```json
"include": ["src", "test", "scripts", "cloudflare.config.ts", ".cloudflare/types"]
```

After the import, `resume.json` stays in the project as the starting point and the tests' sample resume, but the site no longer reads it: your resume lives in the database. Changing `resume.json` changes nothing on your site.

## Build a version

`src/versions.ts` finds a live version, reads the master template, and puts the two together. A version's own headline and summary replace the master template's, if it has them:

```ts title="src/versions.ts"
import { env } from "cloudflare:workers";
import { build, type Layout, type Master } from "./master.ts";
import type { Resume, Section } from "./resume.ts";
import { isThemeName, site, type ThemeName } from "./themes.ts";

// One row of the versions table.
export interface Version {
	subdirectory: string;
	company: string;
	headline: string | null;
	summary: string | null;
	theme: string | null;
	layout: string;
	known: string;
	live: number;
	created_at: string;
	updated_at: string;
}

// Your main resume's subdirectory: none. It lives at /resume itself.
export const MAIN = "";

// Subdirectories are lowercase letters, numbers, and hyphens: "acme", "acme-analytics".
export const SUBDIRECTORY = /^[a-z0-9]+(?:-[a-z0-9]+)*$/;

// "Acme Analytics, Inc." -> "acme-analytics-inc"
export function toSubdirectory(company: string): string {
	return company
		.toLowerCase()
		.normalize("NFKD")
		.replace(/[^a-z0-9]+/g, "-")
		.replace(/^-+|-+$/g, "")
		.slice(0, 64)
		.replace(/-+$/, "");
}

// The master template, or null before it's been imported.
export async function getMaster(): Promise<Master | null> {
	const row = await env.DB.prepare("SELECT resume FROM master WHERE id = 1").first<{
		resume: string;
	}>();
	return row ? (parseJson<Master>(row.resume) ?? null) : null;
}

// A live version, or null if there isn't one at that subdirectory.
// MAIN finds your main resume.
export async function findLiveVersion(subdirectory: string): Promise<Version | null> {
	return env.DB.prepare("SELECT * FROM versions WHERE subdirectory = ? AND live = 1")
		.bind(subdirectory)
		.first<Version>();
}

// Reads a JSON column, or gives undefined if it's empty or broken.
export function parseJson<T>(text: string | null): T | undefined {
	if (!text) return undefined;
	try {
		return JSON.parse(text) as T;
	} catch {
		return undefined;
	}
}

// Builds a version of your resume from the master template: the sections,
// entries, and bullets it picked, in its order, with its own headline and
// summary if it has them.
export function tailor(
	master: Master,
	version: Version,
): { resume: Resume; order: Section[]; theme: ThemeName } {
	const { resume, order } = build(master, parseJson<Layout>(version.layout) ?? []);
	resume.basics = {
		...resume.basics,
		label: version.headline || resume.basics.label,
		summary: version.summary || resume.basics.summary,
	};
	const theme = version.theme ?? undefined;
	return { resume, order, theme: isThemeName(theme) ? theme : site.defaultTheme };
}
```

Anyone who types an address with no live version behind it gets the same plain page. It doesn't say whether a version never existed or is switched off:

```tsx title="src/NotFoundPage.tsx"
import { raw } from "hono/html";

// What anyone sees at an address with no live resume behind it. It says the
// same thing whether a version never existed or is switched off.
export function NotFoundPage() {
	return (
		<>
			{raw("<!DOCTYPE html>")}
			<html lang="en">
				<head>
					<meta charset="utf-8" />
					<meta name="viewport" content="width=device-width, initial-scale=1" />
					<meta name="robots" content="noindex, nofollow" />
					<title>Not found</title>
				</head>
				<body style="font-family:system-ui,sans-serif;max-width:32rem;margin:4rem auto;padding:0 1.25rem">
					<h1>Not found</h1>
					<p>There's no resume at this address.</p>
				</body>
			</html>
		</>
	);
}
```

`src/index.tsx` now builds `/resume` from your main resume's version, and gets a route for `/resume/<subdirectory>`. The home page now sends visitors to your main resume only while it's on:

```tsx title="src/index.tsx"
import { type Context, Hono } from "hono";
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

// The home page sends visitors to your main resume, or says "Not found" while
// it's switched off. On a domain shared with a site, routes never send the
// home page here, so this only answers on workers.dev.
app.get("/", async (c) =>
	(await findLiveVersion(MAIN)) ? c.redirect("/resume") : c.html(<NotFoundPage />, 404),
);

export default app;
```

## Test it

The tests run against a local copy of the database with the same tables, with the sample resume imported before each test, the way the import script does it. They check a company's version, that nothing outside the master template ever shows up, that the main resume shows everything, and that an unknown or switched-off version gets a 404.

The test setup hands the migrations to the tests and applies them before each run:

```ts title="vitest.config.ts"
import { cloudflareTest, readD1Migrations } from "@cloudflare/vitest-plugin";
import { defineConfig } from "vite-plus";

export default defineConfig({
	plugins: [
		cloudflareTest(async () => ({
			config: true,
			// Hand the database migrations to the tests, so they run against the same tables.
			miniflare: { bindings: { TEST_MIGRATIONS: await readD1Migrations("./migrations") } },
		})),
	],
	test: { setupFiles: ["./test/apply-migrations.ts"] },
});
```

```ts title="test/apply-migrations.ts"
import { applyD1Migrations } from "cloudflare:test";
import { env } from "cloudflare:workers";
import { beforeEach } from "vite-plus/test";
import { seed } from "./seed.ts";

// Each test file starts with an empty database that has the tables, and each
// test starts with the example resume imported, as the import script does.
await applyD1Migrations(env.DB, env.TEST_MIGRATIONS);
beforeEach(seed);
```

```ts title="test/seed.ts"
import { env } from "cloudflare:workers";
import { everything, fromResume, idsIn } from "../src/master.ts";
import { resume } from "../src/resume.ts";

// The example resume as a master template, with the same IDs in every test.
export const master = fromResume(resume);

// Puts back the master template and the main resume, showing everything,
// and removes every company's version.
export async function seed() {
	await env.DB.batch([
		env.DB.prepare("DELETE FROM versions"),
		env.DB.prepare("INSERT OR REPLACE INTO master (id, resume) VALUES (1, ?)").bind(
			JSON.stringify(master),
		),
		env.DB.prepare(
			"INSERT INTO versions (subdirectory, company, layout, known) VALUES ('', 'Main resume', ?, ?)",
		).bind(JSON.stringify(everything(master)), JSON.stringify(idsIn(master))),
	]);
}
```

```ts title="test/env.d.ts"
// The migrations the test setup applies (see vitest.config.ts).
declare namespace Cloudflare {
	interface Env {
		TEST_MIGRATIONS: import("cloudflare:test").D1Migration[];
	}
}
```

```ts title="test/versions.test.ts"
import { env, exports } from "cloudflare:workers";
import { beforeEach, expect, it } from "vite-plus/test";
import { build, type Layout } from "../src/master.ts";
import { SUBDIRECTORY, toSubdirectory } from "../src/versions.ts";
import { escapeHtml } from "./html.ts";
import { master } from "./seed.ts";

const [acme, brightside] = master.work;
const [design, research] = master.skills;

// Acme's version: Brightside first, then only Acme's second bullet, then
// skills. No education. "invented" isn't in the master template.
const acmeLayout: Layout = [
	{
		section: "work",
		entries: [
			{ id: brightside!.id, bullets: [] },
			{ id: acme!.id, bullets: [acme!.highlights[1]!.id, "invented"] },
		],
	},
	{ section: "skills", entries: [{ id: research!.id }, { id: "invented" }] },
];

beforeEach(async () => {
	await env.DB.prepare(
		"INSERT INTO versions (subdirectory, company, headline, layout) VALUES (?, ?, ?, ?)",
	)
		.bind("acme", "Acme", "Designer for data-heavy products", JSON.stringify(acmeLayout))
		.run();
});

async function page(path: string) {
	const response = await exports.default.fetch(`https://example.com${path}`);
	return { status: response.status, html: await response.text(), response };
}

it("shows a company's version with its headline", async () => {
	const { status, html } = await page("/resume/acme");
	expect(status).toBe(200);
	expect(html).toContain("Designer for data-heavy products");
	expect(html).toContain(escapeHtml(master.basics.name));
});

it("shows only what the version picked, in its order", async () => {
	const { html } = await page("/resume/acme");
	expect(html).toContain(escapeHtml(acme!.highlights[1]!.text));
	expect(html).not.toContain(escapeHtml(acme!.highlights[0]!.text));
	expect(html).not.toContain("Education");
	expect(html).not.toContain(escapeHtml(design!.keywords![0]!));
	expect(html.indexOf(escapeHtml(brightside!.name))).toBeLessThan(
		html.indexOf(escapeHtml(acme!.name)),
	);
	expect(html.indexOf("Experience")).toBeLessThan(html.indexOf("Skills"));
});

it("skips anything that isn't in the master template", () => {
	const { resume, order } = build(master, acmeLayout);
	expect(resume.work?.[1]?.highlights).toEqual([acme!.highlights[1]!.text]);
	expect(resume.skills).toEqual([research]);
	expect(order).toEqual(["work", "skills"]);
});

it("returns 404 for a company with no version", async () => {
	const { status, response } = await page("/resume/nobody");
	expect(status).toBe(404);
	expect(response.headers.get("x-robots-tag")).toContain("noindex");
});

it("returns 404 for a version that's switched off", async () => {
	await env.DB.prepare("UPDATE versions SET live = 0 WHERE subdirectory = 'acme'").run();
	expect((await page("/resume/acme")).status).toBe(404);
});

it("shows everything on your main resume", async () => {
	const { status, html } = await page("/resume");
	expect(status).toBe(200);
	for (const job of master.work) {
		for (const bullet of job.highlights) expect(html).toContain(escapeHtml(bullet.text));
	}
	expect(html).not.toContain("Designer for data-heavy products");
});

it("says Not found for your main resume while it's switched off", async () => {
	await env.DB.prepare("UPDATE versions SET live = 0 WHERE subdirectory = ''").run();
	expect((await page("/resume")).status).toBe(404);
	expect((await page("/")).status).toBe(404);
	expect((await page("/resume/acme")).status).toBe(200);
});

it("turns a company name into a subdirectory", () => {
	expect(toSubdirectory("Acme Analytics, Inc.")).toBe("acme-analytics-inc");
	expect(toSubdirectory("Café Olé")).toBe("cafe-ole");
	expect(toSubdirectory(`${"a".repeat(63)} b`)).toMatch(SUBDIRECTORY);
});
```

```sh
npm run format
npm run typecheck
npm test
```

## Publish it

Your agent deploys, which creates the database, then right away sets up its tables and imports your resume:

```sh
npm run deploy
cf d1 migrations apply <your database id> < /dev/null
cf d1 query <your database id> --batch "$(node scripts/import-resume.ts)"
```

For the minute between the deploy and the import, `/resume` doesn't show your resume. After the import it looks exactly as before.

Then your agent adds the database's ID to the binding, as in "Add the database", and deploys again so the live settings match the file:

```sh
npm run deploy
```

Your agent adds the database, with its name and ID, to the list of Cloudflare resources in your project's `AGENTS.md`.

## Set up your local copy

While you develop, `npm run dev` uses a local copy of the database on your computer, so nothing you try touches your live resume. Your agent sets up its tables:

```sh
cf d1 migrations apply <your database id> --local --persist-to .cloudflare/state < /dev/null
```

Then, with `npm run dev` running, it imports your resume through the local database's explorer, since `cf d1 query` only talks to the live database:

```sh
curl -X POST "http://localhost:5173/cdn-cgi/local/explorer/api/d1/database/<your database id>/raw" \
  -H "Content-Type: application/json" \
  --data "{\"batch\": $(node scripts/import-resume.ts)}"
```

The same address takes `{"sql": "...", "params": [...]}` for a single statement. Your agent notes these commands in your project's `AGENTS.md`.

## Add your first company

You choose the company, its subdirectory (the company's name, or the company and the role, like `acme-designer`), the headline, optionally a summary, the look (if you kept a few), and what to show. Your agent writes the version's list using the IDs in your master template, and adds the row:

```sh
cf d1 query <your database id> \
  --sql "INSERT INTO versions (subdirectory, company, headline, layout, known) VALUES (?, ?, ?, ?, ?)" \
  --params acme "Acme" "Designer for data-heavy products" \
  '[{"section":"work","entries":[{"id":"3f9a1c2e","bullets":["b81d0e47","0c5e9a13"]}]},{"section":"skills","entries":[{"id":"7d2f4b90"}]}]' \
  '["3f9a1c2e","b81d0e47","0c5e9a13","7d2f4b90","e4a7c210","91bd3f08","5c62d1aa"]'
```

This one shows one job with two of its bullets, in that order, then one skill group. Everything else is hidden. The last list, `known`, is every ID in your master template, shown or hidden: in the next exercise, that's how the admin page tells what you've added since. For now your agent adds versions for you. In the next exercise you'll get an admin page to do it yourself.

## Who can see it

A version isn't listed anywhere: there's no page of links, and search engines are told not to list it. But it isn't private. Anyone with the link can open it, and if the subdirectory is just a company name, someone could guess `/resume/globex`. Adding the role, like `/resume/acme-designer`, makes it harder to guess, and lets you have a version for each role if you apply for more than one at the same company. The next exercise adds an on/off switch, so you decide which versions are live at any moment.

## Try it

- Type in a company you haven't made a version for, like `yourdomain/resume/nobody`.
- Open your company's link and `/resume` side by side, and spot what's different.

## Check it works

- `yourdomain/resume/<company>` shows your headline and what you picked, in your order.
- A company with no version gets "Not found".
- `yourdomain/resume` hasn't changed.
