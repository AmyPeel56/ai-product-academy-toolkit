# GitHub for PMs — live workshop

A browser-only exercise from [AI Product Academy](https://aiproductacademy.com). No terminal, coding experience, API key, or paid subscription required.

## Your mission

Fork the toolkit and create your very first project README. Learn how to create a file, use Markdown, preview your work and make a commit. Keep all workshop edits in **your own fork**. Please don't open practice issues or pull requests against the original toolkit.

## 1. Find, save and fork

1. Open the [original toolkit](https://github.com/marilynika/ai-product-academy-toolkit). Read the README and find the AI PRD template, Agent Lab and masterclasses.
2. If you find the toolkit useful, click **Star** to bookmark it for later. A star is optional; it is not a notification subscription.
3. Click **Fork** → select your personal account as Owner → **Create fork**. Keep the default name and copy the default branch.
4. Confirm the repository header now shows YOUR-USERNAME/ai-product-academy-toolkit, with a reference to the original toolkit. The whole repo is forked, not just this file.

## 2. Create your first README (5–8 minutes)

A README is the front door to a project. You don't need to have built the product yet: describe an idea for something you would like to build.

1. Open the **Code** tab of **your own fork**.
2. Click **Add file → Create new file**.
3. In the filename field, enter `my-first-project/README.md`. This creates a folder and a README inside it without overwriting the original toolkit README.
4. Copy the Markdown below and replace the example with your own fictional product idea.
5. Click **Preview** to see the formatted document.
6. Click **Commit changes**. Enter the commit message `Add my first project README` and commit directly to your fork's main branch.
7. Open your new README and share its URL in the workshop completion form or chat.

### Copy and personalize this README

~~~markdown
# AI Feedback Copilot

## What is it?
An AI tool that summarizes customer feedback for product teams.

## Who is it for?
Product managers who receive feedback from multiple channels.

## What problem does it solve?
PMs spend too much time manually identifying recurring themes.

## What I want to build
- [ ] Summarize customer feedback
- [ ] Identify recurring pain points
- [ ] Link insights to supporting customer comments

## How will I measure success?
Reduce the time spent synthesizing feedback by 50% (a proposed target).

## What's next?
Build a prototype using fictional customer feedback.

## Credits
Inspired by [Dr. Marily Nika / AI Product Academy Toolkit](https://github.com/marilynika/ai-product-academy-toolkit).
~~~

### Optional: use AI to help write your README

Paste this prompt into ChatGPT or another AI assistant, then copy the resulting Markdown into GitHub:

> I am a product manager learning GitHub. My fictional product idea is [your idea]. Write a short project README in Markdown with a title, a one-sentence description, target users, the problem, three feature ideas formatted as unchecked checkboxes, a proposed success metric and a next step. Do not invent evidence or claim the product has been built. Return only the Markdown.

### Your workshop deliverable

A link to your own `my-first-project/README.md`. You have now forked a repository, created a Markdown file and committed a change — without writing code.

## Optional extension: Adapt an AI PRD

In your fork, open [templates/ai-prd.md](../templates/ai-prd.md). Click the pencil icon. Replace the placeholders in the feature title and section 1 with your own fictional idea, or use the example below. Leave the other sections as a reusable template.

- Feature: AI Customer Feedback Copilot
- Target user and job: A PM who reviews hundreds of feedback comments each week.
- Current pain: Manually groups feedback and misses recurring themes.
- Why AI: Groups semantically similar feedback even when the wording differs.
- Measurable user outcome: Reduce weekly synthesis time from 2 hours to 30 minutes (hypothetical target).
- Critical failure to consider: An invented customer quote or unsupported theme.

Use **Preview** to inspect your Markdown. Click **Commit changes**, name the commit `Personalize AI PRD for feedback copilot` (or your own feature), and commit directly to **your fork's main branch**. Open the commit history to see what changed.

## Optional extension: Translate a product problem into an issue

Use this mini form to define the next product decision. Write in your own notes or, if you have enabled Issues in your fork (Settings → General → Features → Issues), create an issue **there**.

### Product decision form

- Feature / title:
- Who is affected and what are they trying to do?
- What actually happens?
- What should happen instead?
- Acceptance criterion: Given ___, when ___, then ___.
- One risk or edge case:
- Priority and why:

Example: "Require source quotes for AI-generated feedback themes." A PM needs evidence for each theme; otherwise the model might invent customer feedback. Given a theme with no supporting feedback, when the summary is generated, then mark it as unverified and do not show fabricated quotes.

## Optional extension: Review a change (live demo)

In your own fork, edit the PRD again, add one acceptance criterion, and choose the option to create a new branch when committing. Name it `practice/source-evidence`. Start a pull request, ensuring **both base repository and head repository are your own fork**, base branch `main`, compare branch `practice/source-evidence`. Do not submit a practice PR to the original toolkit.

In Files changed, inspect the additions and deletions. In the conversation or a review comment, ask: Does the change solve the issue? Does it expand scope? What happens in the edge case? What test or evidence is missing? You may comment on your own PR, but GitHub does not let you approve your own PR. Merge only if you intend to incorporate the practice change into your own fork.

## Glossary

| Term | PM translation |
|---|---|
| Repository (repo) | A version-controlled project containing code, docs and other files. |
| README | The front door: purpose, setup and navigation. |
| Markdown (.md) | Plain-text formatting for docs, headings and checklists. |
| Star | Bookmark a useful repository. |
| Watch | Choose which repository notifications to receive. |
| Fork | Create a connected copy under your own account. |
| Clone | Download a local Git working copy to your machine. |
| Branch | A separate line of work before merging changes. |
| Commit | A recorded set of changes with a message. |
| Issue | A trackable bug, request or work item. |
| Pull request (PR) | A proposal to merge changes, with review and discussion. |
| Diff | What was added, removed or changed. |
| Merge | Incorporate approved changes into the target branch. |
| GitHub Pages | Publish a static site from a repository. |

## What's next?

- [AI PRD template](../templates/ai-prd.md)
- [Agent Lab](../agents/README.md) — choose a PM task you want to delegate.
- [Agent skills](../skills/) — reusable instructions for compatible AI tools.
- [Free masterclasses](../masterclasses/README.md) — choose your next hands-on lesson.

**Privacy:** A fork of this public repo is public. Use fictional or non-confidential information only. Do not upload employer IP, customer data, credentials or private PRDs.

## License

© 2026 Dr. Marily Nika / AI Product Academy. Build with these resources — including products you charge for. You may fork, adapt and use them in personal, academic, internal or commercial projects, subject to the [AI Product Academy Toolkit Community License](../LICENSE).

When sharing substantial adaptations publicly, retain the copyright notice, identify your changes, and credit **Dr. Marily Nika / AI Product Academy** with a link to the [original toolkit](https://github.com/marilynika/ai-product-academy-toolkit). Do not republish the raw materials as a competing library or dataset, imply endorsement or certification, or impersonate anyone. Paid courses and private training materials are not included.

This is a custom community license, not an OSI-approved open-source license. [Read the full terms](../LICENSE).
