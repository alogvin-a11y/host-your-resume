---
description: "Tell your agent about your domain, your job search, and how you want your resume to look."
agent-instructions: |
  Ask all four questions at once, so the student only waits on you once, and
  write them in plain words. Every question is optional: if the student skips
  one, move on. Use the choices below for each question, plus the student's
  own answer if none fits.

  1. "Do you already own a domain name you'd like to use for your resume? If
     so, which one?"
     Choices: no, help me pick and buy one / yes, I bought one in Dev
     School's "Publish a website" course / yes, and nothing is on it yet /
     yes, and it already has a website / not now, I'll use a free
     workers.dev address.
  2. "Are you applying for jobs right now? If so, for what kind of roles,
     and at which companies?" Free text; don't offer choices.
  3. "Do you want one look for every version of your resume, or a few looks
     you can pick from for each company?" Choices: one look / a few to pick
     from.
  4. "Light mode, dark mode, or both?" Choices: light / dark / both, following
     the visitor's device setting / both, with a switch on the page.

  Don't ask what you can check yourself. While the student answers, or right
  after, if they named a domain, check whether it's already on their
  Cloudflare account with `cf zones list` (read-only),
  and mention what you found in a sentence.

  Save the answers the way your school describes, with each question's text
  as written above.

  How the answers are used:

  - Question 1 picks the path in "Claim your domain". "Publish a website"
    means they already bought a domain with `cf`, and their site is most
    likely a Worker on that domain: shorten picking and buying to a
    sentence, and treat the site as "already has a website" (check with
    `cf dns records list` whether it's on the root or a subdomain).
    "Already has a website"
    means the resume shares the domain with that site: it runs only on
    `/resume` and `/admin`, and the site keeps working. "Not now" means every
    exercise uses the workers.dev address, and the email address in "Claim
    your domain" waits until they have a domain.
  - Question 2 gives the course real names to work with: suggest those
    companies for the first version in "Tailor it per company", the first
    application in "Track your applications", and the first draft in
    "AI-enable your resume", and use them in scenario questions instead of
    Acme and Globex. It's about where they're applying, never what to
    claim: it doesn't change a word of their resume. If they're not
    applying yet, use a company they'd like to work for, or the examples.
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

Your agent asks you four quick questions so the course fits your situation: whether you have a domain, where you're applying, and how you want your resume to look on the web. Every question is optional, and you can change any answer later just by telling your agent.

## What you'll be asked

- Whether you already own a domain name, and whether a website is on it.
- Whether you're applying for jobs right now, and if so, for what roles and at which companies. The course uses them as your examples.
- Whether you want one look for every version of your resume, or a few to pick from.
- Light mode, dark mode, or both.

## What's not asked

Nothing about the content of your resume. This course presents the resume you already have. It doesn't write it. You hand your agent the resume itself in "Publish your resume", in whatever format you have.
