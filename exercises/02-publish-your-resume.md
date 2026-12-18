---
description: "Turn the resume you already have into a web page at yourdomain/resume, in a look you choose."
agent-instructions: |
  Teach, don't just report. The student builds with AI tools but may never
  have touched DNS, domains, or servers. Before each change, talk them
  through it in this order, in plain conversational sentences:

  1. What you're about to set up, in one sentence. "Next, we're going to
     turn your resume into a web page."
  2. The idea behind it, the first time it comes up, in a sentence or two
     with an everyday comparison. "Your resume becomes a data file, a
     bit like a filled-in form: the page reads the form and lays it out, so
     changing the look never touches your words."
  3. What this specific change does, in those same plain words. "This copies the
     jobs from your resume into that form, word for word."
  4. Then ask for their OK, and wait for it.

  Leave record types, IP addresses, file names, and setting names out of
  what you say unless the student asks. Offer them instead ("want the
  technical details?"). Don't send a change list like "Created
  src/resume.json, src/themes.ts, set colorMode auto". Say "Your resume is
  in, and I've set it up to switch between light and dark to match each
  visitor's device." You write and run everything. The student only does what has to
  be theirs: choosing what goes on the page, picking the look, and opening
  the page on their phone.

  Do name the Cloudflare product when it first comes up, in plain words
  ("Cloudflare D1, Cloudflare's database", "Cloudflare Access", "R2,
  Cloudflare's file storage"): learning Cloudflare is part of the course.

  Stay on the course. Mention a problem outside it (an error on their
  existing site, say) once, with whether this course caused it, and: "When
  you're done with this Dev School course, ask your agent to look into
  this." Don't offer to investigate now, unless it blocks this exercise.

  This builds on the project from "Claim your domain". Read its `AGENTS.md`
  for where the resume lives (whole domain, routes on a shared site, or
  workers.dev) and keep that as it is. Read this course's interview for
  one look or a few, and the color mode, and confirm them. Ask for their
  resume and see its format yourself; the body's "Bring your resume"
  table covers each one.

  Bring it in as it is. This course presents the student's resume; it never
  writes or rewrites it. Copy every word exactly. If you notice a typo or a
  date that looks wrong, point it out and let the student decide. Don't
  reword, reorder, summarize, or add anything. If you can't read their file
  type, ask them to export it as a PDF. Read their file where it is; don't
  copy the original into the project. Show the student what you pulled out,
  section by section, and wait for them to confirm or correct it.

  Fit the code to their resume, not the other way round. Set `SECTIONS` to
  the order their resume uses. If it has a section the example lacks
  (volunteering, awards, languages, publications), add it to `Resume`,
  `SECTIONS`, `SECTION_TITLES`, and the page with JSON Resume's field
  names; never drop it or fold it into another section. Dates are stored
  as `YYYY-MM` and shown as "Mar 2021": tell the student, and keep their
  own text for anything that isn't a date.

  Redraw the picture from "Claim your domain", adding only one piece:
  `resume.json` feeding the Worker.

  Privacy review ("Decide what stays private"): go through every contact
  detail you found, recommend what the body says, and let the student
  decide each one. Before you start, ask them one scenario question and
  wait: "Picture a recruiter forwarding your link to fifty people you've
  never met. Which of these details are you happy for all of them to
  have?" Recommend the email address from "Claim your domain" if they set
  one up. When you mention Burner or Cloaked, always say they're
  suggestions, not endorsements, and that the student should check the
  price and privacy terms themselves.

  Looks: once the page is built, start `npm run dev` and show the student
  all three themes before they choose, with the local
  `/resume?theme=classic`, `?theme=modern`, and `?theme=minimal` links.
  "One look": keep only the theme they pick in
  `themes` and make it the default. "A few to pick from": keep the ones
  they like and ask which is the default. Set `colorMode` from their color
  answer: light, dark, auto (follow the device), or switch (a button).

  Add the `AGENTS.md` note "Publish it" describes.

  Try-it steps come before the check: have the student open the page on
  their phone, open their browser's print preview to see the printed
  version, and (in switch mode) press the switch. Wait for them to say
  they've looked.

  Completion waits on "Check it works". Confirm the deployed version is
  the one serving (`cf workers deployments list --worker <name>
  --per-page 1` matches the deploy's version ID), then fetch the pages
  yourself: `/resume` returns 200, shows the student's name and the contact
  details they chose and nothing they left out, and has the
  `X-Robots-Tag: noindex, nofollow` header. Each theme link they kept
  works. Don't take the student's word for it.

  Then move on to "Tailor it per company".
---

# Publish your resume

A PDF gets attached, downloaded, and forgotten in a folder. A web page is always the latest version, reads well on a phone, and is one link to share. In this exercise you'll turn the resume you already have into a page at `yourdomain/resume`, in a look you choose.

This is about presenting your resume, not writing it. Your agent brings in your resume word for word. It won't rewrite anything. If it spots something that looks like a typo, it asks you.

By the end, you'll have:

- Your resume at `yourdomain/resume` (or your `workers.dev` address), replacing the placeholder.
- A look you picked, in light mode, dark mode, or both.
- A version that prints cleanly, which the PDF exercise builds on later.

## How it works

Your resume becomes a data file, `resume.json`, and the Worker builds the page from it each time someone visits:

```text
visitor ──▶ yourdomain/resume ──▶ Cloudflare ──▶ your Worker ──▶ the page, in the look you chose
                                                      ▲
                                                 resume.json
```

Keeping your words separate from the look is what makes the rest of the course possible. Changing the theme never touches your words, and in the next exercise each company's version starts from this same file.

The file follows [JSON Resume](https://jsonresume.org/schema), an open standard for resumes, so it isn't tied to this course. It has sections for your basics (name, title, contact details), work, projects, education, certifications, and skills. A section you don't have just stays empty, and if yours has one that isn't here, like volunteering or awards, your agent adds it.

## Bring your resume

Tell your agent where your resume is. It reads it where it is, and doesn't copy the original into the project:

| You have | What to give your agent |
| --- | --- |
| A PDF | The file. |
| A Word document | The `.docx` file. |
| A Google Doc | **File** > **Download** > **PDF Document**, then the file. |
| Your LinkedIn profile | On your profile, the **More** (or **Resources**) button > **Save to PDF**, then the file. |
| Plain text or Markdown | The file, or paste it into the chat. |

Your agent shows you what it found, section by section. Check it: anything it misread, you correct now.

## Decide what stays private

Your resume page is public. Anyone with the link can read it, and links get forwarded. Your agent goes through each contact detail with you, and you decide what goes on the page:

| Detail | Recommendation |
| --- | --- |
| Street address | Leave it off. City and state, or "Remote", is all an employer needs. |
| Email | Use the address on your domain from "Claim your domain", like `jobs@janedoe.dev`, rather than your personal one. You can switch it off once your search is over. No domain yet? Use a separate address just for applications. |
| Phone | Use a dedicated number for job applications, or leave it off: most recruiters email first. |
| Date of birth, photo, ID numbers | Leave them off. |
| References | "Available on request", not their names and numbers. |

A few services give you a separate phone number or email address for this. These are suggestions, not endorsements: check what each costs and how it handles your data before you sign up.

- [Burner](https://www.burnerapp.com/): a second phone number.
- [Cloaked](https://www.cloaked.com/): phone numbers and email addresses.

## Turn it into resume.json

Your agent writes what it found into `src/resume.json`, word for word. Here's the example it starts from, for a made-up Jane Doe:

```json title="src/resume.json"
{
	"basics": {
		"name": "Jane Doe",
		"label": "Product Designer",
		"email": "jobs@janedoe.dev",
		"phone": "(555) 010-0100",
		"url": "https://janedoe.dev",
		"summary": "Product designer with eight years of experience turning messy workflows into tools people enjoy using.",
		"location": { "city": "Denver", "region": "CO" },
		"profiles": [
			{
				"network": "LinkedIn",
				"username": "janedoe",
				"url": "https://www.linkedin.com/in/janedoe"
			},
			{ "network": "GitHub", "username": "janedoe", "url": "https://github.com/janedoe" }
		]
	},
	"work": [
		{
			"name": "Acme Analytics",
			"position": "Senior Product Designer",
			"startDate": "2021-03",
			"summary": "Lead designer for the reporting product.",
			"highlights": [
				"Redesigned the report builder, cutting a new user's time to first report from 20 minutes to 4.",
				"Built the design system used by six product teams & two partner agencies."
			]
		},
		{
			"name": "Brightside Health",
			"position": "Product Designer",
			"startDate": "2017-06",
			"endDate": "2021-02",
			"highlights": [
				"Designed the patient scheduling app, rated 4.8 stars on the App Store.",
				"Ran weekly usability sessions with clinic staff."
			]
		}
	],
	"education": [
		{
			"institution": "University of Colorado",
			"studyType": "BFA",
			"area": "Graphic Design",
			"endDate": "2017-05"
		}
	],
	"skills": [
		{ "name": "Design", "keywords": ["Figma", "Prototyping", "Design systems"] },
		{ "name": "Research", "keywords": ["Usability testing", "Interviews"] }
	]
}
```

Next to it, `src/resume.ts` describes the file's shape, and names the sections a resume can have, in the order the page shows them. Your agent puts them in the order your resume has them. When something in `resume.json` doesn't fit (say, a job with no title), the project's checks fail before anything goes live:

```ts title="src/resume.ts"
// The shape of resume.json. It follows the JSON Resume standard
// (https://jsonresume.org/schema), trimmed to the parts this site shows.
// Every field except the name is optional, so a resume can leave out anything.

export interface Resume {
	basics: {
		name: string;
		label?: string;
		email?: string;
		phone?: string;
		url?: string;
		summary?: string;
		// City and region only. A street address doesn't belong on a public page.
		location?: { city?: string; region?: string; countryCode?: string };
		profiles?: { network: string; username?: string; url: string }[];
	};
	work?: {
		name: string;
		position: string;
		location?: string;
		startDate?: string;
		endDate?: string;
		summary?: string;
		highlights?: string[];
	}[];
	projects?: {
		name: string;
		description?: string;
		url?: string;
		startDate?: string;
		endDate?: string;
		highlights?: string[];
	}[];
	education?: {
		institution: string;
		studyType?: string;
		area?: string;
		startDate?: string;
		endDate?: string;
	}[];
	certificates?: { name: string; issuer?: string; date?: string }[];
	skills?: { name: string; keywords?: string[] }[];
}

// The sections a resume can have, in the order they're shown, and their headings.
export const SECTIONS = ["work", "projects", "education", "certificates", "skills"] as const;
export type Section = (typeof SECTIONS)[number];
export const SECTION_TITLES: Record<Section, string> = {
	work: "Experience",
	projects: "Projects",
	education: "Education",
	certificates: "Certifications",
	skills: "Skills",
};

import data from "./resume.json" with { type: "json" };

// Assigning to the type makes the typecheck catch a malformed resume.json.
export const resume: Resume = data;
```

## Choose a look

`src/themes.ts` holds three themes: **Classic**, **Modern**, and **Minimal**. Each sets the fonts, an accent color, and a light and a dark set of colors. The layout is the same in all three.

Once the page is built (the next section), your agent starts it on your computer with `npm run dev` and shows you each one by adding `?theme=` to the address, like `http://localhost:5173/resume?theme=modern`. If you want one look, it keeps only that theme. If you want a few to pick from, it keeps the ones you like, and you choose which one `/resume` shows.

`colorMode` decides light and dark:

| `colorMode` | What visitors see |
| --- | --- |
| `light` | Always light. |
| `dark` | Always dark. |
| `auto` | Light or dark, following each visitor's device setting. |
| `switch` | Follows the device to start, with a button to change it. The page remembers their choice. |

Printing always uses the light colors and hides the button.

```ts title="src/themes.ts"
// How the resume looks. Each theme sets fonts, an accent color, and a light
// and a dark palette. The page's layout is the same in every theme.

export type ColorMode = "light" | "dark" | "auto" | "switch";

interface Palette {
	background: string;
	text: string;
	muted: string;
	accent: string;
	rule: string;
}

interface Theme {
	label: string;
	bodyFont: string;
	headingFont: string;
	light: Palette;
	dark: Palette;
}

export const themes = {
	classic: {
		label: "Classic",
		bodyFont: "Georgia, 'Times New Roman', serif",
		headingFont: "Georgia, 'Times New Roman', serif",
		light: {
			background: "#ffffff",
			text: "#1f2328",
			muted: "#57606a",
			accent: "#1f4e79",
			rule: "#d0d7de",
		},
		dark: {
			background: "#14171a",
			text: "#e6edf3",
			muted: "#9da7b3",
			accent: "#7fb2e5",
			rule: "#30363d",
		},
	},
	modern: {
		label: "Modern",
		bodyFont: "system-ui, -apple-system, 'Segoe UI', sans-serif",
		headingFont: "system-ui, -apple-system, 'Segoe UI', sans-serif",
		light: {
			background: "#fbfbfd",
			text: "#111827",
			muted: "#6b7280",
			accent: "#f6821f",
			rule: "#e5e7eb",
		},
		dark: {
			background: "#0b0f17",
			text: "#f3f4f6",
			muted: "#9ca3af",
			accent: "#fbad41",
			rule: "#1f2937",
		},
	},
	minimal: {
		label: "Minimal",
		bodyFont: "'Helvetica Neue', Arial, sans-serif",
		headingFont: "'Helvetica Neue', Arial, sans-serif",
		light: {
			background: "#ffffff",
			text: "#000000",
			muted: "#555555",
			accent: "#000000",
			rule: "#e0e0e0",
		},
		dark: {
			background: "#000000",
			text: "#ffffff",
			muted: "#aaaaaa",
			accent: "#ffffff",
			rule: "#333333",
		},
	},
} satisfies Record<string, Theme>;

export type ThemeName = keyof typeof themes;

// The site's settings, from the course interview.
export const site: { defaultTheme: ThemeName; colorMode: ColorMode } = {
	defaultTheme: "classic",
	colorMode: "auto",
};

export function isThemeName(name: string | undefined): name is ThemeName {
	return name !== undefined && Object.hasOwn(themes, name);
}

function vars(p: Palette): string {
	return `--background:${p.background};--text:${p.text};--muted:${p.muted};--accent:${p.accent};--rule:${p.rule};`;
}

// Builds the stylesheet for one theme and color mode. Printing (and the PDF
// later in the course) always uses the light palette.
export function stylesheet(name: ThemeName, mode: ColorMode): string {
	const t = themes[name];
	const light = vars(t.light);
	const dark = vars(t.dark);
	const colors =
		mode === "light"
			? `:root{${light}color-scheme:light}`
			: mode === "dark"
				? `:root{${dark}color-scheme:dark}`
				: `:root{${light}color-scheme:light dark}
@media (prefers-color-scheme:dark){:root:not([data-mode=light]){${dark}}}
:root[data-mode=dark]{${dark}}
:root[data-mode=light]{${light}}`;

	return `${colors}
@media print{:root,:root[data-mode]{${light}}.no-print{display:none!important}body{padding:0}}
*{box-sizing:border-box}
body{margin:0;padding:2.5rem 1.25rem;background:var(--background);color:var(--text);font:16px/1.55 ${t.bodyFont}}
main{max-width:46rem;margin:0 auto}
h1,h2,h3{font-family:${t.headingFont};line-height:1.2;margin:0}
h1{font-size:2.25rem}
h2{font-size:.85rem;letter-spacing:.08em;text-transform:uppercase;color:var(--accent);border-bottom:1px solid var(--rule);padding-bottom:.35rem;margin:2rem 0 .75rem}
h3{font-size:1.05rem}
a{color:var(--accent)}
.label{font-size:1.15rem;color:var(--muted);margin:.25rem 0 .75rem}
.contact{display:flex;flex-wrap:wrap;gap:.25rem 1rem;padding:0;margin:0;list-style:none;color:var(--muted)}
.entry{margin-bottom:1.1rem}
.entry header{display:flex;justify-content:space-between;gap:1rem;flex-wrap:wrap}
.when{color:var(--muted);white-space:nowrap}
.org{color:var(--muted)}
ul.highlights{margin:.35rem 0 0;padding-left:1.2rem}
.skills{display:grid;grid-template-columns:max-content 1fr;gap:.25rem 1rem;margin:0}
.skills dt{font-weight:600}
.skills dd{margin:0}
.toolbar{position:fixed;top:1rem;right:1rem;display:flex;gap:.5rem}
.toolbar button{font:inherit;font-size:.85rem;padding:.35rem .7rem;border:1px solid var(--rule);border-radius:999px;background:var(--background);color:var(--text);cursor:pointer}`;
}

// The light/dark switch, used only in "switch" mode. It remembers the
// visitor's choice in their browser.
export const modeSwitchScript = `(() => {
	const root = document.documentElement;
	const saved = localStorage.getItem("resume-mode");
	if (saved) root.dataset.mode = saved;
	document.getElementById("mode-switch")?.addEventListener("click", () => {
		const dark = root.dataset.mode ? root.dataset.mode === "dark" : matchMedia("(prefers-color-scheme: dark)").matches;
		root.dataset.mode = dark ? "light" : "dark";
		localStorage.setItem("resume-mode", root.dataset.mode);
	});
})();`;
```

## Build the page

`src/ResumePage.tsx` lays out each section of `resume.json`, in order. Each section is drawn on its own, so later on a version of your resume can show fewer sections or put them in a different order. Your resume's text goes into the page as text, never as code, and links only ever go to web addresses or your email. The first line of the page, `<!DOCTYPE html>`, tells browsers to use today's layout rules rather than old compatibility ones:

```tsx title="src/ResumePage.tsx"
import { raw } from "hono/html";
import { type Resume, type Section, SECTION_TITLES, SECTIONS } from "./resume.ts";
import { modeSwitchScript, site, stylesheet, type ThemeName } from "./themes.ts";

const MONTHS = ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"];

// "2021-03" -> "Mar 2021", "2017" -> "2017".
function formatDate(date: string | undefined): string {
	if (!date) return "";
	const [year, month] = date.split("-");
	const name = month ? MONTHS[Number(month) - 1] : undefined;
	return name ? `${name} ${year}` : (year ?? "");
}

export function dateRange(start?: string, end?: string): string {
	if (!start && !end) return "";
	if (!start) return formatDate(end);
	return `${formatDate(start)} – ${end ? formatDate(end) : "Present"}`;
}

// Only link to web addresses, never to anything a browser would run.
function safeUrl(url: string | undefined): string | undefined {
	return url && /^https?:\/\//i.test(url) ? url : undefined;
}

// How each section of the resume looks. A section with nothing in it is left out.
const sections: Record<Section, (resume: Resume) => unknown> = {
	work: (resume) =>
		resume.work?.length ? (
			<section>
				<h2>{SECTION_TITLES.work}</h2>
				{resume.work.map((job) => (
					<article class="entry">
						<header>
							<h3>
								{job.position} <span class="org">· {job.name}</span>
							</h3>
							<span class="when">{dateRange(job.startDate, job.endDate)}</span>
						</header>
						{job.summary && <p>{job.summary}</p>}
						{job.highlights?.length ? (
							<ul class="highlights">
								{job.highlights.map((h) => (
									<li>{h}</li>
								))}
							</ul>
						) : null}
					</article>
				))}
			</section>
		) : null,

	projects: (resume) =>
		resume.projects?.length ? (
			<section>
				<h2>{SECTION_TITLES.projects}</h2>
				{resume.projects.map((p) => {
					const url = safeUrl(p.url);
					return (
						<article class="entry">
							<header>
								<h3>{url ? <a href={url}>{p.name}</a> : p.name}</h3>
								<span class="when">{dateRange(p.startDate, p.endDate)}</span>
							</header>
							{p.description && <p>{p.description}</p>}
							{p.highlights?.length ? (
								<ul class="highlights">
									{p.highlights.map((h) => (
										<li>{h}</li>
									))}
								</ul>
							) : null}
						</article>
					);
				})}
			</section>
		) : null,

	education: (resume) =>
		resume.education?.length ? (
			<section>
				<h2>{SECTION_TITLES.education}</h2>
				{resume.education.map((e) => (
					<article class="entry">
						<header>
							<h3>
								{[e.studyType, e.area].filter(Boolean).join(", ")}{" "}
								<span class="org">· {e.institution}</span>
							</h3>
							<span class="when">{dateRange(e.startDate, e.endDate)}</span>
						</header>
					</article>
				))}
			</section>
		) : null,

	certificates: (resume) =>
		resume.certificates?.length ? (
			<section>
				<h2>{SECTION_TITLES.certificates}</h2>
				<ul class="highlights">
					{resume.certificates.map((c) => (
						<li>
							{c.name}
							{c.issuer && `, ${c.issuer}`}
							{c.date && ` (${formatDate(c.date)})`}
						</li>
					))}
				</ul>
			</section>
		) : null,

	skills: (resume) =>
		resume.skills?.length ? (
			<section>
				<h2>{SECTION_TITLES.skills}</h2>
				<dl class="skills">
					{resume.skills.map((s) => (
						<>
							<dt>{s.name}</dt>
							<dd>{s.keywords?.join(", ")}</dd>
						</>
					))}
				</dl>
			</section>
		) : null,
};

// `order` is which sections to show, and in what order.
export function ResumePage({
	resume,
	theme,
	order = SECTIONS,
}: {
	resume: Resume;
	theme: ThemeName;
	order?: readonly Section[];
}) {
	const { basics } = resume;
	const where = [basics.location?.city, basics.location?.region].filter(Boolean).join(", ");
	const site_url = safeUrl(basics.url);

	// The doctype line tells browsers to use today's layout rules.
	return (
		<>
			{raw("<!DOCTYPE html>")}
			<html lang="en">
				<head>
					<meta charset="utf-8" />
					<meta name="viewport" content="width=device-width, initial-scale=1" />
					<meta name="robots" content="noindex, nofollow" />
					<title>{`${basics.name} – Resume`}</title>
					<style dangerouslySetInnerHTML={{ __html: stylesheet(theme, site.colorMode) }} />
				</head>
				<body>
					{site.colorMode === "switch" && (
						<div class="toolbar no-print">
							<button id="mode-switch" type="button">
								Light / dark
							</button>
						</div>
					)}
					<main>
						<header>
							<h1>{basics.name}</h1>
							{basics.label && <p class="label">{basics.label}</p>}
							<ul class="contact">
								{basics.email && (
									<li>
										<a href={`mailto:${basics.email}`}>{basics.email}</a>
									</li>
								)}
								{basics.phone && <li>{basics.phone}</li>}
								{where && <li>{where}</li>}
								{site_url && (
									<li>
										<a href={site_url}>{site_url.replace(/^https?:\/\//, "")}</a>
									</li>
								)}
								{basics.profiles?.map((p) => {
									const url = safeUrl(p.url);
									return url ? (
										<li>
											<a href={url}>{p.network}</a>
										</li>
									) : null;
								})}
							</ul>
						</header>

						{basics.summary && (
							<section>
								<h2>Summary</h2>
								<p>{basics.summary}</p>
							</section>
						)}

						{order.map((section) => sections[section](resume))}
					</main>
					{site.colorMode === "switch" && (
						<script dangerouslySetInnerHTML={{ __html: modeSwitchScript }} />
					)}
				</body>
			</html>
		</>
	);
}
```

`src/index.tsx` replaces the placeholder with the real page. The home page line stays: on a domain shared with your site, it only answers on your `workers.dev` address, and your home page is still your site's.

```tsx title="src/index.tsx"
import { Hono } from "hono";
import { resume } from "./resume.ts";
import { ResumePage } from "./ResumePage.tsx";
import { isThemeName, site } from "./themes.ts";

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

// The home page sends visitors to the resume. On a domain shared with a site,
// routes never send the home page here, so this only answers on workers.dev.
app.get("/", (c) => c.redirect("/resume"));

export default app;
```

## Keep it out of search engines

Every page the Worker serves tells search engines not to list it, in two ways: a `robots` tag in the page and an `X-Robots-Tag` header on the response (both are in the code above). Your resume is for the people you send it to, not for anyone searching your name.

This keeps your page out of search results. It doesn't make it private: anyone with the link can still open it.

## Test it

The tests check that the page shows your name, starts with the line for today's layout rules, tells search engines to stay away, keeps a street address and postal code out of `resume.json`, and sends the home page to your resume.

The page turns a few characters into codes so browsers show them as text: an `&` in your resume is `&amp;` in the page's HTML, and an apostrophe is `&#39;`. A small helper makes the tests compare the same way:

```ts title="test/html.ts"
// The page escapes a few characters in your text so browsers show them as
// text: "R&D" is "R&amp;D" in the HTML, and "Jane's" is "Jane&#39;s".
// Tests compare against the page's HTML, so they escape the same way.
export function escapeHtml(text: string): string {
	return text
		.replaceAll("&", "&amp;")
		.replaceAll("<", "&lt;")
		.replaceAll(">", "&gt;")
		.replaceAll('"', "&quot;")
		.replaceAll("'", "&#39;");
}
```

```ts title="test/index.test.ts"
import { exports } from "cloudflare:workers";
import { expect, it } from "vite-plus/test";
import { resume } from "../src/resume.ts";
import { escapeHtml } from "./html.ts";

it("shows the resume at /resume", async () => {
	const response = await exports.default.fetch("https://example.com/resume");
	expect(response.status).toBe(200);
	expect(await response.text()).toContain(escapeHtml(resume.basics.name));
});

it("uses today's layout rules", async () => {
	const html = await (await exports.default.fetch("https://example.com/resume")).text();
	expect(html.startsWith("<!DOCTYPE html>")).toBe(true);
});

it("asks search engines not to list it", async () => {
	const response = await exports.default.fetch("https://example.com/resume");
	expect(response.headers.get("x-robots-tag")).toContain("noindex");
	expect(await response.text()).toContain('<meta name="robots" content="noindex, nofollow"/>');
});

it("ignores a theme that doesn't exist", async () => {
	const response = await exports.default.fetch("https://example.com/resume?theme=nope");
	expect(response.status).toBe(200);
});

it("keeps a street address and postal code out of resume.json", () => {
	const location: Record<string, unknown> = { ...resume.basics.location };
	expect(location.address).toBeUndefined();
	expect(location.postalCode).toBeUndefined();
});

it("sends the home page to /resume", async () => {
	const response = await exports.default.fetch("https://example.com/", { redirect: "manual" });
	expect(response.status).toBe(302);
	expect(response.headers.get("location")).toBe("/resume");
});
```

```sh
npm run format
npm run typecheck
npm test
```

`npm run format` tidies the spacing and line breaks in every file the same way, so the project's full check (`npm run check`) passes too.

## Publish it

```sh
npm run deploy
```

Nothing new is created on Cloudflare: this replaces the code of the Worker you already have. Your agent adds a note to the project's `AGENTS.md` that `src/resume.json` holds your contact details, so the project doesn't belong in a public repository.

## Try it

- Open your resume on your phone.
- Open your browser's print preview to see how it prints.
- If you chose the switch, press it.

## Check it works

- `https://yourdomain/resume` (or your `workers.dev` address) shows your resume, with only the contact details you chose.
- Each theme you kept works at `?theme=`.
- The page tells search engines not to list it.
