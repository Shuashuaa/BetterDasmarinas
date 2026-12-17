# BetterDasmarinas community roadmap

BetterDasmarinas is built by the community, for the community. Our goal is to help people in Dasmariñas, Cavite find a service, understand the steps, and know which office to contact. We’re independent of the city government.

**You can contribute without writing code.** If you’ve ever struggled to find a requirement, spotted an outdated contact, or wished a guide used simpler words, you already have something to share. English and Filipino are both welcome.

## Good first contributions

Pick one task and share what you find in a GitHub issue. An issue is a public report or suggestion. You’ll need a GitHub account to post one. [See how to get started](#how-to-get-started).

- **Suggest a search term.** What would you type to find the [garbage collection schedule](content/services/garbage-waste-disposal/check-garbage-collection-schedules-and-request-pickup.md)? Share your phrase and the page you’d expect to find.
- **Improve one sentence.** Read the [scholarship guide](content/services/education/apply-for-local-scholarships.md). Quote a sentence that’s hard to understand and suggest clearer wording.
- **Check one fact.** Find a current public notice about renting a market stall. Share the link, the date you checked it, and the step it confirms.

> **Example issue**
>
> **Title** — Help residents find garbage collection schedules using “hakot ng basura”
>
> **What I’d expect** — When I search for “hakot ng basura,” I’d like to see the collection schedule and pickup guide. That’s the phrase we use at home.

## Who can help?

| If you’re interested in… | You could… |
| --- | --- |
| Local services and community life | Describe where you got stuck or share the words people use in your barangay. |
| Research or public service | Compare a guide with a public notice from the responsible office. Flag any conflicting instructions. |
| Writing or translation | Simplify an application step or check that English and Filipino labels mean the same thing. |
| Design or accessibility | Sketch a clearer layout or check whether you can reach a service using only a keyboard. |
| Testing | Try a task on your phone and report the first step that didn’t work as expected. |
| Development or data | Check for empty pages, build search, or explore how to display public records. |

Students and first-time contributors are welcome in every area. If a task looks too big, offer to tackle one step.

## Current priorities

The roadmap shows what we’d like to do first. Check [open issues](https://github.com/Shuashuaa/BetterDasmarinas/issues) to see who’s working on a task or where help is needed.

**Now · High priority** — Make every service listing useful.

A vendor can find stall rental instructions under Infrastructure, but the Business page is empty. Both paths should lead to the same verified steps.

| Task | Difficulty | Who can help |
| --- | --- | --- |
| Verify the stall requirements and public contact details. Record the source and date checked. | Beginner | Residents, researchers, public employees |
| Put the verified steps in the [Business guide](content/services/business/rent-stalls-in-public-markets.md). Link to it from [Infrastructure](content/services/infrastructure-public-works/rent-stalls-in-public-markets-or-use-lgu-managed-cemeteries.md) and keep the cemetery guide accessible. | Intermediate | Writers, editors |
| Check each category’s `index.yaml` for missing or empty Markdown pages on every pull request. | Intermediate | Developers, testers |

**How we’ll know it works** — Both routes reach one verified guide, every listed service opens a nonempty page, and the automated check catches an empty test file.

## Upcoming features

**Next · High priority** — Help residents find services in English and Filipino.

| Task | Difficulty | Who can help |
| --- | --- | --- |
| Collect everyday phrases for scholarships, garbage collection, and market stalls. | Beginner | Residents, students, translators |
| Search guide titles, descriptions, and suggested phrases. Keep category browsing available when there are no results. | Advanced | Developers, designers |
| Try each search on a phone and with a keyboard. Report missing results or controls you can’t reach. | Beginner | Testers, accessibility reviewers |

**How we’ll know it works** — Each phrase below brings up the intended guide in the first three results. Readers can open it on a phone or using only a keyboard.

| Guide | English search | Filipino search |
| --- | --- | --- |
| Local scholarships | scholarship | iskolar |
| Collection schedule and pickup | garbage collection | hakot ng basura |
| Public market stalls | market stall | puwesto sa palengke |

**Later · Medium priority** — Make corrections easier.

| Task | Difficulty | Who can help |
| --- | --- | --- |
| Review the three guides above and record the public sources and actual review dates. | Beginner | Researchers, editors |
| Show a source, a “Last checked” date, and a “Suggest a correction” link that fills in the page URL. | Intermediate | Designers, developers |

**How we’ll know it works** — Readers can check the source and review date on each page, then report an error without copying the page address.

## Future ideas for discussion

These ideas are open for feedback. Priorities and release dates are undecided.

- **Barangay directory and map** — Which public offices are hard to locate? How could we keep addresses and opening hours current?
- **Public spending and projects** — Which budget or infrastructure questions could a chart answer? Which published records would support it?
- **Offline access** — Which guides should residents be able to read without a connection? How would they know when a saved copy is outdated?

## How to get started

1. **Find a task.** [Search existing issues](https://github.com/Shuashuaa/BetterDasmarinas/issues). If someone is working on it, comment with the part you’d like to help with.
2. **Share your idea.** If there’s no matching issue, [open one](https://github.com/Shuashuaa/BetterDasmarinas/issues/new/choose). Include the page, what you tried, and what would help. For a factual correction, add a public source and the date you checked it.
3. **Choose how to contribute.** A report is a complete contribution. For other ways to help, read the [contribution guide](CONTRIBUTING.md). To edit a guide, see the [content editing instructions](CONTENT-MANAGEMENT.md). To propose a code change, open a [pull request](https://github.com/Shuashuaa/BetterDasmarinas/compare) against `Shuashuaa/BetterDasmarinas:main`, link the issue, and explain how you tested the change.

**Keep personal information private.** GitHub issues and pull requests are public. Remove IDs, private contact details, and application records from examples and screenshots. Share only publicly available information from government offices.
