# Disco’s care guide

A Zensical website with my advice for the people looking after Disco while I’m on holiday.

## Preview locally

The existing `venv/` has Zensical installed. From this folder, run:

```sh
source venv/bin/activate
zensical serve
```

Open the local address printed in the terminal (usually `http://127.0.0.1:8000`). Stop with Ctrl+C.

For a fresh checkout:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
zensical serve
```

Build the static site with `zensical build --clean --strict`. The output is in `site/` and is ignored by Git.

## Content

Edit the Markdown files in `docs/`. Navigation, theme settings, and the deployment URL live in `zensical.toml`. Styling lives in `docs/stylesheets/disco.css`.

- Start here: welcome, introduction, and quick reference.
- Daily care: routine, food, walks, and home / alone time.
- Understanding Disco: body language, quirks, triggers, and responses.
- Commands & tricks: the existing command and hand-signal notes, preserved from the old site.
- Health & handover: grooming, ticks, health notes, emergency planning, and the sitter checklist.

The guide is written in my voice, speaking directly to the sitter. The old MkDocs configuration is preserved in `archive/mkdocs.yml`; Zensical uses `zensical.toml`.

## Keep it current

Keep the quick-reference page in sync when care instructions change. Before each stay, go through the handover checklist together, share contact details and AirTag access privately, and review medication instructions if a dose falls during the stay.

## Publish on GitHub Pages when ready

The existing remote is `katharinalisalin/erziehung`, so the configured URL is `https://katharinalisalin.github.io/erziehung/`. Change `site_url` if you choose a different repository or domain.

1. Finish reviewing the content. GitHub Pages normally serves a public website; keep personal phone numbers, addresses, travel dates, access codes, and identification / insurance records in a separate private handover sheet. A private repository does not by itself make a Pages site private.
2. In the GitHub repository, open **Settings → Pages → Build and deployment**, then select **GitHub Actions** as the source.
3. Commit and push the site files to `master` or `main` when ready to publish. The workflow at `.github/workflows/pages.yml` builds and deploys the guide. It also builds pull requests without deploying them, and supports a manual run.
4. Check the workflow run for the published URL.

No publishing has been performed as part of the local setup. `venv/`, `.venv/`, generated files, and `private/` are excluded from Git. Never put private notes under `docs/`, because its contents can be included in the published site.

Reference: [Zensical’s GitHub Pages publishing guide](https://zensical.org/docs/publish-your-site/).
