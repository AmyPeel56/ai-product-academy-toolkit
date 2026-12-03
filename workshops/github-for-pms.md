# GitHub for PMs — live workshop

A browser-only exercise from [AI Product Academy](https://aiproductacademy.com). No terminal, coding experience, API key, or paid subscription required.

## Your mission

Make a copy of the toolkit, adapt an AI PRD for a fictional feature, and practice proposing and reviewing a change. Keep all workshop edits in **your own fork**. Please don't open practice issues or pull requests against the original toolkit.

## 1. Find, save and fork

1. Open the [original toolkit](https://github.com/marilynika/ai-product-academy-toolkit). Read the README and find the AI PRD template, Agent Lab and masterclasses.
2. If you find the toolkit useful, click **Star** to bookmark it for later. A star is optional; it is not a notification subscription.
3. Click **Fork** → select your personal account as Owner → **Create fork**. Keep the default name and copy the default branch.
4. Confirm the repository header now shows YOUR-USERNAME/ai-product-academy-toolkit, with a reference to the original toolkit. The whole repo is forked, not just this file.

## 2. Adapt an actual PRD

In your fork, open [templates/ai-prd.md](../templates/ai-prd.md). Click the pencil icon. Replace the placeholders in the feature title and section 1 with your own fictional idea, or use the example below. Leave the other sections as a reusable template.

- Feature: AI Customer Feedback Copilot
- Target user and job: A PM who reviews hundreds of feedback comments each week.
- Current pain: Manually groups feedback and misses recurring themes.
- Why AI: Groups semantically similar feedback even when the wording differs.
- Measurable user outcome: Reduce weekly synthesis time from 2 hours to 30 minutes (hypothetical target).
- Critical failure to consider: An invented customer quote or unsupported theme.

Use **Preview** to inspect your Markdown. Click **Commit changes**, name the commit `Personalize AI PRD for feedback copilot` (or your own feature), and commit directly to **your fork's main branch**. Open the commit history to see what changed.

## 3. Translate a product problem into an issue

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

## 4. Review a change (optional live demo)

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
