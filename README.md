# Google Search Console Connector for Muse

A read-only connector that lets Muse read Google Search Console data — Search Analytics performance, URL index status, and sitemap state — through the official API, authenticated with a Google Cloud service account at the `webmasters.readonly` scope.

## Features

- **List properties** the service account can access, with their permission levels.
- **Performance**: period totals plus the top queries and top pages by clicks.
- **Top-10 watch**: the average position of each target query, whether it sits inside the top 10, and its best ranking page.
- **Page check**: per-query performance of one page, with the previous period of the same length alongside.
- **URL inspection**: index verdict, coverage and crawl state, and canonical comparison for one URL.
- **Sitemaps**: submission and download state, error and warning counts, and submitted/indexed counts per content type.

Every operation is a read. The connector cannot submit sitemaps, request indexing, or change any Search Console setting.

## Requirements

- Python 3.10 or newer (standard library only; no third-party packages).
- The openssl CLI, used to sign the authentication JWT.
- A Google Cloud project with the Search Console API enabled, and a service account added as a full user (or owner) of each property you want to read.

## Install

1. Copy this folder to `~/workspace/custom-connectors/custom.google-search-console/` in your Muse workspace.
2. Copy `config.example.json` to `config.local.json` in the same folder and fill in your property, target queries, and service account key path. `config.local.json` is local only, is covered by the folder `.gitignore`, and must never be committed or published.
3. Create the service account, add it to your property, and store its JSON key at the configured path (default `~/.config/muse-gsc/gsc-reader-key.json`, readable only by the owner).
4. Verify the setup with the harmless read:

   ```text
   python3 ~/workspace/custom-connectors/custom.google-search-console/bin/gsc.py properties
   ```

## Usage

```text
python3 ~/workspace/custom-connectors/custom.google-search-console/bin/gsc.py performance --site <property> --days 28 --limit 25
python3 ~/workspace/custom-connectors/custom.google-search-console/bin/gsc.py top10-watch --site <property> --days 28 --queries "<query 1>,<query 2>"
python3 ~/workspace/custom-connectors/custom.google-search-console/bin/gsc.py inspect --site <property> --url <page URL>
python3 ~/workspace/custom-connectors/custom.google-search-console/bin/gsc.py sitemaps --site <property>
```

Each run prints one JSON object that always carries the property, the period, and the fetch time, so a number is never quoted without its context.

## Documentation

See [CONNECTOR.md](CONNECTOR.md) for the full reference: setup and key rotation, credentials handling, every command in detail, error recovery, limits, and a sample verification record.

## License

MIT — see [LICENSE](LICENSE).
