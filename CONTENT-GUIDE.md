# Writing for BetterDasmarinas

Write for someone deciding whether to make a trip to an office in Dasmariñas. They should be able to tell whether the service applies to them, what to bring, and where to start.

[Edit a page in your browser](CONTENT-MANAGEMENT.md) · [Suggest a correction](https://github.com/Shuashuaa/BetterDasmarinas/issues/new?template=content_correction.yml)

## Check the facts first

1. Find a current public source from the office responsible for the service. A city announcement, a Citizen’s Charter entry, or a dated program notice can help. Check that it covers Dasmariñas, Cavite and the relevant application period.
2. Verify eligibility, required documents, fees, deadlines, office hours, and public contact details individually. State which steps apply only to a specific group, such as renewing applicants.
3. Link to the source near the claim and include the date you actually checked it. For a PDF, give the document title and page number. Distinguish the review date from the deadline or effective date.
4. If two sources disagree, share both in a correction issue and explain the conflict. Leave unverified details out of the guide. A missing fee does not establish that a service is free.

For example, a scholarship notice for a past school year can explain how an earlier application worked. It cannot establish that applications are open today.

## Write a service guide

Start with one descriptive title and a short summary. Use this outline as a starting point. Replace the prompts and omit sections that don’t apply.

```markdown
# Apply for a service

Explain who can apply, what they can receive, and where to begin.

## What to bring

- List each confirmed requirement. Specify originals, copies, or conditions.

## How to apply

1. Give the first action and the office or official link.
2. Explain what happens after submission and how to follow up.

## Fees and deadlines

Give the amount, currency, relevant dates, and any verified exemptions.

## Where to get help

Give the office name, location, public contact channel, and verified hours.

## Sources

- [Issuing office and notice title](https://example.org/) — checked DAY MONTH YEAR
```

For an office page, lead with the services the office handles. Link each service to its existing guide so a change to a requirement only needs one edit. Use a public office contact, never an applicant’s documents or private messages.

## Make the page easy to use

- Prefer “Bring one copy” to “Applicants shall facilitate the submission of a duplicate” when one copy is required. Spell out an acronym the first time you use it.
- Use short headings, numbered steps, and short lists. Avoid wide tables that force readers to scroll sideways on a phone.
- Give links a clear destination, such as “City scholarship application form.” Describe meaningful images in alt text and include important instructions as text.
- Spell dates out to avoid ambiguity. Include the year and the relevant school year or application cycle.
- Keep the voice independent. Name the office that accepts applications and avoid implying that BetterDasmarinas processes them.

## Translate with context

Preserve the meaning of conditions, amounts, dates, and official names. Use familiar phrases that residents would say aloud. For example, “hakot ng basura” can help someone find the collection schedule. Ask a fluent reader to check unfamiliar wording.

Interface labels live in [English](public/locales/en/common.json) and [Filipino](public/locales/fil/common.json). Keep the keys and interpolation tokens intact. A label change does not translate the Markdown article. For article corrections, edit the guide itself or [suggest a translation](https://github.com/Shuashuaa/BetterDasmarinas/issues/new?template=translation.yml).

## Before you submit

- [ ] The title and first paragraph explain the task.
- [ ] Each factual change has a current source and review date.
- [ ] Links point to the right office, program, and year.
- [ ] The page is readable on a phone and contains no private information.
- [ ] Template values such as `{MAYOR}` still resolve. See [how shared values work](CONTENT-MANAGEMENT.md#shared-values).
