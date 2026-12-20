# realYouTube

[Download the self-host kit](./realyoutube-self-host.zip), unzip it, and follow the steps below. The kit rebuilds the catalogue using the original sources. No video files or private deployment data are bundled.

HackerTube’s Hacker News recommendations and TristanTube’s channel tiers and picks in a single video library. Browse, keyword search, tier and duration filters, Watch Later, TV mode, and inline playback. This is an independent project, not affiliated with YouTube, Google, Andrej Karpathy, or Tristan Hume. No video files or private server credentials are included.

## Run it on your computer

1. Install **Node.js 20+** and **Python 3.10+**.
2. Download the HackerTube ZIP from [HackerTube's official data page](https://hackertube.org/data), and save TristanTube's [published videos.json](https://karpathy.ai/tristan-tube/videos.json). Keep the original files on your computer.
3. In the project folder:
   ```sh
   python3 scripts/import_sources.py ~/Downloads/hackertube-data.zip ~/Downloads/videos.json
   sh scripts/build.sh
   python3 scripts/serve.py
   ```
4. Open http://127.0.0.1:8765. No account required. The local preview accepts connections only from your machine. Video playback still needs internet access and YouTube's permission to embed the upload.

The importer reconstructs one deduplicated catalogue. At the tested snapshot it contained 53,146 video IDs. Releases contain the code and import scripts, not a mirror of TristanTube's metadata/prose or generated catalogue. The official HackerTube export omits some YouTube metadata. Entries without duration or date will not match those filters; personalized lists and upstream live playlists are not imported. Local keyword/topic search needs no AI service.

## Host your own copy

**Public:** Deploy the generated `dist/` from `sh scripts/build.sh public` to your own static host. Configure unknown app routes to serve `index.html`; Cloudflare Pages handles this when there is no top-level `404.html`. The public build has no account gate or noindex directive. Do not upload a data build for which you lack redistribution rights; for personal use, choose a protected deployment instead.

**Private on Cloudflare Pages:** Run `sh scripts/build.sh cloudflare-private`. Use your own Pages project in advanced mode, upload only `dist/`, and configure your own server-side secrets `MERGETUBE_USERNAME` and `MERGETUBE_PASSWORD` (at least 10 characters; use a unique generated password). Bind your own KV namespace as `AUTH_KV`. Optionally bind Workers AI as `AI` for semantic search. Installing Brotli before building adds precompressed copies; it is optional. The Worker fails closed without sign-in settings. Verify that a signed-out request to `/data/catalog.json` returns 401 before sharing the URL. This private option intentionally sends noindex. Do not put credentials in git, JavaScript, or a shared ZIP.

**Private on another host:** Use a static host's access controls or place the public-mode site behind a reverse proxy that provides HTTPS and authentication. Protect every route and asset, not just the homepage. Do not expose the included Python preview server to the internet.

## Credits and data terms

- Andrej Karpathy's [HackerTube](https://hackertube.org/data), via [open-index/hacker-news](https://huggingface.co/datasets/open-index/hacker-news) and Hacker News; the source database export is [ODC-By 1.0](https://opendatacommons.org/licenses/by/1-0/). Individual comments remain their authors' work.
- Andrej Karpathy's [TristanTube](https://karpathy.ai/tristan-tube/), based on [Tristan Hume's YouTube tier list](https://thume.ca/2026/11/01/youtube-tier-list-2026/). The self-host kit links to the source rather than relicensing or mirroring it.
- YouTube videos remain on YouTube. Keep upstream notices; do not rehost videos or treat third-party material as licensed by this repository.

This edition is provided for downloading, adapting, and running your personal instance. No third-party rights are granted by releasing the project code.
