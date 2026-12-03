# Melanie Anderson | Business Analytics Portfolio

This repository contains my portfolio website: a growing record of the analytical work, questions, and professional development that matter to me as a Business Analytics student with a Finance minor at BYU–Idaho.

**Intended portfolio URL:** [melaniedanderson4216.github.io/portfolio](https://melaniedanderson4216.github.io/portfolio/)

## What you’ll find

The site presents project case studies on consumer rating patterns, electricity demand, and Seattle reported-offense geography. Each project explains the question, analytical choices, results, limitations, and practical relevance without overstating what the analysis can support.

## Built with

- [Quarto](https://quarto.org/) for the site and project pages
- Python and [uv](https://docs.astral.sh/uv/) for the local environment and checks
- HTML and CSS for the forest-editorial interface
- GitHub Actions and GitHub Pages for deployment

Individual projects also reflect work with R, SQL, DuckDB, interactive visualization, and geospatial data.

## Work locally

Install [uv](https://docs.astral.sh/uv/) and [Quarto](https://quarto.org/docs/get-started/) first. Then run:

```bash
uv sync
uv run quarto preview
```

Before publishing a change, render and check the site:

```bash
uv run quarto render
uv run python scripts/check_site.py
```

Rendered code output is stored in `_freeze/` so publishing does not need to rerun project analyses. When a code cell changes, render locally and include the updated frozen output.

## Maintaining the portfolio

Site-wide configuration lives in `_quarto.yml`, visual branding in `_brand.yml`, and custom styling in `styles.css`. Project pages live in `projects/`; their categories feed the Skills page. `AGENTS.md` and the focused playbooks in `.agents/skills/` document the standards for making accurate, maintainable updates.

## Template attribution

This portfolio began with material from the [quickskilling/blogs_quarto](https://github.com/quickskilling/blogs_quarto) template. The original template is licensed under the Apache License 2.0; see [LICENSE](LICENSE) and [NOTICE](NOTICE).
