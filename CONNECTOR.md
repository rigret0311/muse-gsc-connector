# Google Search Console

- `custom.google-search-console` connects Muse to the Google Search Console API over REST. It authenticates with a Google Cloud service account at the read-only `webmasters.readonly` scope and calls only `www.googleapis.com` and `searchconsole.googleapis.com`.

- The helper lives at `~/workspace/custom-connectors/custom.google-search-console/bin/gsc.py`. It lists accessible properties, reads Search Analytics performance data, checks URL index status through the URL Inspection API, and reads sitemap state.

- Every operation is a read. This connector cannot submit sitemaps, request indexing, or change any Search Console setting.

- Verified live: `properties`, `performance`, `sitemaps` and `inspect` all returned real data (see Verification record). `top10-watch` and `page-check` are still untested.

## Requirements

- Python 3.10 or newer. The helper uses only the standard library (including `dict | None` type syntax), so there are no third-party packages to install.
- The openssl CLI, which the helper uses to sign the authentication JWT.
- A Google Cloud project with the Search Console API enabled, and a service account added as a user of each property you want to read (see Connect).

## Install

1. Copy this folder to `~/workspace/custom-connectors/custom.google-search-console/` in the Muse workspace, keeping the layout: `CONNECTOR.md`, `connector.yaml`, `config.example.json`, and `bin/gsc.py`.
2. Copy `config.example.json` to `config.local.json` in the same folder and fill in your own property, target queries, and key path. `config.local.json` is local only and is covered by the folder `.gitignore`.
3. Create the service account and store its JSON key as described under Connect.
4. Prove the install with the harmless `properties` read under Connect.

## Connect

- Authentication is a service account, not an OAuth user flow. Set it up as follows:

  - Google Cloud project `YOUR_PROJECT_NAME` (project ID `YOUR_PROJECT_ID`) with the Search Console API enabled.
  - Service account `SERVICE_ACCOUNT_EMAIL`.
  - The service account is added to the property as a **full user**. Full user (or owner) permission is a precondition: the URL Inspection API rejects restricted users, while the other commands work either way.
  - The service account JSON key is stored at `~/.config/muse-gsc/gsc-reader-key.json`. The key value is never written into this doc, the helper, or any log or output. The helper reads the path from `service_account_key` in the local config, falling back to that default path.

- To reissue the key (rotation, loss, or a rejected credential):

  1. In the Google Cloud Console for project `YOUR_PROJECT_NAME`, open IAM → Service accounts → the service account → Keys, and add a new JSON key. Download it once.
  2. Replace the file at `~/.config/muse-gsc/gsc-reader-key.json` with the downloaded JSON, keeping the file readable only by the owner (mode 600).
  3. Prove the new key with the harmless `properties` read below, then delete the old key in the console.

- Before relying on the connector in a conversation, prove access with the harmless read below. It lists the properties the service account can access and changes nothing:

```text
python3 ~/workspace/custom-connectors/custom.google-search-console/bin/gsc.py properties
```

## Credentials

- The helper reads the service account key JSON from the configured path, builds a short-lived RS256 JWT scoped to `webmasters.readonly`, and exchanges it at `oauth2.googleapis.com/token` for an access token, which it sends as `Authorization: Bearer`. Signing runs through the openssl CLI: the private key is written only to a mode-0600 temporary file that is deleted immediately after signing. The key material and the access token never appear in arguments, environment variables, files, or output; the token lives in memory only for the run.

- Never put a key, token, password or cookie in this doc, a helper, a command argument, an environment variable or a log. Never ask the user to paste one in chat.

- Keep redirects disabled on authenticated requests. The helper refuses redirects.

- On a 401 or 403, check the setup first: the key file exists at the configured path and is a service account key, the service account is still a user of the property, and the scope matches. Only when a request that carried a fresh token is still rejected, reissue the key as described under Connect.

## Local configuration

- The property name and the target query list are site-specific values, so they are never hard-coded in the helper or used as defaults in this doc. Pass `--site` and `--queries` on each call, or keep defaults in `config.local.json` beside this doc.

- Copy `config.example.json` to `config.local.json` and fill in the real values. The file is local only, is covered by the folder `.gitignore`, and must never be published or committed to a public repository.

- A target query entry is either a plain string or an object with `query` and an optional `page`, which narrows the watch to one query and page pair.

- The helper reports `fetched_at` in the Asia/Tokyo timezone, and the inspect command defaults to language `ja`. These are the author's locale defaults; the data itself is unaffected, but expect those defaults (or adjust the code) if you run the helper elsewhere.

## List properties

- List every property the service account can access, with its permission level. Use this first to learn the exact property names, which the other commands take word for word. Verified.

```text
python3 ~/workspace/custom-connectors/custom.google-search-console/bin/gsc.py properties
```

- Read the answer under `properties`, where each entry carries `property` and `permission_level`. A URL-prefix property looks like a full URL with a trailing slash, and a Domain property starts with `sc-domain:`.

## Read performance

- Read the totals for one period plus the top queries and top pages by clicks. Use it for the weekly measurement pull and for spot checks of a property. Verified.

```text
python3 ~/workspace/custom-connectors/custom.google-search-console/bin/gsc.py performance --site <property> --days 28 --limit 25
```

- Omit `--start` and `--end` to use the default period, which ends three days before today because Search Console data lags two to three days. Pass `--type` to switch the search type, and `--include-fresh` to include fresh partial data that can still change.

- Read the totals under `summary` and the rankings under `top_queries` and `top_pages`. Every row carries `clicks`, `impressions`, `ctr` as a fraction, `ctr_percent`, and `position` as the average position over the period.

- The envelope always carries `property`, `period` with `start`, `end` and `days`, and `fetched_at`, so a number is never quoted without its period and property.

## Watch target queries

- Report the current average position of each target query over the period, whether it sits inside the top 10, and the best ranking page for it. Use it to build the weekly top-10 watch table for the target query set. Untested.

```text
python3 ~/workspace/custom-connectors/custom.google-search-console/bin/gsc.py top10-watch --site <property> --days 28 --queries "<query 1>,<query 2>"
```

- Take the target queries from `--queries`, from `--queries-file` with a JSON list, or from the local config when neither flag is given. Read the answer under `targets`, sorted by position, with `in_top10_count` counting how many targets sit inside the top 10.

- Treat `position` as an average across the whole period and across devices and locations. A value at or below 10 means the query averaged inside the top 10, not that every search showed it there.

- A target with `has_data` set to false had no impressions in the period, so it has no measurable position yet.

## Check one page

- Read the per-query performance of one page for the period, with the previous period of the same length alongside. Use it after publishing or rewriting an article to see which queries moved. Untested.

```text
python3 ~/workspace/custom-connectors/custom.google-search-console/bin/gsc.py page-check --site <property> --url <page URL> --days 28
```

- Read the page totals under `current` and `previous_period`, the difference under `totals_delta`, and the merged query list under `current.queries`, where each row carries the previous values and deltas. A negative `position_delta` means the position improved.

## Inspect a URL

- Read the URL Inspection API result for one URL in the property. Use it to confirm whether a newly published article is indexed and how Google last crawled it. Verified.

```text
python3 ~/workspace/custom-connectors/custom.google-search-console/bin/gsc.py inspect --site <property> --url <page URL>
```

- Read `verdict`, `coverage_state` and `indexing_state` for the index decision, `last_crawl_time` and `page_fetch_state` for the crawl, and `google_canonical` against `user_canonical` for canonical mismatches.

- The URL Inspection API needs the service account to hold owner or full user permission on the property. A restricted user gets an error here while the other commands still work.

## Read sitemaps

- List the sitemaps submitted for the property, with submission and download times, error and warning counts, and the submitted and indexed counts per content type. Use it to catch a stale or failing sitemap. Verified.

```text
python3 ~/workspace/custom-connectors/custom.google-search-console/bin/gsc.py sitemaps --site <property>
```

- Read the answer under `sitemaps`. An entry with `is_pending` set to true has not been processed yet.

## Recover from errors

- An HTTP 403 with a message about the user not having access to the property means the service account is not a user of that property, or the property name is misspelled. Run the properties command and copy the name exactly.

- An HTTP 403 on the inspect command alone usually means the service account is a restricted user of the property. The URL Inspection API requires owner or full user permission.

- An HTTP 400 about the date range usually means the start date is after the end date, or the range reaches before the roughly 16 months of data Search Console keeps.

- Reaching `www.googleapis.com` can be slow, and a first call sometimes times out before the API answers. When that happens, retry the same call exactly once before treating it as a failure. This was observed in live testing, where the retry succeeded.

- Every call through this connector is a read and changes nothing on the provider side, so a failed call is safe to retry as is.

## Limits

- Only the operations above exist. `properties`, `performance`, `sitemaps` and `inspect` are verified (see Verification record); `top10-watch` and `page-check` remain untested.

- One Search Analytics request returns at most 25,000 rows. The helper asks for at most the `--limit` rows per ranking, which stays far below that ceiling for the weekly measurement use.

- Search Analytics data is final only after two to three days. Numbers for the most recent days can move, which is why the default period ends three days back and fresh data is opt-in.

- Positions are averages. The API does not return the position of one individual search.

- The URL Inspection API has a documented quota of 2,000 queries per day per property. The inspect command uses one query per call.

## Verification record

- Example verification run (illustrative only: every value below is a sample, not a measurement from a real property) against the property `https://example.com/`, service account authentication (JWT signed with openssl, exchanged for an access token):

  - `properties`: the property was returned with `permission_level` `siteFullUser`.
  - `performance` for 2024-12-18 to 2025-01-14 (28 days, final data): clicks 12, impressions 1,240, average position 18.42. Top query 「example query」 with 350 impressions at average position 12.34.
  - `sitemaps`: `sitemap.xml` last downloaded 2025-01-14, 120 URLs submitted, 0 errors.
  - `inspect` on `https://example.com/`: verdict PASS, coverage state 「送信して登録されました」, last crawl 2025-01-10, Google canonical matches the user canonical.
  - In the original live test, one first call timed out reaching `www.googleapis.com`; a single retry succeeded (see Recover from errors).

- `top10-watch` and `page-check` have not been run yet and remain untested.

## Related skills

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
