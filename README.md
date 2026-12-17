# BetterDasmarinas

[Visit BetterDasmarinas](https://www.betterdasmarinas.org/) · [Community roadmap](ROADMAP.md) · [How to contribute](CONTRIBUTING.md)

BetterDasmarinas is a community-run guide to Dasmariñas, Cavite. Residents can look up local services, learn about city offices, and explore public projects. The site is independent of the city government. Confirm time-sensitive requirements, fees, and deadlines with the office responsible for the service.

## Help improve a guide

You can contribute in English or Filipino. A correction, a clearer translation, or a report about a page that’s hard to use on a phone can help the next reader.

| I want to… | Start here |
| --- | --- |
| Report a bug, suggest a feature, correct a fact, or improve a translation | [Search issues](https://github.com/Shuashuaa/BetterDasmarinas/issues) or [choose a form](https://github.com/Shuashuaa/BetterDasmarinas/issues/new/choose) |
| Make a small edit in my browser | [Editing guide](CONTENT-MANAGEMENT.md) |
| Find sources or write a service page | [Content guidelines](CONTENT-GUIDE.md) |
| Find a first task or propose a code change | [Roadmap](ROADMAP.md) and [contribution guide](CONTRIBUTING.md) |
| Report a security concern privately | [Security policy](SECURITY.md) |

Please follow the [code of conduct](CODE_OF_CONDUCT.md). Public issues are for improving the website. Keep IDs, private contact details, and applications for city services out of this repository.

## Run the site locally

Use Git, npm, and Node.js 24. To try the site in a local checkout, run the commands below. If you plan to submit changes, follow the [fork and branch instructions](CONTRIBUTING.md#run-the-site-locally) instead.

```bash
git clone https://github.com/Shuashuaa/BetterDasmarinas.git
cd BetterDasmarinas
npm ci
npm run dev
```

Open the address printed by Vite, usually [localhost:5173](http://localhost:5173). Skip `npm run setup` when contributing to this site. That script configures a new installation of the original starter kit.

| Command | Purpose |
| --- | --- |
| `npm run lint` | Check the code with ESLint |
| `npm run format:check` | Check formatting with Prettier |
| `npm run build` | Run TypeScript checks and create a production build |
| `npm run preview` | Serve the production build locally after building |

## Where things live

The site uses React, TypeScript, Vite, React Router, Tailwind CSS, and i18next.

- [Service guides](content/services/) and [government pages](content/government/) use Markdown, YAML indexes, and optional JSON data.
- [Categories and navigation](src/data/) connect guides to [pages](src/pages/) and [shared components](src/components/).
- [Interface translations](public/locales/) contain English and Filipino text.

See the [changelog](CHANGELOG.md) for release history and the [deployment guide](DEPLOYMENT-GUIDE.md) for hosting background. The [starter kit documentation](STARTER-KIT-README.md) covers adapting the original template for another locality.

## Credits and license

BetterDasmarinas builds on [Better Local Government](https://github.com/iyanski/betterlocalgov), created by [iyanski](https://github.com/iyanski) with contributions from [Nicu Listana](https://github.com/niculistana). Thanks to everyone who checks local information, improves translations, and maintains the site.

See [CC0 1.0 Universal](LICENSE) for the repository license.
