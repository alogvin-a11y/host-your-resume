# Authoring notes: Host, publish, and AI-enable your resume

This repo is a course in the [COURSE.md format](https://cfdev.school/course-spec.md),
written for Cloudflare Dev School. It is not an app: the app is what students build.
These notes are for agents and people editing the course, not for students.

## Rules from the author

- **Say "subdirectory", never "slug".** `domain.com/resume/acme` is the `acme`
  subdirectory. This applies to the course text, agent-instructions, code comments,
  column names (`subdirectory`, not `slug`), and conversations with the author.
  (The COURSE.md spec calls exercise IDs "slugs"; when discussing those, say
  "exercise ID".)
- **Presentation, not content.** The course helps students present the resume they
  already have. It never helps them write or rewrite their experience. The AI exercise
  selects, orders, and rewords only the headline and summary, using facts already in
  the resume, and the student approves every draft.
- **One depth: understand how it works.** The agent explains at a high level, in plain
  language and without getting overtechnical, what it's about to do and why. It follows
  Dev School's teaching guidance otherwise (for example, showing the key change before
  it ships). There is no depth question in the interview.
- **Teach, don't report.** Every exercise's agent-instructions open with the same block:
  before each change, the agent says what it's setting up, explains the idea the first
  time with an everyday comparison ("DNS is the internet's address book"), says what this
  change does in those plain words, then asks for an OK. No record types, IPs, file or
  setting names unless the student asks. Do name the Cloudflare product (D1, R2, Access,
  Browser Run, Workers AI...) when it first comes up: the course is also for learning
  Cloudflare. Copy the block from "Claim your domain" into
  every new exercise, since a later exercise may run in a fresh session.
- **Stay on the course.** Problems the agent notices outside the course (an error on the
  student's existing site, say) get mentioned once, with whether the course caused them,
  and "When you're done with this Dev School course, ask your agent to look into this."
  The agent never offers to investigate mid-course, unless the problem blocks the
  exercise. Include this in every exercise's agent-instructions.
- **Keep the resource list.** The student's project `AGENTS.md` lists everything the
  course created on Cloudflare. Every exercise that creates something adds it there.
  COURSE.md's "Starting over" and the final cleanup depend on it.
- **`cf` only, no MCP dependency.** Checks the course relies on must work with the `cf`
  CLI alone; the Cloudflare MCP server may not be connected.
- **The student never types or copy-pastes code** unless it's truly necessary. The agent
  writes and runs everything. The few things only the student can do (buying a domain,
  clicking a verification email, signing in) are called out as theirs.
- **Other Dev School courses.** Agent setup stays as the prerequisite (that's where
  students install `cf`). The one other course named is "Publish a website", in the
  interview's domain question and "Claim your domain": a student who bought a domain
  there skips picking and buying, and their site (a Worker on a custom domain) is
  treated as the website already on the domain. Don't link or shorten for any other.
- **Email Routing only.** Sending email is out of scope.
- **Subdirectories are the company name by default** (`/resume/acme`), not random.
  When suggesting one, the agent also offers company-plus-role (`/resume/acme-designer`)
  for students who may apply for more than one role at a company; it's also harder to
  guess. Privacy otherwise comes from `noindex` and the admin page's on/off toggle.
- **Privacy guidance in "Publish your resume":** no full street address; use a dedicated
  phone number and email for applications. Suggest Burner (burnerapp.com) for a phone
  number, or Cloaked (cloaked.com) for phone and email, always with a note that these
  are suggestions, not endorsements.
- **Domain purchases are the student's to make.** The agent suggests names and checks
  availability and price, but never runs the purchase.

## Shape of the student's app

One Worker (Hono with JSX, scaffolded with `cf init`), stable across exercises:

| Path | Added in | What it is |
| --- | --- | --- |
| `/resume` | publish-your-resume | The main resume. Rendered from `resume.json` in publish-your-resume; from tailor-it-per-company on, a version in D1 like the others |
| `/resume/<company>` | tailor-it-per-company | A tailored version: a row in D1 that picks from the master template by ID |
| `/admin` | build-your-admin-page | Behind Cloudflare Access: versions (pick, order, on/off, delete; the main resume can only be switched off), master template editor. "Paper" look; JS on top of plain forms that work without it |
| `/resume.pdf`, `/resume/<company>.pdf` | export-a-pdf | Printed by Browser Run from the page's own HTML, kept in R2 under a fingerprint of that HTML |
| `/admin/applications` | track-your-applications | Tracker, saved job descriptions, view counts (D1 `applications` and `views`) |
| `/admin/applications/<id>/draft` | ai-enable-your-resume | Workers AI draft, shown in the version form for review; nothing saved until the student saves |

### Data model (from tailor-it-per-company)

- `master`: one row (`id = 1`), the whole resume as a JSON document, with a short
  random ID on every entry and bullet. Imported once from `resume.json` by
  `scripts/import-resume.ts`; after that `resume.json` is only the tests' sample.
  Never shown on its own.
- `versions`: one row per version, keyed by `subdirectory`. The main resume is the
  row with subdirectory `''`. `layout` is JSON, `{ section, entries: { id, bullets? }[] }[]`,
  listing what to show in order; anything not listed is hidden, and an unknown ID is
  skipped, so a version can only show the student's own words. `known` holds the IDs
  present at the last save; anything newer gets a "New" badge in the admin page.
- `applications.subdirectory` and `views.subdirectory`: `''` for the main resume,
  NULL on an application for "no version yet".
- The student may edit their wording in the master template on the admin page. The
  "presentation, not content" rule limits the agent and the AI, not the student.

## Before changing an exercise

- Check Cloudflare facts against https://developers.cloudflare.com/ and `cf cli search`.
- Test behavior on a real account with throwaway resources, and typecheck the code as it
  stands after each exercise.
- Run `npx @agentschools/course-spec@latest lint` in this directory.
- Don't use the spec's interactive component tags (`course-quiz` and friends): Dev School's
  accepted version of the spec doesn't include them.
