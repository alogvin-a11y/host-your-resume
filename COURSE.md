---
name: host-your-resume
description: "Put the resume you already have on your own domain, publish a tailored version for each company you apply to, track every application, and have AI draft each version from the job description for you to review. For people who build with AI coding tools and are new to Cloudflare."
license: MIT
compatibility: "Requires the Agent setup course (the cf CLI, logged in) and a Cloudflare account. The Workers Free plan works. The admin page uses Cloudflare Zero Trust's Free plan, and the PDFs use R2's free allowance; both ask for payment details but cost nothing at this scale. A domain is recommended and costs money; you buy it yourself. You can follow along on a free workers.dev address instead."
metadata:
  author: Alex Logvin
  url: https://github.com/alogvin-a11y/host-your-resume
---

# Host, publish, and AI-enable your resume

A standard resume is one size fits all: the same PDF goes to every company, whatever the job. In this course you'll put your resume on the web at your own address, like `yourname.com/resume`, then publish a version tailored to each company you apply to, like `yourname.com/resume/acme`, without copying your resume a dozen times.

This course is about presenting your resume, not writing it. Bring the one you have, as a PDF, a document, or your LinkedIn profile. Your agent turns it into a web page, and from then on each tailored version changes what's featured and how it's framed, never the facts.

By the end you'll have:

- Your resume on a domain you own, with an email address on that domain that forwards to your inbox.
- A tailored version for each company, each in its own subdirectory, that you pick, order, and switch on or off from a private admin page, where you can also edit your own wording.
- A PDF of every version, for application forms that want an upload.
- An application tracker that keeps a copy of each job description, in case the posting disappears, and shows when each version's link was opened.
- An AI assistant that reads a job description and drafts a tailored version for you to review.

It's for people who already build things with AI coding tools and are new to Cloudflare. Your agent does the building and explains what it's doing in plain language as it goes. You make the choices.

Along the way you'll use [Workers](https://developers.cloudflare.com/workers/), [Cloudflare Registrar](https://developers.cloudflare.com/registrar/) and DNS, [Email Routing](https://developers.cloudflare.com/email-service/get-started/route-emails/), [D1](https://developers.cloudflare.com/d1/), [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/access-controls/), [Browser Run](https://developers.cloudflare.com/browser-run/), [R2](https://developers.cloudflare.com/r2/), and [Workers AI](https://developers.cloudflare.com/workers-ai/).

## Starting over

You can start over at any point, for example to put your resume on a different domain or address. Tell your agent "Start over". It:

1. Shows you the list of what this course has created on your Cloudflare account. It keeps that list in your project's `AGENTS.md` as you go.
2. Asks which of those to remove. Your domain itself is never deleted, since you paid for it, and nothing you set up outside this course is touched.
3. Before removing your database, offers to save a copy of your master template and your application tracker in your project folder.
4. Removes what you approve. Removing the Worker also takes your resume off every address it was on, so an old address doesn't keep showing an old page.
5. Keeps your project folder unless you say otherwise, renamed so it's out of the way, so the resume you brought in isn't lost.

Then you begin again at "Claim your domain". Exercises you've already completed stay completed. Ask your agent to redo one and it goes through it again.
