# SBC Training

Technical training on Session Border Controllers for engineers who know networking and voice.

Published with GitHub Pages: `https://rajmohan80.github.io/sbc-training/`

## Courses

| Course | Status |
|---|---|
| Foundations (SIP/RTP, SBC concepts, glossary) | Ready |
| Ribbon Edge SBC 1000/2000 | Modules 00-02 ready, 03-15 planned |
| Ribbon Core SBC | Planned |
| Ribbon PSX | Planned |
| AudioCodes Mediant | Planned |

## Content rules

- Public repository. No customer, carrier or employer data.
- Examples only: domain `demo.sbc.com`, internal `192.168.x.x`, external `10.0.x.x`, numbers `+1 212 555 01xx`.
- No credentials, licence keys, real certificates or real public IP addresses.

## Local preview (Windows CMD)

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
mkdocs serve
```

Open `http://127.0.0.1:8000`.

## Build check

```
mkdocs build --strict
```

The build fails on broken links and missing pages.

## Publish

1. Create the GitHub repository `sbc-training` (public).
2. Replace `YOUR-GITHUB-USER` in `mkdocs.yml` and this file.
3. Push to `main`.
4. In the repository: Settings, Pages, Source = **GitHub Actions**.
5. The workflow in `.github/workflows/pages.yml` builds and deploys on every push.

## Add a module

1. Copy `templates/module-template.md` to the course folder.
2. Add the page to `nav` in `mkdocs.yml`.
3. Run `mkdocs build --strict`.
4. Push.

## Layout

```
docs/
  index.md
  foundations/
  ribbon-edge/
  ribbon-core/
  ribbon-psx/
  audiocodes/
  labs/
  cheatsheets/
  slides/
templates/module-template.md
mkdocs.yml
```
