---
description: "Track every application, keep a copy of each job description, and see when a company opens your resume."
agent-instructions: |
  Teach, don't just report. The student builds with AI tools but may never
  have touched DNS, domains, or servers. Before each change, talk them
  through it in this order, in plain conversational sentences:

  1. What you're about to set up, in one sentence. "Next, we're going to
     add an application tracker to your admin page."
  2. The idea behind it, the first time it comes up, in a sentence or two
     with an everyday comparison. "Counting views works like a guest book
     at the door that only writes down the time and the country, never a
     name. Each time someone opens your Acme link, the Worker adds a line."
  3. What this specific change does, in those same plain words. "This adds
     two new tables to your database, next to your versions: one for your
     applications and one for those guest-book lines."
  4. Then ask for their OK, and wait for it.

  Leave record types, IP addresses, file names, and setting names out of
  what you say unless the student asks. Offer them instead ("want the
  technical details?"). Don't send a change list like "Added migration
  0002 with applications and views tables, a views middleware, and an
  owner cookie". Say "Your admin page now has a tracker, and it shows
  when each company's link gets opened." You write and run everything.
  The student only does what has to be theirs: signing in, adding their
  applications, and pasting in the job descriptions.

  Do name the Cloudflare product behind each change when it first comes
  up, with what it is in plain words: "Cloudflare D1, Cloudflare's
  database", "Cloudflare Access", "R2, Cloudflare's file storage". Helping
  the student learn Cloudflare is part of the course, and a product name
  isn't a technical detail.

  Stay on the course. If you notice a problem outside it, like an error on
  the student's existing site, mention it once, say plainly whether this
  course caused it, and say: "When you're done with this Dev School course,
  ask your agent to look into this." Don't offer to investigate now, and
  don't ask whether they want you to. Only deal with it now if it stops this
  exercise from working, and say that's why.

  This builds on the project from "Export a PDF". Read its `AGENTS.md` for
  where the resume lives and keep that as it is. The tracker lives under
  `/admin`, so the Access app from "Build your admin page" already covers
  it and routes on a shared site (`/admin*`) already include it. Nothing
  changes in Access or in routes. Always say "subdirectory" for the part
  after `/resume/`, never "slug".

  Choices that are the student's, asked one at a time and waited for:
  - Their first application: suggest the company they made a version for.
    They add it themselves on the admin page (it's using the page, not
    code), with the job title, the version they sent, and the job
    description pasted in from the posting.
  - Whether to count views at all. Default yes. If they'd rather not, leave
    out `recordView` (both lines in `src/index.tsx`), the views table, and
    the views tests, and say the tracker still works without it.

  The job description is the student's copy for their own records, and
  the next exercise drafts from it. They paste the posting's text; don't
  fetch job postings for them (many sites block it, and some need a
  sign-in).

  The order matters, as in "Tailor it per company": deploy, then apply the
  migration right away (`cf d1 migrations apply <database id>`). Until
  it's applied, `/admin/applications` returns a 500 because the tables
  don't exist yet. Opening a version still works in the meantime; the view
  just isn't saved. Apply it locally too, with
  `cf d1 migrations apply <database id> --local --persist-to .cloudflare/state < /dev/null`.

  Be honest about what views mean, as the body does. A view means a
  browser opened the page or the PDF. It doesn't say who. Email security
  scanners at some companies open every link in incoming mail, so a view
  seconds after sending is likely one of those. Your own visits aren't
  counted once that browser has opened the admin page (it gets a cookie
  that marks it as theirs). Each address is separate: a browser that
  opened `/admin` on their domain isn't marked on the `workers.dev`
  address. What's kept is the version, page or PDF, the country Cloudflare
  works out from the connection, and the time. No IP address, no browser
  details, and nothing is stored on visitors' devices. Don't claim this
  settles any privacy law; if the student asks, say it keeps very little
  and point them to their own advice.

  This exercise creates nothing new on Cloudflare: the tables go in the
  database the project already has. Add a note to the project's
  `AGENTS.md` that the database now also holds the tracker, the job
  descriptions, and the views, so deleting it (when starting over)
  deletes those too. When starting over, offer to export the applications
  first: save the output of
  `cf d1 query <database id> --sql "SELECT * FROM applications"` to a
  file in the project folder, and tell them where it is.

  Predict, then try: once the tracker is live and the student has added an
  application, ask "If you open your company's link on your phone right
  now, do you think it will show up as a view?" and wait. Then have them
  open it on their phone and reload the tracker. (Yes, unless they've
  opened the admin page on that phone: it isn't marked as theirs.) Then
  have them open the same link in the browser they're signed in with, and
  reload again. (No new view.)

  Scenario question, after the try-it: "You email your Acme link to a
  recruiter, and the tracker shows it opened ten seconds later. Has the
  recruiter read it?" (Not necessarily: many companies' email systems open
  links to check them for safety. A view is a sign of interest, not proof.)

  Completion waits on "Check it works". Confirm the deployed version is the
  one serving (`cf workers deployments list --worker <name> --per-page 1`
  matches the deploy's version ID). Then YOU check:
  - Without signing in, `/admin/applications` on every hostname in the
    Access app returns a 302 to `<team>.cloudflareaccess.com`.
  - `cf d1 query <database id> --sql "SELECT id, company, status,
    subdirectory, length(job_description) AS jd FROM applications"` shows
    the student's application, with their version and a job description.
  - Fetch `/resume/<subdirectory>` with `curl` (its User-Agent says curl):
    the views table doesn't change. Then, after the phone visit,
    `cf d1 query <database id> --sql "SELECT subdirectory, kind, country,
    viewed_at FROM views ORDER BY id DESC LIMIT 5"` shows it, with no other
    columns.
  Don't take the student's word for it, except for what the tracker page
  looks like, which only they can see.

  Then move on to "AI-enable your resume".
---

# Track your applications

A job search is a lot of tabs: postings, versions, dates, follow-ups. In this exercise your admin page gets an application tracker. Each application keeps a copy of the job description, in case the posting disappears, and shows when that company's version of your resume was opened.

By the end, you'll have:

- A tracker at `yourdomain/admin/applications`, behind the same sign-in as the rest of your admin page.
- For each application: the company, job title, status, the day you applied, the version you sent, your copy of the job description, and notes.
- A count of how often each version and its PDF have been opened, and when, in the tracker and on your Versions page.

## How it works

Two new tables go in the D1 database you already have, next to your versions:

```text
applications  one row per job: company, title, status, the version you sent,
              your copy of the job description
views         one row each time a version or its PDF is opened:
              which version, page or PDF, the country, the time
```

When someone opens `yourdomain/resume/acme`, your Worker sends the page as before, then adds a line to `views`. The tracker counts those lines for the version each application used.

```text
/resume/acme ──▶ your Worker ──▶ Acme's page
                      │
                      └─ afterwards ──▶ views: acme, page, US, 2026-12-16 17:04

/admin/applications ──▶ Acme: Applied · /resume/acme · opened 3 times, last Dec 16
```

## What a view tells you, and what it doesn't

A view means a browser opened the page or the PDF. It doesn't say who.

- **Your own visits don't count**, once you've opened your admin page in that browser. The admin page marks the browser as yours with a cookie. Open `/admin` once on your phone too, and on each address you use.
- **Link previews don't count.** When a link is pasted into Slack, LinkedIn, or a text message, those apps fetch the page to show a preview. They say so when they ask, so they're skipped.
- **Email scanners might.** Some companies' email systems open every link in incoming mail to check it's safe, and they look like a regular browser. A view a few seconds after you send a link is probably one of those.

So treat a view as a sign of interest, not proof that someone read your resume.

Each view records the version, whether it was the page or the PDF, the country Cloudflare works out from the connection, and the time. Not the visitor's IP address, not their browser, not their name, and nothing is stored on their device.

## Add the tables

A new migration adds both tables:

```sh
cf d1 migrations create "track applications"
```

```sql title="migrations/0002_track_applications.sql"
-- One row per job you apply to, or plan to.
CREATE TABLE applications (
  id INTEGER PRIMARY KEY,
  company TEXT NOT NULL,
  role TEXT NOT NULL,
  -- The job posting's address, if it has one.
  job_url TEXT,
  -- Your copy of the job description, in case the posting disappears.
  job_description TEXT,
  -- saved (not applied yet), applied, interviewing, offer, or closed.
  status TEXT NOT NULL DEFAULT 'saved',
  -- The day you applied, like 2026-12-16.
  applied_on TEXT,
  -- Which version of your resume you sent: its subdirectory, like "acme",
  -- or empty for your main resume. Nothing (NULL) means none yet.
  subdirectory TEXT,
  notes TEXT,
  created_at TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at TEXT NOT NULL DEFAULT (datetime('now'))
);

-- One row each time someone opens a version or its PDF. It records
-- when and roughly where from, never who: no IP address, no browser details.
CREATE TABLE views (
  id INTEGER PRIMARY KEY,
  -- Which version was opened: its subdirectory, or empty for your main resume.
  subdirectory TEXT NOT NULL,
  -- "page" or "pdf".
  kind TEXT NOT NULL,
  -- The visitor's country, as a two-letter code like "US".
  country TEXT,
  viewed_at TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE INDEX views_by_version ON views (subdirectory, viewed_at);
```

## Count the views

`src/views.ts` decides whether a visit counts, and saves it. It also has the function the admin page uses to mark your browser as yours, and the counts for your Versions page:

```ts title="src/views.ts"
import { env } from "cloudflare:workers";
import type { Context } from "hono";
import { getCookie, setCookie } from "hono/cookie";

// Your admin page marks your browser with this cookie, so your own visits to
// your resume aren't counted as views.
const OWNER_COOKIE = "resume_owner";

export function markAsOwner(c: Context): void {
	setCookie(c, OWNER_COOKIE, "1", {
		path: "/",
		secure: true,
		httpOnly: true,
		sameSite: "Lax",
		maxAge: 60 * 60 * 24 * 365,
	});
}

// Link previews (Slack, LinkedIn, iMessage...), search engines, and scripts
// announce themselves in the User-Agent header. Those aren't people reading.
const NOT_A_PERSON =
	/bot\b|crawl|spider|preview|facebookexternalhit|whatsapp|curl|wget|python|headless/i;

// Notes that someone opened a version (a "page") or its PDF.
// Skips you, link previews, and requests that only check the link works.
export async function recordView(c: Context, subdirectory: string, kind: "page" | "pdf") {
	if (c.req.method !== "GET") return;
	if (getCookie(c, OWNER_COOKIE)) return;
	if (NOT_A_PERSON.test(c.req.header("User-Agent") ?? "")) return;

	// Cloudflare works out the visitor's country. That's all that's kept.
	const country = c.req.raw.cf?.country;
	await env.DB.prepare("INSERT INTO views (subdirectory, kind, country) VALUES (?, ?, ?)")
		.bind(subdirectory, kind, typeof country === "string" ? country : null)
		.run();
}

// How often each version has been opened, and when last, by subdirectory.
export interface ViewCount {
	views: number;
	last_viewed: string;
}

export async function viewCounts(): Promise<Map<string, ViewCount>> {
	const { results } = await env.DB.prepare(
		"SELECT subdirectory, COUNT(*) AS views, MAX(viewed_at) AS last_viewed FROM views GROUP BY subdirectory",
	).all<ViewCount & { subdirectory: string }>();
	return new Map(results.map((r) => [r.subdirectory, r]));
}
```

`src/index.tsx` records a view when a version or its PDF is opened, your main resume included, only after it's found that the version is on. It does it with `waitUntil`, after the page has been sent, so visitors never wait for it. Everything else stays the same (if your resume shares the domain with a site, there's still no home page line):

```tsx title="src/index.tsx"
import { type Context, Hono } from "hono";
import { admin } from "./admin.tsx";
import { NotFoundPage } from "./NotFoundPage.tsx";
import { pdfFolder, pdfHeaders, pdfOf } from "./pdf.ts";
import { ResumePage } from "./ResumePage.tsx";
import { isThemeName } from "./themes.ts";
import { findLiveVersion, getMaster, MAIN, SUBDIRECTORY, tailor } from "./versions.ts";
import { recordView } from "./views.ts";

const app = new Hono();

// Ask search engines not to list any page this Worker serves.
app.use("*", async (c, next) => {
	await next();
	c.header("X-Robots-Tag", "noindex, nofollow");
});

// A live version's page as HTML, or null if it's switched off or doesn't
// exist. The web page and its PDF are made from the same HTML, so they always
// match.
async function pageOf(subdirectory: string, theme?: string) {
	const version = await findLiveVersion(subdirectory);
	const master = version && (await getMaster());
	if (!version || !master) return null;

	const tailored = tailor(master, version);
	const html = await ResumePage({
		resume: tailored.resume,
		order: tailored.order,
		theme: isThemeName(theme) ? theme : tailored.theme,
		pdf: subdirectory === MAIN ? "/resume.pdf" : `/resume/${subdirectory}.pdf`,
	});
	return { html: html.toString(), name: master.basics.name };
}

// Shows a live version, or "Not found". Afterwards, it notes the visit.
async function show(c: Context, subdirectory: string, theme?: string) {
	const page = await pageOf(subdirectory, theme);
	if (!page) return c.html(<NotFoundPage />, 404);
	c.executionCtx.waitUntil(recordView(c, subdirectory, "page"));
	return c.html(page.html);
}

// Sends a live version's PDF, printing it first if the page changed since last time.
async function sendPdf(c: Context, subdirectory: string) {
	const page = await pageOf(subdirectory);
	if (!page) return c.html(<NotFoundPage />, 404);
	c.executionCtx.waitUntil(recordView(c, subdirectory, "pdf"));
	try {
		const pdf = await pdfOf(pdfFolder(subdirectory), page.html, (p) => c.executionCtx.waitUntil(p));
		return c.body(pdf, 200, pdfHeaders(page.name));
	} catch (error) {
		console.error("Couldn't make the PDF:", error);
		return c.text("The PDF can't be made right now. Try again in a few minutes.", 503, {
			"Retry-After": "300",
		});
	}
}

// Your main resume. Add ?theme=modern (or another theme's name) to preview a look.
app.get("/resume", (c) => show(c, MAIN, c.req.query("theme")));

// Your main resume as a PDF.
app.get("/resume.pdf", (c) => sendPdf(c, MAIN));

// A company's version as a PDF, like /resume/acme.pdf.
app.get("/resume/:file{.+\\.pdf}", (c) => {
	const subdirectory = c.req.param("file").slice(0, -".pdf".length);
	if (!SUBDIRECTORY.test(subdirectory)) return c.html(<NotFoundPage />, 404);
	return sendPdf(c, subdirectory);
});

// A company's version, like /resume/acme.
app.get("/resume/:subdirectory", (c) => {
	const subdirectory = c.req.param("subdirectory");
	if (!SUBDIRECTORY.test(subdirectory)) return c.html(<NotFoundPage />, 404);
	return show(c, subdirectory);
});

// Your admin page. Cloudflare Access asks for sign-in before a request gets
// here, and admin.tsx checks that it did.
app.route("/admin", admin);

// The Worker has the whole domain, so the home page sends visitors to your
// main resume, or says "Not found" while it's switched off.
app.get("/", async (c) =>
	(await findLiveVersion(MAIN)) ? c.redirect("/resume") : c.html(<NotFoundPage />, 404),
);

export default app;
```

## Build the tracker

`src/applications.ts` reads and saves applications, and counts each one's views:

```ts title="src/applications.ts"
import { env } from "cloudflare:workers";

// Where an application stands, in the order they usually happen.
export const STATUSES = {
	saved: "Not applied yet",
	applied: "Applied",
	interviewing: "Interviewing",
	offer: "Offer",
	closed: "Closed",
} as const;

export type Status = keyof typeof STATUSES;

export function isStatus(value: unknown): value is Status {
	return typeof value === "string" && Object.hasOwn(STATUSES, value);
}

// One row of the applications table.
export interface Application {
	id: number;
	company: string;
	role: string;
	job_url: string | null;
	job_description: string | null;
	status: Status;
	applied_on: string | null;
	subdirectory: string | null;
	notes: string | null;
	created_at: string;
	updated_at: string;
}

// An application with how often its version has been opened.
export interface ApplicationWithViews extends Application {
	views: number;
	last_viewed: string | null;
}

// One row of the views table.
export interface View {
	kind: "page" | "pdf";
	country: string | null;
	viewed_at: string;
}

// Every application, most recently changed first, with its version's views.
export async function listApplications(): Promise<ApplicationWithViews[]> {
	const { results } = await env.DB.prepare(
		`SELECT a.*, COUNT(v.id) AS views, MAX(v.viewed_at) AS last_viewed
		 FROM applications a LEFT JOIN views v ON v.subdirectory = a.subdirectory
		 GROUP BY a.id ORDER BY a.updated_at DESC, a.id DESC`,
	).all<ApplicationWithViews>();
	return results;
}

export async function getApplication(id: number): Promise<Application | null> {
	return env.DB.prepare("SELECT * FROM applications WHERE id = ?").bind(id).first<Application>();
}

// The latest times a version was opened, newest first.
export async function recentViews(subdirectory: string, limit = 20): Promise<View[]> {
	const { results } = await env.DB.prepare(
		"SELECT kind, country, viewed_at FROM views WHERE subdirectory = ? ORDER BY viewed_at DESC, id DESC LIMIT ?",
	)
		.bind(subdirectory, limit)
		.all<View>();
	return results;
}

// What the application form saves. Empty text is saved as "nothing".
export interface ApplicationInput {
	company: string;
	role: string;
	job_url: string;
	job_description: string;
	status: Status;
	applied_on: string;
	// The version you sent: its subdirectory ("" for your main resume), or null for none.
	subdirectory: string | null;
	notes: string;
}

export async function createApplication(input: ApplicationInput): Promise<number> {
	const row = await env.DB.prepare(
		`INSERT INTO applications (company, role, job_url, job_description, status, applied_on, subdirectory, notes)
		 VALUES (?, ?, ?, ?, ?, ?, ?, ?) RETURNING id`,
	)
		.bind(...columns(input))
		.first<{ id: number }>();
	return row!.id;
}

export async function updateApplication(id: number, input: ApplicationInput): Promise<void> {
	await env.DB.prepare(
		`UPDATE applications SET company = ?, role = ?, job_url = ?, job_description = ?, status = ?,
		 applied_on = ?, subdirectory = ?, notes = ?, updated_at = datetime('now') WHERE id = ?`,
	)
		.bind(...columns(input), id)
		.run();
}

function columns(input: ApplicationInput) {
	return [
		input.company,
		input.role,
		input.job_url || null,
		input.job_description || null,
		input.status,
		input.applied_on || null,
		input.subdirectory,
		input.notes || null,
	] as const;
}
```

`src/TrackerPages.tsx` is what you see: the list of applications, and the form for adding or editing one, with the latest views of its version underneath. Times show in your time zone, which Cloudflare works out from where you're browsing:

```tsx title="src/TrackerPages.tsx"
import { AdminLayout } from "./AdminLayout.tsx";
import {
	type Application,
	type ApplicationWithViews,
	STATUSES,
	type View,
} from "./applications.ts";
import type { Version } from "./versions.ts";
import { pathOf } from "./VersionList.tsx";

// The database keeps times in UTC, like "2026-12-16 17:04:00". This shows
// them in your time zone, like "Dec 16, 2026, 10:04 AM".
export function when(utc: string, timeZone: string): string {
	return new Date(`${utc.replace(" ", "T")}Z`).toLocaleString("en-US", {
		dateStyle: "medium",
		timeStyle: "short",
		timeZone,
	});
}

// The version an application used, if it still exists.
function versionOf(a: Application, versions: Version[]) {
	return a.subdirectory === null
		? undefined
		: versions.find((v) => v.subdirectory === a.subdirectory);
}

// Every application, with how often its version has been opened.
export function ApplicationList({
	applications,
	versions,
	timeZone,
	name,
}: {
	applications: ApplicationWithViews[];
	versions: Version[];
	timeZone: string;
	name: string;
}) {
	return (
		<AdminLayout title="Applications" current="/admin/applications" name={name}>
			<header class="page-head">
				<div>
					<h1>Applications</h1>
					<p class="sub">
						Where you've applied, the version you sent, and whether it's been opened. "Opened"
						counts visits to the version's page and PDF, except your own and link previews. It's a
						sign of interest, not proof: an email security scanner can open a link too.
					</p>
				</div>
				<a class="btn primary" href="/admin/applications/new">
					+ New application
				</a>
			</header>
			{applications.length === 0 ? (
				<p class="hint">No applications yet.</p>
			) : (
				<table>
					<thead>
						<tr>
							<th>Company</th>
							<th>Status</th>
							<th>Applied</th>
							<th>Version</th>
							<th>Opened</th>
						</tr>
					</thead>
					<tbody>
						{applications.map((a) => {
							const version = versionOf(a, versions);
							return (
								<tr>
									<td>
										<a href={`/admin/applications/${a.id}`}>
											<strong>{a.company}</strong>
										</a>
										<br />
										<span class="muted">{a.role}</span>
									</td>
									<td>{STATUSES[a.status]}</td>
									<td>{a.applied_on ?? ""}</td>
									<td>{version ? pathOf(version) : ""}</td>
									<td>
										{version
											? a.views === 0
												? "Not yet"
												: `${a.views} ${a.views === 1 ? "time" : "times"}, last ${when(a.last_viewed!, timeZone)}`
											: ""}
									</td>
								</tr>
							);
						})}
					</tbody>
				</table>
			)}
		</AdminLayout>
	);
}

// The form for adding an application (none yet) or editing one, with the
// version's latest views.
export function ApplicationForm({
	application,
	versions,
	views,
	timeZone,
	name,
	error,
}: {
	application: Application | null;
	versions: Version[];
	views: View[];
	timeZone: string;
	name: string;
	error?: string;
}) {
	const a = application;
	const title = a ? `${a.company}: ${a.role}` : "New application";
	const link = a?.job_url && /^https?:\/\//i.test(a.job_url) ? a.job_url : undefined;
	const version = a ? versionOf(a, versions) : undefined;

	return (
		<AdminLayout title={title} current="/admin/applications" name={name}>
			<form method="post" action={a ? `/admin/applications/${a.id}` : "/admin/applications"}>
				<header class="page-head">
					<div>
						<a class="back" href="/admin/applications">
							← Applications
						</a>
						<h1>{title}</h1>
						{link && (
							<p class="sub">
								<a href={link} rel="noreferrer" target="_blank">
									The job posting ↗
								</a>
							</p>
						)}
					</div>
					<div class="head-actions">
						<button type="submit" class="btn primary">
							Save
						</button>
					</div>
				</header>
				{error && <p class="notice error">{error}</p>}

				<section class="card">
					<div class="field-row">
						<label class="field">
							<span>Company</span>
							<input type="text" name="company" required maxlength={100} value={a?.company ?? ""} />
						</label>
						<label class="field">
							<span>Job title</span>
							<input type="text" name="role" required maxlength={200} value={a?.role ?? ""} />
						</label>
					</div>
					<div class="field-grid">
						<label class="field">
							<span>Status</span>
							<select name="status">
								{Object.entries(STATUSES).map(([value, label]) => (
									<option value={value} selected={(a?.status ?? "saved") === value}>
										{label}
									</option>
								))}
							</select>
						</label>
						<label class="field">
							<span>Applied on</span>
							<input type="date" name="applied_on" value={a?.applied_on ?? ""} />
						</label>
						<label class="field">
							<span>Version you sent</span>
							<select name="version">
								<option value="">None yet</option>
								{versions.map((v) => (
									<option value={pathOf(v)} selected={version === v}>
										{v.company} ({pathOf(v)})
									</option>
								))}
							</select>
						</label>
					</div>
					<label class="field">
						<span>Link to the job posting</span>
						<input
							type="text"
							inputmode="url"
							name="job_url"
							maxlength={2000}
							value={a?.job_url ?? ""}
						/>
					</label>
					<label class="field">
						<span>Job description</span>
						<textarea name="job_description" rows={14} maxlength={50000}>
							{a?.job_description ?? ""}
						</textarea>
					</label>
					<p class="hint">
						Paste the whole posting. Your copy stays here even if the posting is taken down.
					</p>
					<label class="field">
						<span>Notes</span>
						<textarea name="notes" rows={4} maxlength={5000}>
							{a?.notes ?? ""}
						</textarea>
					</label>
				</section>
			</form>

			{version && (
				<section class="card">
					<h3>When {pathOf(version)} was opened</h3>
					{views.length === 0 ? (
						<p class="hint">Not yet.</p>
					) : (
						<ul>
							{views.map((v) => (
								<li>
									{when(v.viewed_at, timeZone)}: {v.kind === "pdf" ? "the PDF" : "the page"}
									{v.country && ` (from ${v.country})`}
								</li>
							))}
						</ul>
					)}
				</section>
			)}
		</AdminLayout>
	);
}
```

`src/tracker.tsx` is the tracker's routes. It checks each form before saving: a status from the list, a real date, a link that starts with `https://`, and a version you actually have. The form names the version you sent by its address (`/resume` for your main resume), and the database keeps its subdirectory: empty for your main resume, nothing at all for "none yet":

```tsx title="src/tracker.tsx"
import { type Context, Hono } from "hono";
import type { AdminEnv } from "./admin.tsx";
import { listVersions } from "./adminData.ts";
import {
	type Application,
	type ApplicationInput,
	createApplication,
	getApplication,
	isStatus,
	listApplications,
	recentViews,
	updateApplication,
} from "./applications.ts";
import { ApplicationForm, ApplicationList } from "./TrackerPages.tsx";
import { pathOf } from "./VersionList.tsx";

// Your application tracker, at /admin/applications. It's part of the admin
// page, so the same sign-in and checks protect it.
export const tracker = new Hono<AdminEnv>();

// Your time zone, worked out by Cloudflare from where you're browsing.
function timeZone(request: Request): string {
	const zone = request.cf?.timezone;
	return typeof zone === "string" ? zone : "UTC";
}

// Reads the form, or says what's wrong with it.
async function readForm(form: Record<string, unknown>): Promise<ApplicationInput | string> {
	const text = (name: string, max: number) => {
		const value = form[name];
		return typeof value === "string" ? value.trim().slice(0, max) : "";
	};
	const input = {
		company: text("company", 100),
		role: text("role", 200),
		job_url: text("job_url", 2000),
		job_description: text("job_description", 50000),
		status: form.status,
		applied_on: text("applied_on", 10),
		notes: text("notes", 5000),
	};
	// The form names the version you sent by its address, like /resume/acme.
	const sent = text("version", 100);

	if (!input.company || !input.role) return "Add the company and the job title.";
	if (!isStatus(input.status)) return "Pick a status from the list.";
	if (input.applied_on && !/^\d{4}-\d{2}-\d{2}$/.test(input.applied_on))
		return "Pick the day you applied from the calendar.";
	if (input.job_url && !/^https?:\/\//i.test(input.job_url))
		return "The link to the posting should start with https://.";
	const version = sent ? (await listVersions()).find((v) => pathOf(v) === sent) : undefined;
	if (sent && !version) return "Pick a version from the list.";
	return { ...input, status: input.status, subdirectory: version ? version.subdirectory : null };
}

// The form for an application (or a new one), with its version's views.
async function form(c: Context<AdminEnv>, application: Application | null, error?: string) {
	return (
		<ApplicationForm
			name={c.var.master.basics.name}
			application={application}
			versions={await listVersions()}
			views={application?.subdirectory != null ? await recentViews(application.subdirectory) : []}
			timeZone={timeZone(c.req.raw)}
			error={error}
		/>
	);
}

tracker.get("/", async (c) =>
	c.html(
		<ApplicationList
			applications={await listApplications()}
			versions={await listVersions()}
			timeZone={timeZone(c.req.raw)}
			name={c.var.master.basics.name}
		/>,
	),
);

tracker.get("/new", async (c) => c.html(await form(c, null)));

tracker.post("/", async (c) => {
	const input = await readForm(await c.req.parseBody());
	if (typeof input === "string") return c.html(await form(c, null, input), 400);
	const id = await createApplication(input);
	return c.redirect(`/admin/applications/${id}`, 303);
});

// Finds the application in the address, like /admin/applications/3.
async function fromAddress(id: string): Promise<Application | null> {
	return /^\d{1,9}$/.test(id) ? getApplication(Number(id)) : null;
}

tracker.get("/:id", async (c) => {
	const application = await fromAddress(c.req.param("id"));
	if (!application) return c.text("There's no application at that address.", 404);
	return c.html(await form(c, application));
});

tracker.post("/:id", async (c) => {
	const application = await fromAddress(c.req.param("id"));
	if (!application) return c.text("There's no application at that address.", 404);
	const input = await readForm(await c.req.parseBody());
	if (typeof input === "string") return c.html(await form(c, application, input), 400);
	await updateApplication(application.id, input);
	return c.redirect(`/admin/applications/${application.id}`, 303);
});
```

## Connect it to the admin page

In `src/admin.tsx`, four changes. Two new imports:

```tsx
import { tracker } from "./tracker.tsx";
import { markAsOwner, viewCounts } from "./views.ts";
```

The middleware that keeps admin pages out of the browser's cache also marks your browser as yours:

```tsx
// Keep admin pages out of the browser's cache, and mark this browser as
// yours, so your own visits to your resume don't count as views.
admin.use("*", async (c, next) => {
	await next();
	c.header("Cache-Control", "no-store");
	markAsOwner(c);
});
```

The Versions page gets the view counts:

```tsx
admin.get("/", async (c) =>
	c.html(
		<VersionList
			versions={await listVersions()}
			views={await viewCounts()}
			name={c.var.master.basics.name}
		/>,
	),
);
```

And at the end of the file, after the sign-in check and the other middleware, so they cover the tracker too:

```tsx
// Your application tracker, at /admin/applications.
admin.route("/applications", tracker);
```

In `src/AdminLayout.tsx`, the bar along the top gets a link to the tracker:

```tsx
const NAV = [
	{ href: "/admin", label: "Versions" },
	{ href: "/admin/master", label: "Master template" },
	{ href: "/admin/applications", label: "Applications" },
];
```

In `src/VersionList.tsx`, each version shows how often it's been opened, and when last. It takes the counts as `views`:

```tsx
import type { ViewCount } from "./views.ts";
```

```tsx
// "3× · Dec 15": how often a version was opened (not counting you), and when last.
function opened(count: ViewCount | undefined): string {
	return count ? `${count.views}× · ${shortDate(count.last_viewed)}` : "Not yet";
}

// Your versions, each with its link, an on/off switch, and how often it's
// been opened.
export function VersionList({
	versions,
	views,
	name,
}: {
	versions: Version[];
	views: Map<string, ViewCount>;
	name: string;
}) {
```

```tsx
							<div>
								<dt>Opened</dt>
								<dd>{opened(views.get(v.subdirectory))}</dd>
							</div>
```

Deleting a version, which you added in "Build your admin page", now deletes its view counts too, so a new version at the same address starts from zero. Applications you sent it with stay in your tracker, with no version. In `src/adminData.ts`:

```ts
// Deletes a company's version for good, and its view counts. Applications you
// sent it with show no version. Your main resume is never deleted.
export async function deleteVersion(subdirectory: string): Promise<void> {
	if (subdirectory === MAIN) return;
	await env.DB.batch([
		env.DB.prepare("DELETE FROM versions WHERE subdirectory = ?").bind(subdirectory),
		env.DB.prepare("DELETE FROM views WHERE subdirectory = ?").bind(subdirectory),
		env.DB.prepare("UPDATE applications SET subdirectory = NULL WHERE subdirectory = ?").bind(
			subdirectory,
		),
	]);
}
```

And in `src/VersionForm.tsx`, the delete box says so:

```tsx
					<p class="hint">
						Removes {version.company}'s version, its link, and its view counts for good.
						Applications you sent it with will show no version. Your master template isn't touched.
						To hide it for now and keep it, switch it off instead.
					</p>
```

## Test it

The tests check that the tracker is behind the sign-in, that it saves the job description exactly as pasted, that it can record your main resume or no version at all, that an application stays when you delete its version, and that it turns away a form that doesn't fit. For views, they check that someone opening a version counts, your main resume included, and that you, link previews, scripts, versions that are off, and quick "does this link work?" checks don't. The last test checks that the views table has no column for who visited:

```ts title="test/tracker.test.ts"
import { createExecutionContext, waitOnExecutionContext } from "cloudflare:test";
import { env, exports } from "cloudflare:workers";
import { beforeEach, describe, expect, it, vi } from "vite-plus/test";
import app from "../src/index.tsx";
import type { Application } from "../src/applications.ts";

const site = "https://example.com";
const browser = "Mozilla/5.0 (Macintosh; Intel Mac OS X 14_0) AppleWebKit/605.1.15 Safari/605.1.15";

// A request, waiting for the Worker's work after the response (like
// recording a view). Pass `aud` to send it as if Access signed you in.
async function fetchApp(path: string, init: RequestInit = {}, aud?: string) {
	const ctx = createExecutionContext();
	if (aud) {
		Object.defineProperty(ctx, "access", {
			value: { aud, getIdentity: async () => ({ email: "you@example.com" }) },
		});
	}
	const request = new Request(site + path, { redirect: "manual", ...init });
	const response = await app.fetch(request, env, ctx);
	await waitOnExecutionContext(ctx);
	return response;
}

const signedIn = (path: string, init: RequestInit = {}) => fetchApp(path, init, env.ADMIN_AUD);

// A form sent from the admin page itself.
function post(path: string, fields: Record<string, string>) {
	return signedIn(path, {
		method: "POST",
		headers: { Origin: site, "Content-Type": "application/x-www-form-urlencoded" },
		body: new URLSearchParams(fields),
	});
}

// Someone opening a page in their browser.
const visit = (path: string, headers: Record<string, string> = {}) =>
	fetchApp(path, { headers: { "User-Agent": browser, ...headers } });

async function viewCount(subdirectory: string) {
	const row = await env.DB.prepare("SELECT COUNT(*) AS n FROM views WHERE subdirectory = ?")
		.bind(subdirectory)
		.first<{ n: number }>();
	return row!.n;
}

const acmeJob = {
	company: "Acme",
	role: "Senior Product Designer",
	status: "applied",
	applied_on: "2026-12-14",
	version: "/resume/acme",
	job_url: "https://jobs.example.com/acme/123",
	job_description: "We're hiring a designer.\n\nYou'll own our reporting tools & dashboards.",
};

beforeEach(async () => {
	await env.DB.batch([
		env.DB.prepare("DELETE FROM views"),
		env.DB.prepare("DELETE FROM applications"),
		env.DB.prepare(
			"INSERT INTO versions (subdirectory, company, layout) VALUES ('acme', 'Acme', '[]')",
		),
	]);
});

describe("the tracker", () => {
	it("is behind the admin sign-in", async () => {
		expect((await exports.default.fetch(`${site}/admin/applications`)).status).toBe(403);
		expect((await exports.default.fetch(`${site}/admin/applications/new`)).status).toBe(403);
	});

	it("saves an application and your copy of the job description, word for word", async () => {
		const response = await post("/admin/applications", acmeJob);
		expect(response.status).toBe(303);

		const row = await env.DB.prepare("SELECT * FROM applications").first<Application>();
		expect(row).toMatchObject({ company: "Acme", status: "applied", subdirectory: "acme" });
		expect(row!.job_description).toBe(acmeJob.job_description);
		expect(response.headers.get("location")).toBe(`/admin/applications/${row!.id}`);

		const list = await (await signedIn("/admin/applications")).text();
		expect(list).toContain("Senior Product Designer");
		expect(list).toContain("Not yet");
	});

	it("turns away a form that's missing something or doesn't fit", async () => {
		const bad = [
			{ ...acmeJob, company: "" },
			{ ...acmeJob, status: "hired" },
			{ ...acmeJob, applied_on: "last Tuesday" },
			{ ...acmeJob, job_url: "javascript:alert(1)" },
			{ ...acmeJob, version: "/resume/globex" },
		];
		for (const fields of bad) {
			expect((await post("/admin/applications", fields)).status, JSON.stringify(fields)).toBe(400);
		}
		const { results } = await env.DB.prepare("SELECT id FROM applications").all();
		expect(results).toHaveLength(0);
	});

	it("can say you sent your main resume, or none", async () => {
		await post("/admin/applications", { ...acmeJob, version: "/resume" });
		await post("/admin/applications", { ...acmeJob, version: "" });
		const { results } = await env.DB.prepare(
			"SELECT subdirectory FROM applications ORDER BY id",
		).all<Application>();
		expect(results.map((r) => r.subdirectory)).toEqual(["", null]);
	});

	it("saves edits", async () => {
		await post("/admin/applications", acmeJob);
		const { id } = (await env.DB.prepare("SELECT id FROM applications").first<{ id: number }>())!;
		await post(`/admin/applications/${id}`, { ...acmeJob, status: "interviewing" });
		const html = await (await signedIn(`/admin/applications/${id}`)).text();
		expect(html).toContain('value="interviewing" selected');
	});

	it("keeps an application when you delete its version, with no version", async () => {
		await post("/admin/applications", acmeJob);
		await visit("/resume/acme");
		await post("/admin/versions/acme/delete", { confirm: "1" });
		const row = await env.DB.prepare("SELECT subdirectory FROM applications").first<Application>();
		expect(row?.subdirectory).toBeNull();
		expect(await viewCount("acme")).toBe(0);
	});

	it("shows what you pasted as text, not as page code", async () => {
		await post("/admin/applications", {
			...acmeJob,
			job_description: "<script>alert(1)</script>",
		});
		const { id } = (await env.DB.prepare("SELECT id FROM applications").first<{ id: number }>())!;
		const html = await (await signedIn(`/admin/applications/${id}`)).text();
		expect(html).not.toContain("<script>alert(1)</script>");
		expect(html).toContain("&lt;script&gt;");
	});
});

describe("views", () => {
	it("counts someone opening a version's page", async () => {
		await visit("/resume/acme");
		await visit("/resume/acme");
		expect(await viewCount("acme")).toBe(2);

		await post("/admin/applications", acmeJob);
		const list = await (await signedIn("/admin/applications")).text();
		expect(list).toContain("2 times, last");
	});

	it("counts your main resume too", async () => {
		await visit("/resume");
		expect(await viewCount("")).toBe(1);
		const versions = await (await signedIn("/admin")).text();
		expect(versions).toContain("1× ·");
	});

	it("counts the PDF too", async () => {
		vi.spyOn(env.BROWSER, "quickAction").mockImplementation(
			async () => new Response("%PDF-1.7 test"),
		);
		await visit("/resume/acme.pdf");
		const view = await env.DB.prepare("SELECT kind FROM views").first<{ kind: string }>();
		expect(view?.kind).toBe("pdf");
		vi.restoreAllMocks();
	});

	it("doesn't count you, once you've opened your admin page", async () => {
		const admin = await signedIn("/admin");
		const cookie = admin.headers.get("set-cookie")!.split(";")[0]!;
		expect(cookie).toBe("resume_owner=1");
		await visit("/resume/acme", { Cookie: cookie });
		expect(await viewCount("acme")).toBe(0);
	});

	it("doesn't count link previews, scripts, or link checks", async () => {
		await visit("/resume/acme", { "User-Agent": "Slackbot-LinkExpanding 1.0" });
		await visit("/resume/acme", { "User-Agent": "LinkedInBot/1.0" });
		await visit("/resume/acme", { "User-Agent": "curl/8.7.1" });
		await fetchApp("/resume/acme", { method: "HEAD", headers: { "User-Agent": browser } });
		expect(await viewCount("acme")).toBe(0);
	});

	it("doesn't count versions that are off or don't exist", async () => {
		await env.DB.prepare("UPDATE versions SET live = 0").run();
		await visit("/resume/acme");
		await visit("/resume/globex");
		const { results } = await env.DB.prepare("SELECT * FROM views").all();
		expect(results).toHaveLength(0);
	});

	it("keeps when and where from, never who", async () => {
		const { results } = await env.DB.prepare("PRAGMA table_info(views)").all<{ name: string }>();
		expect(results.map((c) => c.name)).toEqual([
			"id",
			"subdirectory",
			"kind",
			"country",
			"viewed_at",
		]);
	});
});
```

```sh
npm run format
npm run typecheck
npm test
```

## Publish it

Your agent deploys, then sets up the new tables right away, online and on your computer:

```sh
npm run deploy
cf d1 migrations apply <your database id>
cf d1 migrations apply <your database id> --local --persist-to .cloudflare/state
```

## Record what you added

Nothing new on Cloudflare this time: the tables are in the D1 database you already have. Your agent notes in your project's `AGENTS.md` that the database now holds your tracker and job descriptions too, so deleting it deletes them. If you ever start over, your agent offers to save a copy first.

## Try it

- Open `yourdomain/admin/applications` and add the company you made a version for. Paste in the job description, and pick the version you sent.
- Open that company's link on your phone, then reload the tracker. Your Versions page shows the same count.
- Open the same link in the browser you're signed in with, and reload the tracker again.

## Check it works

- Without signing in, `/admin/applications` shows the sign-in page.
- Your application is in the tracker, with your copy of the job description.
- Opening your company's link on a device that isn't marked as yours shows up in the tracker. Your own browser and link previews don't.
