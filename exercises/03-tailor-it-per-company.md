---
description: "Publish a version of your resume for one company in its own subdirectory, like yourdomain/resume/acme, stored in a database."
agent-instructions: |
  Teach, don't just report. The student builds with AI tools but may never
  have touched DNS, domains, or servers. Before each change, talk them
  through it in this order, in plain conversational sentences:

  1. What you're about to set up, in one sentence. "Next, we're going to
     give your resume a version for Acme."
  2. The idea behind it, the first time it comes up, in a sentence or two
     with an everyday comparison. "A database is like a spreadsheet
     that lives right next to your Worker. Each row is one company's
     version, and the page reads that row when someone visits."
  3. What this specific change does, in those same plain words. "This adds Acme's
     row: your new headline, and the three highlights you picked, in your
     order."
  4. Then ask for their OK, and wait for it.

  Leave record types, IP addresses, file names, and setting names out of
  what you say unless the student asks. Offer them instead ("want the
  technical details?"). Don't send a change list like "Added a D1
  binding, created migration 0001, applied it remotely". Say "Your
  resume now has a small database for company versions, and it's ready
  for its first one." You write and run everything. The student only does what has to
  be theirs: picking the company, its address, the headline, and which
  highlights to feature.

  Stay on the course. If you notice a problem outside it, like an error on
  the student's existing site, mention it once, say plainly whether this
  course caused it, and say: "When you're done with this Dev School course,
  ask your agent to look into this." Don't offer to investigate now, and
  don't ask whether they want you to. Only deal with it now if it stops this
  exercise from working, and say that's why.

  This builds on the project from "Publish your resume". Read its
  `AGENTS.md` for where the resume lives and keep that as it is. Routes on a
  shared site already cover `/resume/<company>`, so nothing changes there.
  Always say "subdirectory" for the part after `/resume/`, never "slug".

  Choices that are the student's, asked one at a time and waited for:
  - The first company. Suggest one they're actually applying to.
  - Its subdirectory. Default to the company name made into an address
    (`toSubdirectory`: "Acme Analytics" becomes `acme-analytics`). They can
    shorten it (`acme`).
  - The headline under their name. They can keep their own or write a new
    one. This and the summary are the only text a version can replace:
    don't write it for them, but you can offer two or three short options
    built only from words and facts already in their resume.
  - Which highlights to feature for each job, and in what order, from the
    ones already in `resume.json`. Show them the list to pick from.
  - The theme, if they kept more than one in "Publish your resume".

  The order of things matters. Deploy first (it creates the database),
  then apply the migration right away: until it's applied,
  `/resume/<company>` returns a 500 because the table doesn't exist yet.
  Then add the version with `cf d1 query <database id> --sql "INSERT ..."
  --params ...`, always with `?` placeholders, never by pasting values into
  the SQL. Build the `highlights` JSON yourself from their picks, using
  `jobKey` ("<company> / <position>") and the exact highlight text.

  Highlights: to keep a job's highlights exactly as they are in
  `resume.json` (the student picks "all of them" in the original order),
  leave that job out of the `highlights` JSON entirely; don't list every
  bullet. To hide all of a job's highlights, store an empty list for it.
  If "Publish your resume" added fields to `resume.json` that aren't in
  the body's example (bullets grouped under subheadings, say), extend
  `Resume` and `tailor` so a version can pick from those too, and add a
  test for it, rather than squeezing the resume into the example's shape.

  `cf d1 migrations apply` asks "continue?" and, with no person at the
  keyboard (stdin closed), answers yes by itself. That's expected; don't
  stop to ask about it.

  Local development: after the first deploy, add the database `id` to the
  binding, deploy again so the live configuration matches the file, and
  apply the migration locally with
  `cf d1 migrations apply <database id> --local --persist-to .cloudflare/state < /dev/null`.
  `cf d1 query` has no local version. To add a row to the local database,
  start `npm run dev` and POST to its local explorer at
  `http://localhost:5173/cdn-cgi/local/explorer/api/d1/database/<database id>/raw`
  with `{"sql": "...", "params": [...]}`. Add these commands to the
  project's `AGENTS.md`.

  Add the D1 database (its name and ID) to the project's `AGENTS.md` list
  of Cloudflare resources.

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
  returns 200 with their headline and their picked highlights in their
  order; `/resume/nobody` returns 404; `/resume` is unchanged. Confirm the
  row with `cf d1 query <database id> --sql "SELECT subdirectory, company,
  live FROM versions"`. Don't take the student's word for it.

  Then move on to "Build your admin page".
---

# Tailor it per company

Different jobs care about different parts of your experience. A design role at a data company wants your dashboard work up front; a health-tech company wants the patient app. In this exercise you'll publish a version of your resume for one company, at its own subdirectory like `yourdomain/resume/acme`, without copying your resume.

A version changes how your resume is presented, never what's in it:

| A version can | A version can't |
| --- | --- |
| Replace the headline under your name | Add a job, a skill, or a highlight that isn't in your resume |
| Replace your summary | Change your dates, titles, or companies |
| Choose which highlights to feature for each job, and their order | |
| Choose which skill groups to show, and their order | |
| Use a different theme | |

`/resume` stays your full resume, exactly as it is.

## How it works

Each company's version is one row in a database. When someone opens `/resume/acme`, the Worker looks up the `acme` row, applies it to `resume.json`, and builds the page:

```text
/resume/acme ──▶ your Worker ──▶ the "acme" row in the database
                     │
                     └──▶ resume.json + that row ──▶ Acme's page
```

The database is [D1](https://developers.cloudflare.com/d1/), Cloudflare's SQL database. Think of it as a spreadsheet that lives next to your Worker: one row per company. Your Worker reaches it through a [binding](https://developers.cloudflare.com/workers/runtime-apis/bindings/), a connection Cloudflare sets up for it, so there's no password in your code.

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

## Describe the table

The table's columns are written as a [migration](https://developers.cloudflare.com/d1/reference/migrations/): a numbered file of instructions for setting up the database. Migrations run in order, each one only once, so you can add a column later without losing what's already there.

```sh
cf d1 migrations create "create versions"
```

```sql title="migrations/0001_create_versions.sql"
-- One row per company you tailor your resume for.
CREATE TABLE versions (
  -- The part of the address after /resume/, like "acme" in /resume/acme.
  subdirectory TEXT PRIMARY KEY,
  company TEXT NOT NULL,
  -- Replaces the title under your name. Empty means "use the one in resume.json".
  headline TEXT,
  -- Replaces your summary. Empty means "use the one in resume.json".
  summary TEXT,
  -- Which theme this version uses. Empty means the site's default.
  theme TEXT,
  -- JSON: for each job, which of its highlights to show, in order.
  highlights TEXT,
  -- JSON: which skill groups to show, in order.
  skills TEXT,
  -- 1 means anyone with the link can see it, 0 means it's switched off.
  live INTEGER NOT NULL DEFAULT 1,
  created_at TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at TEXT NOT NULL DEFAULT (datetime('now'))
);
```

The `live` column is for the next exercise's on/off switch. Every version starts out on.

## Build a company's version

`src/versions.ts` finds a live version and applies it to `resume.json`. `tailor` only picks from what's already in your resume: if a version names a highlight or skill that isn't in `resume.json`, it's left out.

```ts title="src/versions.ts"
import { env } from "cloudflare:workers";
import type { Resume } from "./resume.ts";
import { isThemeName, site, type ThemeName } from "./themes.ts";

// One row of the versions table.
export interface Version {
	subdirectory: string;
	company: string;
	headline: string | null;
	summary: string | null;
	theme: string | null;
	highlights: string | null;
	skills: string | null;
	live: number;
	created_at: string;
	updated_at: string;
}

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

// A live version, or null if there isn't one at that subdirectory.
export async function findLiveVersion(subdirectory: string): Promise<Version | null> {
	return env.DB.prepare("SELECT * FROM versions WHERE subdirectory = ? AND live = 1")
		.bind(subdirectory)
		.first<Version>();
}

// How a job is named in a version's highlights: "Acme Analytics / Senior Product Designer".
export function jobKey(job: { name: string; position: string }): string {
	return `${job.name} / ${job.position}`;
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

// Builds a company's version of the resume from resume.json. A version can
// replace the headline and summary, and choose which highlights and skill
// groups to show and in what order. It can only pick from what's already in
// resume.json: anything else in it is ignored.
export function tailor(resume: Resume, version: Version): { resume: Resume; theme: ThemeName } {
	const highlights = parseJson<Record<string, string[]>>(version.highlights) ?? {};
	const skills = parseJson<string[]>(version.skills);

	const tailored: Resume = {
		...resume,
		basics: {
			...resume.basics,
			label: version.headline || resume.basics.label,
			summary: version.summary || resume.basics.summary,
		},
		work: resume.work?.map((job) => {
			const chosen = highlights[jobKey(job)];
			if (!Array.isArray(chosen)) return job;
			return { ...job, highlights: chosen.filter((h) => job.highlights?.includes(h)) };
		}),
		skills: Array.isArray(skills)
			? skills.flatMap((name) => resume.skills?.filter((s) => s.name === name) ?? [])
			: resume.skills,
	};

	const theme = version.theme ?? undefined;
	return { resume: tailored, theme: isThemeName(theme) ? theme : site.defaultTheme };
}
```

Anyone who types an address with no live version behind it gets the same plain page. It doesn't say whether a version never existed or is switched off:

```tsx title="src/NotFoundPage.tsx"
// What anyone sees at an address with no live resume behind it. It says the
// same thing whether a version never existed or is switched off.
export function NotFoundPage() {
	return (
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
	);
}
```

`src/index.tsx` gets a route for `/resume/<subdirectory>`. Everything else stays the same (if your resume shares the domain with a site, there's still no home page line):

```tsx title="src/index.tsx"
import { Hono } from "hono";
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

// The Worker has the whole domain, so the home page sends visitors to the resume.
app.get("/", (c) => c.redirect("/resume"));

export default app;
```

## Test it

The tests run against a local copy of the database with the same table. They check a company's version, that a highlight that isn't in your resume never shows up, and that an unknown or switched-off company gets a 404.

The test setup hands the migrations to the tests and applies them before each run:

```ts title="vitest.config.ts"
import { cloudflareTest, readD1Migrations } from "@cloudflare/vitest-plugin";
import { defineConfig } from "vite-plus";

export default defineConfig({
	plugins: [
		cloudflareTest(async () => ({
			config: true,
			// Hand the database migrations to the tests, so they run against the same table.
			miniflare: { bindings: { TEST_MIGRATIONS: await readD1Migrations("./migrations") } },
		})),
	],
	test: { setupFiles: ["./test/apply-migrations.ts"] },
});
```

```ts title="test/apply-migrations.ts"
import { applyD1Migrations } from "cloudflare:test";
import { env } from "cloudflare:workers";

// Each test run starts with an empty database that has the versions table.
await applyD1Migrations(env.DB, env.TEST_MIGRATIONS);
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
import { resume } from "../src/resume.ts";
import { jobKey, SUBDIRECTORY, toSubdirectory } from "../src/versions.ts";
import { escapeHtml } from "./html.ts";

const firstJob = resume.work![0]!;

beforeEach(async () => {
	await env.DB.prepare(
		"INSERT OR REPLACE INTO versions (subdirectory, company, headline, highlights) VALUES (?, ?, ?, ?)",
	)
		.bind(
			"acme",
			"Acme",
			"Designer for data-heavy products",
			JSON.stringify({
				[jobKey(firstJob)]: [firstJob.highlights![1], "Invented: led a team of 200."],
			}),
		)
		.run();
});

it("shows a company's version with its headline", async () => {
	const response = await exports.default.fetch("https://example.com/resume/acme");
	expect(response.status).toBe(200);
	const html = await response.text();
	expect(html).toContain("Designer for data-heavy products");
	expect(html).toContain(escapeHtml(resume.basics.name));
});

it("only shows highlights that are in resume.json", async () => {
	const html = await (await exports.default.fetch("https://example.com/resume/acme")).text();
	expect(html).toContain(escapeHtml(firstJob.highlights![1]));
	expect(html).not.toContain(escapeHtml(firstJob.highlights![0]));
	expect(html).not.toContain("Invented");
});

it("returns 404 for a company with no version", async () => {
	const response = await exports.default.fetch("https://example.com/resume/nobody");
	expect(response.status).toBe(404);
	expect(response.headers.get("x-robots-tag")).toContain("noindex");
});

it("returns 404 for a version that's switched off", async () => {
	await env.DB.prepare("UPDATE versions SET live = 0 WHERE subdirectory = 'acme'").run();
	const response = await exports.default.fetch("https://example.com/resume/acme");
	expect(response.status).toBe(404);
});

it("leaves /resume as it is", async () => {
	const html = await (await exports.default.fetch("https://example.com/resume")).text();
	expect(html).toContain(escapeHtml(firstJob.highlights![0]));
	expect(html).not.toContain("Designer for data-heavy products");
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

Your agent deploys, which creates the database, then right away sets up its table:

```sh
npm run deploy
cf d1 migrations apply <your database id>
```

It does the same for the local copy you use while developing:

```sh
cf d1 migrations apply <your database id> --local --persist-to .cloudflare/state
```

## Add your first company

You choose the company, its subdirectory, the headline, and which highlights to feature. Your agent adds the row:

```sh
cf d1 query <your database id> \
  --sql "INSERT INTO versions (subdirectory, company, headline, highlights) VALUES (?, ?, ?, ?)" \
  --params acme "Acme" "Designer for data-heavy products" \
  '{"Acme Analytics / Senior Product Designer":["Built the design system used by six product teams & two partner agencies.","Redesigned the report builder, cutting a new user's time to first report from 20 minutes to 4."]}'
```

For now your agent adds versions for you. In the next exercise you'll get an admin page to do it yourself.

## Who can see it

A version isn't listed anywhere: there's no page of links, and search engines are told not to list it. But it isn't private. Anyone with the link can open it, and because subdirectories are company names, someone could guess `/resume/globex`. The next exercise adds an on/off switch, so you decide which versions are live at any moment.

## Try it

- Type in a company you haven't made a version for, like `yourdomain/resume/nobody`.
- Open your company's link and `/resume` side by side, and spot what's different.

## Check it works

- `yourdomain/resume/<company>` shows your headline and the highlights you picked, in your order.
- A company with no version gets "Not found".
- `yourdomain/resume` hasn't changed.
