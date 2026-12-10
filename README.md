# fzkml.com

Public product site for FZKML, built with Jekyll and served by GitHub Pages at
<https://fzkml.com>. Organizational background and governance live on the
sibling site, <https://fzkml.org>.

## Build

```bash
bundle install
bundle exec jekyll build
```

```bash
bundle exec jekyll serve
```

## Where things are

| Path | Contents |
| --- | --- |
| `_data/revisions.yml` | The source revisions every permalink is built from |
| `_data/evidence.yml`, `_data/status.yml` | Source-linked claims and the status table |
| `_data/receipt.yml` | The static sample receipt check (synthetic, recorded once) |
| `_steps/`, `_scenarios/` | Markdown collections for How it works and Use cases |
| `_layouts/`, `_includes/` | Liquid layouts, header/footer, evidence-entry and source-link includes |
| `assets/` | One stylesheet, self-hosted fonts (OFL), the proposed mark |

## Editorial rules

- Every claim names what was checked, under which assumptions and at what revision.
- When a revision in `_data/revisions.yml` changes, re-check every entry before updating `reviewed`.
- Keep synthetic hosted research, emulator work and the standalone OS roadmap distinct.
- No trackers, third-party requests, live widgets, customer names, pricing or requests for data.
- The site has no JavaScript and must stay useful without it.
