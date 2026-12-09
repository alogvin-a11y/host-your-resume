---
description: "Tell your agent about your domain, your resume, and how you want it to look."
agent-instructions: |
  Ask all four questions at once, so the student only waits on you once, and
  write them in plain words. Every question is optional: if the student skips
  one, move on. Use the choices below for each question, plus the student's
  own answer if none fits.

  1. "Do you already own a domain name you'd like to use for your resume?"
     Choices: no, help me pick and buy one / yes, and nothing is on it yet /
     yes, and it already has a website / not now, I'll use a free workers.dev
     address.
  2. "What format is your resume in right now?" Choices: PDF / Word or Google
     Doc / LinkedIn profile / plain text or Markdown.
  3. "Do you want one look for every version of your resume, or a few looks
     you can pick from for each company?" Choices: one look / a few to pick
     from.
  4. "Light mode, dark mode, or both?" Choices: light / dark / both, following
     the visitor's device setting / both, with a switch on the page.

  Don't ask what you can check yourself. While the student answers, or right
  after, if they named a domain, check whether it's already on their
  Cloudflare account with `cf` (read-only; see `cf cli search "list zones"`),
  and mention what you found in a sentence.

  Save the answers the way your school describes, with each question's text
  as written above.

  How the answers are used:

  - Question 1 picks the path in "Claim your domain". "Already has a website"
    means the resume shares the domain with that site: it runs only on
    `/resume` and `/admin`, and the site keeps working. "Not now" means every
    exercise uses the workers.dev address, and the email address in "Claim
    your domain" waits until they have a domain.
  - Question 2 sets how "Publish your resume" imports their resume.
  - Question 3 sets whether "Publish your resume" builds one theme or a few,
    and whether each company's version can pick its own.
  - Question 4 sets the page's color modes in "Publish your resume". PDFs are
    always light, since they get printed.

  Then tell the student, in two or three sentences, how their answers shape
  the course, and that they can change any answer at any time by telling you.

  Throughout this course, teach rather than report. Before each change, say
  in plain conversational sentences what you're about to set up, the idea
  behind it the first time it comes up (with an everyday comparison), and
  what this change does, then ask for the student's OK. Leave technical
  terms out unless they ask. You write and run everything: never ask the
  student to type or paste code. Stay on the course: if you notice a
  problem outside it, mention it once and suggest the student ask their
  agent about it when they're done with this Dev School course, rather than
  offering to look into it now. This interview isn't quizzed.
---

# Interview

Your agent asks you four quick questions so the course fits your situation: whether you have a domain, what your resume looks like today, and how you want it to look on the web. Every question is optional, and you can change any answer later just by telling your agent.

## What you'll be asked

- Whether you already own a domain name, and whether a website is on it.
- What format your resume is in right now: a PDF, a document, your LinkedIn profile, or plain text.
- Whether you want one look for every version of your resume, or a few to pick from.
- Light mode, dark mode, or both.

## What's not asked

Nothing about the content of your resume. This course presents the resume you already have. It doesn't write it.
