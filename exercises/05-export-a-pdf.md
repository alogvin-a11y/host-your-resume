---
description: "Give every version a PDF that always matches its web page, for forms that want an upload."
agent-instructions: |
  Teach, don't just report. The student builds with AI tools but may never
  have touched DNS, domains, or servers. Before each change, talk them
  through it in this order, in plain conversational sentences:

  1. What you're about to set up, in one sentence. "Next, we're going to
     give every version of your resume a PDF."
  2. The idea behind it, the first time it comes up, in a sentence or two
     with an everyday comparison. "Browser Run is a web browser that
     Cloudflare runs for your Worker. Your Worker hands it the page and
     asks it to print to PDF, the same as you'd do from your own browser's
     print menu." And: "R2 is a filing cabinet for files. Each PDF is filed
     there the first time it's made, so the next person gets the copy
     instead of waiting for a new one."
  3. What this specific change does, in those same plain words. "This
     files each PDF under a fingerprint of its page. Change one word on
     the page and the fingerprint changes, so a fresh PDF gets made the
     next time someone asks for it. Saving never has to print anything."
  4. Then ask for their OK, and wait for it.

  Leave record types, IP addresses, file names, and setting names out of
  what you say unless the student asks. Offer them instead ("want the
  technical details?"). Don't send a change list like "Added a browser
  binding and an R2 bucket, cached by SHA-256 of the HTML". Say "Every
  version now has a PDF link, and the PDF always matches the page." You
  write and run everything. The student only does what has to be theirs:
  turning on R2 in the dashboard if it isn't on yet, picking the paper
  size, and opening the PDFs.

  Do name the Cloudflare product when it first comes up, in plain words
  ("Cloudflare D1, Cloudflare's database", "Cloudflare Access", "R2,
  Cloudflare's file storage"): learning Cloudflare is part of the course.

  Stay on the course. Mention a problem outside it (an error on their
  existing site, say) once, with whether this course caused it, and: "When
  you're done with this Dev School course, ask your agent to look into
  this." Don't offer to investigate now, unless it blocks this exercise.

  This builds on the project from "Build your admin page". Read its
  `AGENTS.md` for where the resume lives and keep that as it is. Routes on
  a shared site (`/resume*`) already cover `/resume.pdf` and
  `/resume/<subdirectory>.pdf`, so nothing changes there. Always say "subdirectory" for the part after
  `/resume/`, never "slug".

  Choices that are the student's, asked one at a time and waited for:
  - The paper size: Letter or A4. Suggest one from the location in
    the master template (Letter for the US and Canada, A4 almost everywhere
    else), and set `PAPER` in `src/pdf.ts`.
  - Whether each page shows a "PDF" link at the top. Default yes. If they
    say no, remove the `{pdf && <a href={pdf}>PDF</a>}` line from
    `src/ResumePage.tsx` and the test that looks for the link; the PDF
    addresses still work.

  Before the first deploy, check R2 is on: `cf r2 buckets list`. If it
  fails because R2 isn't enabled on the account, the student turns it on
  in the dashboard (you can't): **R2** > **Overview**, then the checkout.
  Tell them before they start that Cloudflare asks for payment details,
  and that a few PDFs are far inside R2's free monthly allowance. Never
  suggest a paid plan. Wait until `cf r2 buckets list` succeeds. Browser
  Run needs nothing turned on.

  Free plan limits, so you can explain a 503 if one shows up: on Workers
  Free, Browser Run's Quick Actions (what the code uses) allow 10 minutes
  of browser time a day and one request every 10 seconds
  (https://developers.cloudflare.com/browser-run/limits/). Two fresh PDFs
  opened back to back can get a 503 on the second: wait ten seconds and
  reload. The daily time resets at the next UTC day, not in "a few
  minutes". A resume PDF takes a few seconds, and a page that hasn't
  changed is never printed again, so a student won't get near the daily
  limit in normal use. The tests use a stand-in for
  Browser Run and don't use any of it. If PDFs fail, the Worker answers
  "The PDF can't be made right now" (503) and logs Browser Run's reason;
  read it with `cf workers tail <name>` or in the dashboard before
  guessing.

  Local development: `npm run dev` prints PDFs with a Chrome it downloads
  to the student's computer the first time (the log says "Downloading
  browser"). It uses a local copy of the bucket, not the real one.

  Add to the project's `AGENTS.md` list of Cloudflare resources: the R2
  bucket (its name). Note there that a bucket has to be empty before it
  can be deleted: list its objects with
  `cf r2 objects list --bucket-name <name>`, delete them with
  `cf r2 objects bulk-delete --bucket-name <name> --body '[<keys>]' --force`,
  then `cf r2 buckets delete <name>`. If you turned R2 on for them, note
  that the R2 subscription is account-wide and starting over leaves it in
  place.

  Say this up front, when you introduce the PDFs, before building
  anything: nothing is printed when the student saves. A PDF is made on
  demand, the first time someone opens it after the page changed, and
  then kept for everyone after. So there's no "regenerate" step, no PDF
  that can go out of date, and no printing for versions nobody opens.
  Students often expect saving to rebuild the PDF; tell them before they
  guess, and call it out as the modern way this is built.

  Predict, then try: once the PDFs work, ask "You reword a bullet in your
  master template, and three of your versions show it. How many PDFs get
  printed the moment you press Save?" and wait. (None. Each version's PDF
  is printed the next time someone opens it, one each, and only for the
  ones that get opened.) Then have them change their company's version in
  the admin page and download its PDF again, and see the new one.
  Mention the one catch: the first person to open a PDF after a change
  waits a few seconds while it prints, so after a change it's worth
  opening the PDF once themselves.

  Redraw the picture from "Build your admin page", adding Browser Run and
  R2 behind the PDF addresses.

  Scenario question, after the try-it, using their real company: "Say a
  recruiter downloads your Acme PDF, and next week you switch Acme off. What happens to the link, and to
  the copy they downloaded?" (The link stops working, the same "Not found"
  as the page. Their downloaded copy is theirs to keep: a PDF can't be
  taken back once it's sent.) Wait for their answer, but don't hold up
  the exercise on it.

  Try-it before the check: the student opens `/resume.pdf` and their
  company's PDF (the PDF buttons on the admin page open them too), checks
  how they look, and opens one from their phone. Wait until they've
  opened them.

  Completion waits on "Check it works". Confirm the deployed version is the
  one serving (`cf workers deployments list --worker <name> --per-page 1`
  matches the deploy's version ID). Then YOU fetch, on their address:
  `/resume.pdf` and `/resume/<subdirectory>.pdf` each return 200 with
  `Content-Type: application/pdf`, a body that starts with `%PDF`, and
  `X-Robots-Tag: noindex, nofollow`. Fetching the same PDF again returns
  the same bytes. `/resume/nobody.pdf` returns 404. If the student has
  switched their main resume off, `/resume.pdf` returns 404 too; that's
  expected, so check a company's PDF instead and say why.
  `cf r2 objects list --bucket-name <bucket>` shows one PDF per version
  whose PDF has been opened (older ones are removed). Don't take the student's word for it, except for how the
  PDF looks, which only they can judge.

  Then move on to "Track your applications".
---

# Export a PDF

Plenty of application forms still want a file. In this exercise every version of your resume gets a PDF at its own address, like `yourdomain/resume/acme.pdf`, and that PDF always matches the web page. You never export, rename, or upload a file by hand again, and you never send an old one by mistake.

By the end, you'll have:

- A PDF of your resume at `yourdomain/resume.pdf`, and one for each company's version at `yourdomain/resume/<company>.pdf`.
- A "PDF" link at the top of each page, which doesn't show when the page is printed.
- PDFs that are never out of date: after you change something, the next PDF anyone opens is a fresh one.

## How it works

You could print each page to PDF from your own browser. The trouble starts the next time you change a highlight: every PDF you made is now out of date, and you have to remember which ones to redo.

Instead, your Worker makes the PDF itself, from the same page anyone sees at that address:

```text
/resume/acme.pdf ──▶ your Worker builds Acme's page, the same as /resume/acme
                          │
                          ├─ already filed a PDF of exactly this page? ──▶ send that
                          │
                          └─ no ──▶ Browser Run prints the page to PDF
                                       └──▶ file it in R2, then send it
```

Two Cloudflare products do the work:

- [Browser Run](https://developers.cloudflare.com/browser-run/) is a web browser that Cloudflare runs for your Worker. Your Worker hands it the page and asks for a PDF, the way you'd use your own browser's print menu. It uses the print styles your page already has from "Publish your resume": light colors, no buttons.
- [R2](https://developers.cloudflare.com/r2/) stores files. Each PDF is filed there under a fingerprint of its page. The same page always has the same fingerprint, and any change, even one letter, gives it a new one. So an unchanged page is printed once and then sent from R2, and a changed page always gets a fresh PDF.

Notice what's missing: there's no "update my PDFs" step. Saving a change on your admin page doesn't print anything. Your PDFs are made on demand: the next time anyone opens a PDF, your Worker sees its page has a new fingerprint, prints it once, and files it for everyone after. A recruiter can never download an out-of-date PDF, and a version nobody opens is never printed at all. The one catch: whoever opens a PDF first after a change waits a few seconds while it prints. So after you change something, open its PDF once yourself, and everyone after you gets the filed copy.

Both have free allowances that cover this many times over. On Workers Free, Browser Run gives you 10 minutes of browser time a day and [one PDF request every 10 seconds](https://developers.cloudflare.com/browser-run/limits/), and a resume takes a few seconds to print.

## Turn on R2

You do this once per account, in the dashboard. Your agent checks first and skips it if R2 is already on.

1. Open the [R2 overview](https://dash.cloudflare.com/?to=/:account/r2/overview).
2. Go through the checkout. Cloudflare asks for payment details, but storing a few PDFs is far inside R2's free monthly allowance.

## Add Browser Run and a bucket

Your agent adds two bindings to `cloudflare.config.ts`: `BROWSER` for Browser Run, and `PDFS` for an R2 bucket. For the first deploy, the bucket's binding has no name yet:

```ts
BROWSER: bindings.browser(),
PDFS: bindings.r2(),
```

The first deploy creates the bucket, named after your Worker (`resume-pdfs`). After that, your agent adds the bucket's name to the binding, the way it added the database's ID. This is the file with the name in. Keep `domains` or `triggers` as they were:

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
			// A browser that prints your pages to PDF.
			BROWSER: bindings.browser(),
			// Where the PDFs are kept.
			PDFS: bindings.r2({ name: "resume-pdfs" }),
		},
	},
});
```

The bucket is private: nobody can open it directly. A PDF only leaves it through your Worker, which checks first that the version is on.

## Print a page to PDF

`src/pdf.ts` does the printing and the filing. You pick the paper size: Letter in the US and Canada, A4 almost everywhere else.

```ts title="src/pdf.ts"
import { env } from "cloudflare:workers";
import { MAIN } from "./versions.ts";

// The paper size of every PDF: "letter" in the US and Canada, "a4" most other places.
const PAPER = "letter";

// A short fingerprint of the page. The same page always gives the same
// fingerprint, and any change to it, even one letter, gives a new one.
async function fingerprint(html: string): Promise<string> {
	const digest = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(html));
	return [...new Uint8Array(digest)]
		.slice(0, 16)
		.map((b) => b.toString(16).padStart(2, "0"))
		.join("");
}

// Where a version's PDFs are kept in R2: "resume" for your main resume,
// "resume/acme" for /resume/acme.
export function pdfFolder(subdirectory: string): string {
	return subdirectory === MAIN ? "resume" : `resume/${subdirectory}`;
}

// The PDF of a page, kept in its version's folder. Each PDF is saved under the
// page's fingerprint, so a page that hasn't changed is never printed twice, and a page
// that has changed always gets a new PDF.
export async function pdfOf(
	folder: string,
	html: string,
	waitUntil: (promise: Promise<unknown>) => void,
): Promise<ReadableStream | ArrayBuffer> {
	const key = `${folder}/${await fingerprint(html)}.pdf`;
	const saved = await env.PDFS.get(key);
	if (saved) return saved.body;

	// Print the page with Browser Run. It uses the page's print styles, the
	// same ones your browser's print preview shows.
	const response = await env.BROWSER.quickAction("pdf", { html, pdfOptions: { format: PAPER } });
	// It can say no, for example once today's free browser time is used up.
	if (!response.ok) {
		throw new Error(`Browser Run answered ${response.status}: ${await response.text()}`);
	}
	const pdf = await response.arrayBuffer();
	await env.PDFS.put(key, pdf, { httpMetadata: { contentType: "application/pdf" } });
	// Afterwards, remove this page's older PDFs, so R2 keeps one per page.
	waitUntil(removePdfs(folder, key));
	return pdf;
}

// Removes a folder's PDFs, except `keep`. Deleting a version removes them all.
export async function removePdfs(folder: string, keep?: string): Promise<void> {
	// The "/" keeps this to the folder itself: "resume/" lists only /resume's
	// PDFs, not the ones in "resume/acme/".
	const { objects } = await env.PDFS.list({ prefix: `${folder}/`, delimiter: "/" });
	const older = objects.map((o) => o.key).filter((key) => key !== keep);
	if (older.length) await env.PDFS.delete(older);
}

// The file name a PDF downloads as: "Jane Doe Resume.pdf". Plain letters only
// in `filename`; `filename*` keeps accents for browsers that support it.
export function pdfHeaders(name: string): Record<string, string> {
	const file = `${name} Resume.pdf`;
	const plain = file.normalize("NFKD").replace(/[^A-Za-z0-9 .-]/g, "");
	return {
		"Content-Type": "application/pdf",
		"Content-Disposition": `inline; filename="${plain}"; filename*=UTF-8''${encodeURIComponent(file)}`,
		// Don't let browsers keep a copy, so switching a version off works right away.
		"Cache-Control": "no-store",
	};
}
```

[`quickAction("pdf")`](https://developers.cloudflare.com/browser-run/quick-actions/pdf-endpoint/) opens the page in Browser Run, prints it, and closes the browser, in one call. The text in the PDF is real text, not a picture, so the systems that read resumes on application sites can read it.

## Make it print well

Three small changes to `src/themes.ts` tidy up the printed page, in your browser's print preview and in the PDF alike. In the `@media print` rule, a job is never split across two pages, and a section heading never sits alone at the bottom of one. A new `@page` rule gives every page a margin. Your agent replaces the `@media print{…}` line with these two:

```ts
@media print{:root,:root[data-mode]{${light}}.no-print{display:none!important}body{padding:0}.entry{break-inside:avoid}h2{break-after:avoid}}
@page{margin:0.6in}
```

And the toolbar's style now covers links too, for the PDF link. It replaces the last line, `.toolbar button{…}`;`:

```ts
.toolbar button,.toolbar a{font:inherit;font-size:.85rem;padding:.35rem .7rem;border:1px solid var(--rule);border-radius:999px;background:var(--background);color:var(--text);cursor:pointer;text-decoration:none}`;
```

`src/ResumePage.tsx` gets a `pdf` address and shows a "PDF" link at the top of the page, next to the light/dark switch if you have one. It's in the toolbar, which doesn't print, so it never shows in the PDF itself. If you'd rather not have the link, your agent leaves it out; the PDF addresses still work. The new `ResumePage({ … }) {` signature replaces the old one:

```tsx
// `order` is which sections to show, and in what order. `pdf` is the
// address of this page's PDF, for the link at the top.
export function ResumePage({
	resume,
	theme,
	order = SECTIONS,
	pdf,
}: {
	resume: Resume;
	theme: ThemeName;
	order?: readonly Section[];
	pdf?: string;
}) {
```

And this toolbar replaces the `{site.colorMode === "switch" && (…)}` one at the top of `<body>`:

```tsx
					{(pdf || site.colorMode === "switch") && (
						<div class="toolbar no-print">
							{pdf && <a href={pdf}>PDF</a>}
							{site.colorMode === "switch" && (
								<button id="mode-switch" type="button">
									Light / dark
								</button>
							)}
						</div>
					)}
```

On the admin page, each version gets a PDF button. In `src/VersionList.tsx`, it goes just before the `Open ↗` link in each card's footer:

```tsx
							<a class="btn ghost" href={`${pathOf(v)}.pdf`} target="_blank">
								PDF
							</a>
```

## Serve the PDFs

`src/index.tsx` builds each page's HTML once, with `pageOf`, and uses it for both the web page and its PDF. That's what keeps them the same. A PDF only exists while its version is on, the same as its page, and that includes your main resume's. If Browser Run can't print, visitors get a short "try again in a few minutes" instead of a broken file. Everything else stays the same:

```tsx title="src/index.tsx"
import { type Context, Hono } from "hono";
import { admin } from "./admin.tsx";
import { NotFoundPage } from "./NotFoundPage.tsx";
import { pdfFolder, pdfHeaders, pdfOf } from "./pdf.ts";
import { ResumePage } from "./ResumePage.tsx";
import { isThemeName } from "./themes.ts";
import { findLiveVersion, getMaster, MAIN, SUBDIRECTORY, tailor } from "./versions.ts";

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

// Shows a live version, or "Not found".
async function show(c: Context, subdirectory: string, theme?: string) {
	const page = await pageOf(subdirectory, theme);
	return page ? c.html(page.html) : c.html(<NotFoundPage />, 404);
}

// Sends a live version's PDF, printing it first if the page changed since last time.
async function sendPdf(c: Context, subdirectory: string) {
	const page = await pageOf(subdirectory);
	if (!page) return c.html(<NotFoundPage />, 404);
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

// The home page sends visitors to your main resume, or says "Not found" while
// it's switched off. On a domain shared with a site, routes never send the
// home page here, so this only answers on workers.dev.
app.get("/", async (c) =>
	(await findLiveVersion(MAIN)) ? c.redirect("/resume") : c.html(<NotFoundPage />, 404),
);

export default app;
```

The PDF route comes before the page route, so `/resume/acme.pdf` is a PDF and not a company called "acme.pdf". Every PDF gets the same "don't list this" header as the pages.

When you delete a version on the admin page, its PDFs go too. In `src/admin.tsx`, one new import:

```tsx
import { pdfFolder, removePdfs } from "./pdf.ts";
```

And the delete route empties the version's folder in R2 after deleting the version:

```tsx
	await deleteVersion(version.subdirectory);
	await removePdfs(pdfFolder(version.subdirectory));
	return c.redirect("/admin", 303);
```

## Test it

The tests use a stand-in for Browser Run, so they run in a moment and don't use your browser time. They check that a PDF is printed from exactly the page's HTML, printed once and then kept, printed again when its version changes, never made for a version that's off, removed along with a deleted version, and that visitors get a clear message when Browser Run can't print:

```ts title="test/pdf.test.ts"
import { createExecutionContext, waitOnExecutionContext } from "cloudflare:test";
import { env } from "cloudflare:workers";
import { afterEach, beforeEach, expect, it, type MockInstance, vi } from "vite-plus/test";
import app from "../src/index.tsx";

// The HTML that Browser Run was asked to print, one entry per PDF.
let printed: string[] = [];
let browser: MockInstance<Env["BROWSER"]["quickAction"]>;

beforeEach(async () => {
	// Stand in for Browser Run, so the tests don't use up your browser time.
	printed = [];
	browser = vi.spyOn(env.BROWSER, "quickAction").mockImplementation(async (_action, options) => {
		printed.push("html" in options ? options.html : "");
		return new Response("%PDF-1.7 test");
	});

	const { objects } = await env.PDFS.list();
	if (objects.length) await env.PDFS.delete(objects.map((o) => o.key));
	await env.DB.prepare(
		"INSERT INTO versions (subdirectory, company, headline, layout) VALUES ('acme', 'Acme', 'Designer for data-heavy products', '[]')",
	).run();
});

afterEach(() => {
	vi.restoreAllMocks();
});

// What a PDF response contains, as text (the test PDFs are plain text).
async function body(response: Response) {
	return new TextDecoder().decode(await response.arrayBuffer());
}

// Fetches a page and waits for the Worker's cleanup afterwards.
async function get(path: string) {
	const ctx = createExecutionContext();
	const response = await app.fetch(new Request(`https://example.com${path}`), env, ctx);
	await waitOnExecutionContext(ctx);
	return response;
}

it("prints /resume as a PDF, from the same HTML as the page", async () => {
	const response = await get("/resume.pdf");
	expect(response.status).toBe(200);
	expect(response.headers.get("content-type")).toBe("application/pdf");
	expect(response.headers.get("content-disposition")).toContain("Resume.pdf");
	expect(response.headers.get("x-robots-tag")).toContain("noindex");
	expect(await body(response)).toBe("%PDF-1.7 test");
	expect(printed).toEqual([await (await get("/resume")).text()]);
});

it("prints a page once, then keeps the PDF", async () => {
	await get("/resume.pdf");
	const again = await get("/resume.pdf");
	expect(await body(again)).toBe("%PDF-1.7 test");
	expect(printed).toHaveLength(1);
});

it("prints a company's version, and prints it again when it changes", async () => {
	await get("/resume/acme.pdf");
	expect(printed[0]).toContain("Designer for data-heavy products");

	await env.DB.prepare(
		"UPDATE versions SET headline = 'Edited headline' WHERE subdirectory = 'acme'",
	).run();
	await get("/resume/acme.pdf");
	expect(printed).toHaveLength(2);
	expect(printed[1]).toContain("Edited headline");

	// Only the newest PDF is kept.
	const { objects } = await env.PDFS.list({ prefix: "resume/acme/" });
	expect(objects).toHaveLength(1);
});

it("has no PDF for a version that's off or doesn't exist", async () => {
	expect((await get("/resume/acme.pdf")).status).toBe(200);
	await env.DB.prepare("UPDATE versions SET live = 0").run();
	for (const path of [
		"/resume/acme.pdf",
		"/resume.pdf",
		"/resume/nobody.pdf",
		"/resume/..%2Facme.pdf",
	]) {
		expect((await get(path)).status, path).toBe(404);
	}
	// Only the one PDF printed while it was on.
	expect(printed).toHaveLength(1);
});

it("removes a version's PDFs when you delete it, and only that version's", async () => {
	await get("/resume.pdf");
	await get("/resume/acme.pdf");
	const ctx = createExecutionContext();
	Object.defineProperty(ctx, "access", {
		value: { aud: env.ADMIN_AUD, getIdentity: async () => ({ email: "you@example.com" }) },
	});
	const request = new Request("https://example.com/admin/versions/acme/delete", {
		method: "POST",
		headers: { Origin: "https://example.com", "Content-Type": "application/x-www-form-urlencoded" },
		body: "confirm=1",
	});
	expect((await app.fetch(request, env, ctx)).status).toBe(303);
	const { objects } = await env.PDFS.list();
	expect(objects.map((o) => o.key)).toEqual([expect.stringMatching(/^resume\/[0-9a-f]+\.pdf$/)]);
});

it("says so when Browser Run can't make the PDF", async () => {
	browser.mockImplementation(
		async () => new Response("Browser time limit exceeded for today", { status: 429 }),
	);
	const response = await get("/resume.pdf");
	expect(response.status).toBe(503);
	expect((await env.PDFS.list()).objects).toHaveLength(0);
});

it("links each page to its PDF", async () => {
	expect(await (await get("/resume")).text()).toContain('href="/resume.pdf"');
	expect(await (await get("/resume/acme")).text()).toContain('href="/resume/acme.pdf"');
});
```

```sh
npm run format
npm run typecheck
npm test
```

On your computer, `npm run dev` prints PDFs too. The first time, it downloads a copy of Chrome to do it.

## Publish it

```sh
npm run deploy
```

The first deploy creates the bucket. Your agent adds its name to `cloudflare.config.ts` and deploys again.

## Record what you added

Your agent adds the R2 bucket to the list of Cloudflare resources in your project's `AGENTS.md`, with a note that a bucket has to be emptied before it can be deleted.

## Try it

- Open `yourdomain/resume.pdf`, and your company's PDF at `yourdomain/resume/<company>.pdf`. Check how they look.
- Open one on your phone.
- In the admin page, change your company's version (hide a bullet, or move one up), save it, then download its PDF again.

## Check it works

- `yourdomain/resume.pdf` and `yourdomain/resume/<company>.pdf` download as PDFs named after you, and they match their pages.
- Downloading the same PDF twice gives the same file. After you change the version, you get a new one.
- A company with no version, or a version that's switched off (your main resume included), has no PDF: "Not found".
