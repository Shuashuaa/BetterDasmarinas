# Contributing to BetterDasmarinas

BetterDasmarinas is a community-run guide to services and public information in Dasmariñas, Cavite. It’s independent of the city government. You can help by reporting an outdated requirement, translating a label, filling in a missing guide, or fixing a bug.

Looking for a first task? Browse the [community roadmap](ROADMAP.md). Please follow the [code of conduct](CODE_OF_CONDUCT.md). For a suspected vulnerability, use the [security reporting instructions](SECURITY.md).

## Suggest a correction or report a bug

Search [existing issues](https://github.com/Shuashuaa/BetterDasmarinas/issues) first. If nobody has reported the problem, [open an issue](https://github.com/Shuashuaa/BetterDasmarinas/issues/new/choose). You can write in English or Filipino.

- **Content correction** — Link to the page, quote the outdated text, and suggest a replacement. For fees, deadlines, requirements, or contact details, include a public source from the responsible office and the date you checked it.
- **Bug report** — Share the page URL, steps to reproduce the problem, what you expected, and what happened. Include your browser and device.
- **Translation** — Quote the label, identify the language and page, and explain why the suggested wording is clearer.
- **Feature idea** — Describe what a resident is trying to do and where they get stuck. For a large change, start a discussion in an issue before building it.

Issues and pull requests are public. Remove personal details, ID numbers, and private documents from screenshots and examples.

## Edit a page without installing anything

See the [browser editing guide](CONTENT-MANAGEMENT.md) and [writing guidelines](CONTENT-GUIDE.md) for more examples.

For example, the [business directory](content/services/business/index.yaml) already lists **Rent stalls in public markets**. To improve that guide, edit the existing page.

1. Open [rent-stalls-in-public-markets.md](content/services/business/rent-stalls-in-public-markets.md) and click the pencil icon. Fork the repository if GitHub prompts you.
2. Start with `# Rent stalls in public markets`, then add a blank line and a short summary. Use headings for requirements, numbered steps for the application process, and a public office contact. Leave out details you can’t verify.
3. Select **Preview** to check the formatting. Choose **Commit changes** and save the edit on a new branch in your fork.
4. Open a pull request to **`Shuashuaa/BetterDasmarinas` → `main`**. Include the source and date you checked it.

## Run the site locally

Use Git, npm, and Node.js 24. [Fork BetterDasmarinas](https://github.com/Shuashuaa/BetterDasmarinas/fork), then replace `YOUR-USERNAME` with your GitHub username.

```bash
git clone https://github.com/YOUR-USERNAME/BetterDasmarinas.git
cd BetterDasmarinas
git remote add upstream https://github.com/Shuashuaa/BetterDasmarinas.git
git fetch upstream
git switch -c content/public-market-stalls upstream/main
npm ci
npm run dev
```

Open the URL Vite prints, usually [localhost:5173](http://localhost:5173). Skip `npm run setup` for contributions. It configures a new local government site.

## Find the right file

| Change | Where to edit |
| --- | --- |
| Service or government guide | `content/services/` or `content/government/`. If you see a placeholder like `{MAYOR}`, check the matching JSON file and `content/government/global.json`. |
| New page in an existing category | Add a Markdown file and a `pages` entry in the category’s `index.yaml`. Include `name`, `slug`, and `description`. The slug must match the filename without `.md`. |
| New top-level category | Update `src/data/services.yaml` or `src/data/government.yaml`. Create the category’s `index.yaml`, import it in `src/data/yamlLoader.ts`, and register it in `categoryIndexMap`. |
| English and Filipino interface text | Keep matching keys in `public/locales/en/common.json` and `public/locales/fil/common.json`. |
| Pages and shared components | Start in `src/pages/`. Reuse components from `src/components/ui/` and styles from `src/index.css`. |

## Check your changes

- **Content** — Open the page from its category, refresh it, and check the links and any placeholders. For the market guide, start at `/services/business` and select **Rent stalls in public markets**.
- **Interface** — Check English and Filipino, keyboard navigation, and visible focus. Try phone, tablet, and desktop widths such as 390, 768, and 1280 pixels.
- **Code** — Run `npm run lint` and `npm run build`. The pre-commit hook also runs ESLint and Prettier on applicable staged files.

## Submit a pull request

For the market guide example, stop the development server and run the following commands.

```bash
git add content/services/business/rent-stalls-in-public-markets.md
git commit -m "docs: explain how to rent a public market stall"
git push -u origin content/public-market-stalls
```

[Open a pull request](https://github.com/Shuashuaa/BetterDasmarinas/compare) against `Shuashuaa/BetterDasmarinas:main`. Choose **compare across forks** if needed. Keep the change focused and include the following details.

- **What changed and why** — Explain how it helps residents and link any related issue.
- **Sources** — For factual changes, include the public source and date checked.
- **Verification** — List the steps or commands you ran, their results, and anything you couldn’t check. For visual changes, include screenshots at phone and desktop widths.
