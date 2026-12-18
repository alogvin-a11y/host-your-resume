# Host, publish, and AI-enable your resume

A free, self-paced [Cloudflare Dev School](https://cfdev.school) course: put the resume you already have on your own domain, publish a tailored version for each company you apply to, track every application, and have AI draft each version from the job description for you to review.

It's for people who build with AI coding tools and are new to Cloudflare. Your own agent teaches it, builds everything, and explains what it's doing in plain language. You make the choices.

<!-- Screenshot: a tailored resume at yourdomain/resume/acme, next to the admin page's Versions list. Suggested path: docs/hero.png -->

## Take the course

1. Enroll at [cfdev.school](https://cfdev.school) and finish its **Agent setup** course. That's where your agent gets the `cf` CLI and logs in to your Cloudflare account.
2. Paste this into your agent:

   ```text
   Take the course at https://github.com/alogvin-a11y/host-your-resume
   ```

Your progress shows on your Dev School profile, the same as for the built-in courses.

## What you'll build

<!-- Screenshot: the published resume, in light and dark. Suggested path: docs/resume.png -->

- **Your resume on your own domain**, like `janedoe.dev/resume`, with an email address there that forwards to your inbox.
- **A version for each company**, like `janedoe.dev/resume/acme`: pick which jobs and bullets to show, in your order, without copying your resume.
- **A private admin page**, locked with Cloudflare Access, where you switch versions on and off, reorder them with a live preview, and edit your own wording once for every version.
- **A PDF of every version** that always matches its page.
- **An application tracker** that keeps each job description and shows when each version's link was opened.
- **AI drafts**: Workers AI reads a saved job description and drafts a version from your own bullets. It never rewrites your experience, and nothing is saved until you say so.

<!-- Screenshot: the admin page's version editor, with the preview open. Suggested path: docs/admin.png -->

<!-- Screenshot: an AI draft with its "Check these words" review. Suggested path: docs/draft.png -->

This course presents your resume; it doesn't write it. Bring the one you have, as a PDF, a document, or your LinkedIn profile.

## Exercises

0. [Interview](exercises/00-interview.md)
1. [Claim your domain](exercises/01-claim-your-domain.md)
2. [Publish your resume](exercises/02-publish-your-resume.md)
3. [Tailor it per company](exercises/03-tailor-it-per-company.md)
4. [Build your admin page](exercises/04-build-your-admin-page.md)
5. [Export a PDF](exercises/05-export-a-pdf.md)
6. [Track your applications](exercises/06-track-your-applications.md)
7. [AI-enable your resume](exercises/07-ai-enable-your-resume.md)

Along the way you'll use Workers, Cloudflare Registrar and DNS, Email Routing, D1, Cloudflare Access, Browser Run, R2, and Workers AI.

## What you need

- An AI coding agent, set up with Dev School's Agent setup course.
- A Cloudflare account. The free plan works.
- A domain, if you want one. It's the only thing that costs money, and you buy it yourself; your agent helps you pick one but never buys it. Everything except the email address also works on a free `workers.dev` address.

Cloudflare Zero Trust (for the admin page) and R2 (for the PDFs) ask for payment details when you turn them on, but cost nothing at this scale.

To start again, tell your agent "Start over". It shows what the course created on your account and removes only what you approve.

## Beta testing

This course is in beta. If something breaks, confuses you, or your agent goes off course, please [open an issue](https://github.com/alogvin-a11y/host-your-resume/issues) with the exercise and what happened.

## For authors

The course follows the [COURSE.md format](https://github.com/agentschools/course-spec): [`COURSE.md`](COURSE.md) at the root, one file per exercise in [`exercises/`](exercises/). [`AGENTS.md`](AGENTS.md) has the authoring rules, the shape of the app students build, and the checklist for changing an exercise.

Check the course against the spec:

```sh
npx @agentschools/course-spec@latest lint
```

Written by Alex Logvin.

## License

[MIT](LICENSE), the same license as [Cloudflare Dev School](https://github.com/agentschools/cfdev.school).
