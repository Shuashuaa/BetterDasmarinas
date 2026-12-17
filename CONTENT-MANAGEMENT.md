# Edit BetterDasmarinas in your browser

You can suggest a correction with a GitHub account and a browser. No local installation is needed.

## Report a problem without editing a file

[Search existing issues](https://github.com/Shuashuaa/BetterDasmarinas/issues) for the page name. If there’s no match, choose a [content correction](https://github.com/Shuashuaa/BetterDasmarinas/issues/new?template=content_correction.yml) or [translation suggestion](https://github.com/Shuashuaa/BetterDasmarinas/issues/new?template=translation.yml). Include the page, the current text, and what you’d change. For factual updates, share the public source and date checked.

Anyone can read an issue. Remove ID numbers, application records, and private contact details before submitting.

## Find the page

| To change… | Look in… |
| --- | --- |
| A service, such as scholarship applications | [Service categories](content/services/) |
| An office or public document | [Government categories](content/government/) |
| A link title or summary in a category | The category’s `index.yaml` file |
| A button or menu label | [English](public/locales/en/common.json) and [Filipino](public/locales/fil/common.json) interface files |

For example, open the [Business listing](content/services/business/index.yaml) and find “Rent stalls in public markets.” Its `slug` is the short name used in the address. Add `.md` to that name to find [the page to edit](content/services/business/rent-stalls-in-public-markets.md).

## Edit an existing page

1. Sign in to GitHub. Open the file and choose the pencil icon. If GitHub asks you to fork the repository, create your own copy.
2. Edit only the relevant text. Keep the filename so existing links keep working. Follow the [writing guide](CONTENT-GUIDE.md) when adding new information.
3. Select **Preview** to check headings, lists, and links. GitHub’s preview shows Markdown. The website fills in shared values and applies its own layout.
4. Choose **Commit changes** or **Propose changes**. Enter a short summary such as “Clarify where to submit a scholarship application.” Save your work on a new branch.
5. Open a pull request, which asks maintainers to review your edit. Confirm the destination is `Shuashuaa/BetterDasmarinas` on `main`. If needed, [compare across forks](https://github.com/Shuashuaa/BetterDasmarinas/compare) and select your branch.
6. Review **Files changed**. Include the source, date checked, and anything you couldn’t verify. Submit the request and watch for comments. To revise it, edit the same branch.

### Markdown quick reference

| Type this | To create |
| --- | --- |
| `# Apply for a scholarship` | The page title |
| `## What to bring` | A section heading |
| `- Proof of eligibility` | A list item |
| `1. Check the application period.` | A numbered step |
| `[Office name](https://example.org/)` | A link using the office’s actual public URL |

## Add a new guide

First check that the same topic doesn’t already exist in another category. If it does, link to that guide. Otherwise, make both changes below on the **same branch**.

1. In the relevant category folder, use **Add file** → **Create new file**. Choose a lowercase filename with hyphens, such as `example-service.md`. Add a title, summary, verified instructions, and sources.
2. Edit that folder’s `index.yaml`. Add an entry under the existing `pages:` list. Match the surrounding indentation and use spaces. The example below illustrates the structure. Replace the sample wording before submitting.

```yaml
  - name: 'Example service'
    slug: 'example-service'
    description: 'Explain who can use this service and what they can do.'
```

The slug must match the filename without `.md`. Check that the pull request includes both files. A new top-level category also needs code changes. See [Find the right file](CONTRIBUTING.md#find-the-right-file) or ask for help in the issue.

## Shared values

A token such as `{MAYOR}` lets several pages display the same information. For government pages, first check the JSON file with the same name as the guide, then [shared government data](content/government/global.json). A page-specific value takes priority. The site can also use a matching public environment value when no JSON value is available.

If a shared value changes, check other pages that use it. Don’t replace a token with a hard-coded name in one paragraph. If you’re unsure, report what you saw and let a maintainer check the data.

## Troubleshooting

- **Page missing from the listing** — Check that the entry is under `pages:` and that the filename matches the slug.
- **A token is visible on the website** — Check the spelling and capitalization of its key and the JSON punctuation.
- **Preview looks fine but the site hasn’t changed** — A proposed edit still needs review, merge, and deployment. Share the pull request link if you need help.
