<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="Open Image Prompts">
</p>

<p align="center">
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://openimages.ajiang.me/"><img src="./assets/readme/screenshot-grid.png" width="100%" alt="Open Image Prompts — gallery, model collection, prompt detail and site index"></a>
</p>

# Open Image Prompts

[![License: MITNC-1.0-NoResale](https://img.shields.io/badge/License-MITNC--1.0--NoResale-red.svg)](./LICENSE)

An open, local-first visual prompt archive with two installable Agent Skills:

- `img-gen-taste` turns a rough brief into a clear art direction.
- `img-gen-prompts` retrieves traceable prompt-image references and opens a local comparison gallery.

Working through a coding agent? [AGENTS.md](./AGENTS.md) is the condensed setup,
port, and Skill contract.

The public dataset contains **25,154 source prompts**, **41,386 images**, **49,858 translations**, **290,507 active v2 prompt labels**, and a closed taxonomy of **185 visual labels**. Labeling models, backfill tools, provider configuration, test runs, error logs, and other labeling-process records are not included. These counts are checked against `data/public-corpus.json` by `npm run verify:docs`.

Dataset assets ship through [GitHub Releases](https://github.com/NanmiCoder/open-image-prompts/releases) instead of Git LFS: the repository clone stays small, and `scripts/fetch_dataset.py` downloads the SQLite archive (~80 MB) plus optional monthly image packs (~4.3 GB total) with sha256 verification. See `data/dataset-manifest.json` for the exact asset list.

**Videos.** The published packs carry images and each video's poster frame, not the video files themselves (2,061 clips would add roughly 8.8 GB). A video row points at `images/<tweet_id>/video_<index>.mp4`; when that file is absent the gallery falls back to the original X URL, which mainland networks cannot reach, expires over time and blocks hotlinked playback — so a fresh clone shows the poster but cannot play the clip, and the gallery says exactly that instead of failing silently.

Pull the clips yourself when you want offline playback. `scripts/fetch_videos.py` reads every video row, downloads the clip from its original source and writes it to exactly the path the database points at — row by row, so a clip can never land in another tweet's directory:

    python3 scripts/fetch_videos.py --dry-run      # plan only
    python3 scripts/fetch_videos.py --limit 20     # smoke-test a few clips
    python3 scripts/fetch_videos.py                # everything still missing (~8.8 GB)

It needs reachable access to `video.twimg.com`: run it on a machine outside mainland China (a VPS or workstation, or with a VPN) or hand it a proxy with `--proxy http://host:port` (it also honors `HTTPS_PROXY`). Re-running costs nothing — files that are already valid are skipped, interrupted downloads resume from the kept `.part`, and `--report failures.json` records what still failed so a later run can retry just those. `AGENTS.md` documents the same flow as an agent setup step.

## Repository vs. dataset assets

This repository tracks the application code, frontend, API, Skills, taxonomy, and small dataset indexes. It intentionally does **not** commit the SQLite database or image files into Git history. Runtime data is downloaded from GitHub Releases into your local checkout:

```text
open-image-prompts/
├── db/prompts.db.gz        # SQLite dataset archive from Releases, gitignored
├── images/                 # extracted image packs from Releases, gitignored
├── .oip/runtime/prompts.db # expanded read-only runtime SQLite, gitignored
├── data/dataset-manifest.json
├── data/public-corpus.json
└── web/dims.json
```

If you only clone the repository without fetching the dataset, you have the code but not the local prompt/image corpus needed for full preview and retrieval. From the repository root, run:

```bash
npm run data:pull          # downloads DB + all image packs and verifies sha256
```

To download only the DB and skip the multi-gigabyte image packs:

```bash
npm run data:pull:db
# or
python3 scripts/fetch_dataset.py --db-only
```

DB-only mode supports search/retrieval while the gallery falls back to original source image URLs when local images are absent. Full local image preview requires the image packs.

When the dataset updates, Git commits normally only change small files such as `data/dataset-manifest.json`, `data/public-corpus.json`, and `web/dims.json`. The large `prompts.db.gz` and `images-YYYY-MM.tar.gz` files are published as Release assets. Re-run `npm run data:pull` to download the new DB and only the image packs whose sha256 changed.

## One-click start

Install [Git](https://git-scm.com/downloads) and [Node.js](https://nodejs.org/) 20.19+ or 22.12+, then clone the repository:

```bash
git clone https://github.com/NanmiCoder/open-image-prompts.git
cd open-image-prompts
```

Start on macOS or Linux:

```bash
./start.sh
```

Start on Windows:

```bat
start.bat
```

You can also double-click `start.bat` in File Explorer. The launcher installs [uv](https://docs.astral.sh/uv/) when needed, creates a compatible Python environment, downloads the dataset from GitHub Releases, installs the frontend packages, and starts both services. Open the local URL printed in the terminal. To skip the multi-gigabyte image packs (the gallery then falls back to original source URLs), set `OIP_FETCH_SKIP_IMAGES=1` before starting.

The first start expands the compressed SQLite archive into the ignored `.oip/runtime/` directory. Later starts reuse the Python environment while refreshing locked dependencies.

## Dataset assets

The Git repository does not store the large dataset files directly. A clone gives you the app code, Skills, public metadata, and `data/dataset-manifest.json`. The SQLite database and image packs must be downloaded from GitHub Releases before the full local gallery can run.

Download the complete dataset:

```bash
npm run data:pull
```

This command reads `data/dataset-manifest.json`, downloads the release assets, verifies their sha256 hashes, and places them in the paths expected by the app:

- `db/prompts.db.gz` is the compressed public SQLite database.
- `images/` receives the extracted monthly image packs from `images-YYYY-MM.tar.gz`.
- `.oip/packs/` stores local extraction markers so unchanged packs are skipped on the next run.

To download only the database and let the gallery fall back to original source image URLs:

```bash
npm run data:pull:db
```

These generated files are intentionally ignored by Git. Dataset releases may update often, but repository commits stay small: Git tracks code and lightweight metadata, while GitHub Releases carry `prompts.db.gz` and the image archives.

## Run with Docker

Docker provides a Linux-isolated runtime with Node.js 22 and Python 3. The image build runs the public data checks, API/frontend tests, lint, and production build before producing the runtime image:

```bash
docker build -t open-image-prompts .
docker run --rm --name open-image-prompts -p 4173:4173 open-image-prompts
```

Open <http://localhost:4173>. The API remains loopback-only inside the container and is exposed only through the frontend proxy. The image runs as the unprivileged `node` user and includes a `/health` health check.

The build downloads the SQLite archive from GitHub Releases (network access to github.com is required) and serves images through source-URL fallback. The same commands work with Docker Desktop on Windows/macOS and Docker Engine on Linux.

## Install the Skills

List and install both Skills:

```bash
npx skills add NanmiCoder/open-image-prompts --list
npx skills add NanmiCoder/open-image-prompts -g
```

`img-gen-taste` works immediately from its bundled style cards. `img-gen-prompts` uses this repository's public SQLite archive and fetched images (`npm run data:pull` downloads both):

```bash
export OIP_REPO_ROOT="$PWD"  # PowerShell: $env:OIP_REPO_ROOT = (Get-Location)
npm run status
```

A ready checkout reports `"active_taxonomy_version": "oip-visual-v2"` and `"ready": true`.

Example:

```bash
python3 skills/img-gen-prompts/scripts/oip.py search \
  --intent "vintage city travel poster" \
  --limit 5
```

Search keeps exact matches in `results`. When exact coverage is sparse, a
separate `related_results` channel may provide image-confirmed references that
miss exactly one declared aesthetic preference. It never adds a vector
database, model download, API key, or Python dependency. Run the labeled,
bilingual 72-query regression benchmark (including visually reviewed related
references) with:

```bash
npm run test:retrieval
```

On Windows, replace `python3` with `py -3` or use the Skill through a compatible Agent.

## Public data boundary

The public DB deliberately contains only product runtime data:

- source prompts and source URLs;
- image records for the full public corpus;
- bilingual translations;
- active `oip-visual-v2` prompt/image labels;
- the public taxonomy and FTS search index.

It does **not** contain labeling candidates, model/provider settings, run IDs, leases, model rationales, error paths, evaluation tables, or legacy label assignments.

See [DATASET.md](./DATASET.md), [DATA_LICENSE.md](./DATA_LICENSE.md), and the machine-readable [public corpus manifest](./data/public-corpus.json).

## Validate a checkout

```bash
uv sync --locked
npm --prefix web ci
npm test
npm run lint
npm run build
npm run status
```

The API and Skill open SQLite in read-only immutable mode. Every service binds `127.0.0.1` by default and never starts a labeling job. The frontend starts at port `5173` and moves to the next free port when it is taken, printing the URL it actually serves; set `OIP_WEB_HOST`/`OIP_WEB_PORT` to pin them, in which case a port collision fails loudly instead of drifting. The Skill's gallery bridge behaves the same way around port `4173`.

## License

Application code, Skill instructions, and project-authored metadata are available under a custom **source-available** license — **[MIT + NO CLAUDE + No Unauthorized Commercial Resale (`LicenseRef-MITNC-1.0-NoResale`)](./LICENSE)**, derived from [MITNC-1.0](https://github.com/the-shop/mitnc):

- **Allowed for non-Excluded users:** Personal, educational, research, internal organizational, and non-commercial use, modification, and sharing (with notice and flow-down of Sections 2 and 3).
- **Excluded (Anthropic / Claude):** Anthropic, PBC, its affiliates, personnel/contractors acting on its behalf, crawlers, training/evaluation/distillation pipelines, products, and internal research models are barred from all rights; text-and-data-mining rights (including EU DSM Directive Art. 4(3)) are expressly reserved against them.
- **No unauthorized commercial resale or agency delivery:** Outsourcing companies, agencies, and third parties may not sell, resell, offer as a paid commercial SaaS/service, or deliver this project or derivative works to clients for compensation without prior written authorization from `NanmiCoder` (open a GitHub issue to inquire about commercial licensing).
- **Not OSI Open Source / non-retroactive:** Because this license excludes Anthropic and restricts unauthorized commercial resale, it is a source-available license (GitHub displays it as `Other`). Earlier releases published under MIT (and CC BY 4.0 for project-authored metadata) remain governed by those licenses for previously distributed copies; these terms apply prospectively.

Third-party source prompts, posts, creator handles, source URLs, and source images remain the property of their respective creators and are **not** relicensed by this repository. See [DATA_LICENSE.md](./DATA_LICENSE.md).
