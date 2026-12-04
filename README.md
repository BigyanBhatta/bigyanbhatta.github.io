# bigyanbhatta.github.io

Personal academic website of **Bigyan Bhatta**, researcher in 3D vision and vision-language understanding at NAAMII (PUSHVIC Lab), Kathmandu, Nepal.

Live site: <https://bigyanbhatta.github.io>

## Credits

This site is built on **[al-folio](https://github.com/alshedivat/al-folio)**, a Jekyll theme for academics created by [Maruan Al-Shedivat](https://maruan.alshedivat.com) and maintained by its [contributors](https://github.com/alshedivat/al-folio/graphs/contributors). al-folio is released under the [MIT License](LICENSE), and its original copyright notice is kept in `LICENSE`. al-folio was itself originally based on the [\*folio theme](https://github.com/bogoli/-folio) by Lia Bogoev.

Thank you to the al-folio authors for making this template freely available.

## Where to edit things

| What                      | File                                                         |
| ------------------------- | ------------------------------------------------------------ |
| Name, site title, footer  | `_config.yml`                                                |
| About page (home)         | `_pages/about.md`                                            |
| Profile photo             | `assets/img/prof_pic.png` (currently an initials placeholder) |
| Publications              | `_bibliography/papers.bib`                                   |
| News items                | `_news/`                                                     |
| Projects                  | `_projects/`                                                 |
| CV page and PDF           | `_data/cv.yml` (the PDF is re-rendered by the "Render a CV" workflow) |
| Email, LinkedIn, GitHub   | `_data/socials.yml`                                          |

The full al-folio documentation is in [`docs/`](docs/), starting with [`docs/QUICKSTART.md`](docs/QUICKSTART.md) and [`docs/CUSTOMIZE.md`](docs/CUSTOMIZE.md).

## Deployment

Pushing to `main` runs the **Deploy site** GitHub Actions workflow, which builds the site with Jekyll and publishes it to the `gh-pages` branch. In **Settings → Pages**, the source must be set to **Deploy from a branch → `gh-pages`**.
