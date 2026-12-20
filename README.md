# MangaVerse Remanga-family recipes

Signed MangaVerse recipe registry for the Remanga-family source
**Remanga** (`remanga.org`). This registry publishes one real provider.

- Registry: <https://brainervirus.github.io/mv-recipes-remanga/index.json>
- Provider: `remanga` v1.0.0 — [`recipes/remanga.recipe.json`](recipes/remanga.recipe.json)
- Publisher fingerprint: `Brkh JWSC yy5Q __2Y PZil uQ` (`publisherId` `brainervirus`, key `remanga-key-1`)
- Domains: `api.remanga.org`, `remanga.org`, `*.reimg.org`, `*.reimg2.org`
- Languages: `ru` · Content flags: `nsfw: true`, `suggestive: true`, `violence: true`
- Operations (all GET): `search`, `browseLatest`, `browsePopular`, `detail`, `chapters`, `pages`
- Platform support: **Desktop only** (DDoS-Guard returns HTTP 403 challenge HTML to both Cloudflare Workers `AS13335` and Vercel Serverless `AS16509` in the 2026-12-20 live egress spike; Electron desktop fetches directly from the user's own IP with HTTP 200 and no account required)

Verify the checked-in signed bundle and registry locally with
`node scripts/sign.mjs --verify` (after `npm ci --ignore-scripts`). Compare the
fingerprint with the publisher through a separate channel before confirming an
install in the app.

## Recipe notes and upstream limits

- **Next.js site plus public JSON API.** `remanga.org` is a custom Next.js
  site behind DDoS-Guard. HTML routes return 200 with a browser User-Agent,
  but title and chapter pages are 0.4–1.1 MiB (close to the engine's 2 MiB
  response cap) and embed React Server Component flight payloads rather than
  server-rendered page images. All six operations therefore read the public
  JSON API on `api.remanga.org` (the same `/api/v2/...` routes also answer on
  `remanga.org`). All requests are direct anonymous GETs; the DDoS-Guard
  `__ddg*` cookies are not declared or used. The API answers 200 with or
  without a browser User-Agent, with `accept: application/json` only.
- **Measured endpoint map.**
  - Search — `GET /api/v2/search/?query={query}&page={page}&count={limit}`.
    Response: `{"meta":{"total_items","total_pages","page"},"results":[...]}`.
    Empty query is HTTP 400 `parse_error`, so `query` is required
    (`minLength: 1`). Pages of 5 for `ванпанчмен` are disjoint (page 1 and 2
    of 13 total); `один удар` returns 2 hits. `count` accepts up to 100.
  - Browse latest — `GET /api/v2/search/catalog/?page={page}&count={limit}&ordering=-chapter_date`.
    Its `ordering=-chapter_date` lists titles by latest chapter date; 30 per
    page, pages 1 and 2 are disjoint (0 overlap). The alternative
    `/api/v2/titles/last-chapters/?page={page}&count={limit}` returns 30
    chapter rows with a nested `title`; after the engine's title dedupe a
    page holds ~25 titles and consecutive pages share ~3 titles, so the
    catalog ordering is the better latest-titles feed.
  - Browse popular — `GET /api/v2/search/catalog/?page={page}&count={limit}&ordering=-views`.
    Strictly descending by `total_views` (martial_peak 152M first), 30 per
    page, pages 1 and 2 disjoint (0 overlap). `ordering=-rating` and
    `ordering=-count_chapters` also work; `ordering=-total_views` is HTTP
    400. Catalog caps `count` at 30 (`count=31` → HTTP 400); `/api/v2/titles/`
    caps at 20 and ignores ordering, and `/api/v2/titles/top/` is not
    strictly sorted by views, so neither is used.
  - Detail — `GET /api/v2/titles/{mangaId}/` (trailing slash required; without
    it the API answers 301). `mangaId` is the upstream `dir`, which may carry
    a date prefix with angle brackets (for example
    `<13.10.2026>one_punch_man_`); the engine percent-encodes it and the API
    answers 200. v2 detail (rather than v3) is used because it also exposes
    `branches[0].id` for the chapters step.
  - Chapters — two steps: `GET /api/v2/titles/{mangaId}/` →
    `branch_id = branches[0].id` → `GET /api/v2/titles/chapters/?branch_id={branchId}&page={page}&count={limit}`.
    Response `{"next":2,"previous":null,"results":[...]}` has no total count;
    `count` is capped at 50 server-side (`count=100` returns 50).
  - Pages — `GET /api/v2/titles/chapters/{chapterId}/` with a global numeric
    chapter id; the recipe appends the ignored echo query
    `?title_dir={mangaId}` because the app's provider contract always passes
    both `mangaId` and `chapterId` and the recipe grammar requires every
    declared param to appear in the URL template (the API returns the same
    200 payload with or without it).
- **Search/browse/detail mapping.** Search and catalog items expose `dir`,
  `main_name` and `cover: {low, mid, high}` relative paths under
  `/media/titles/...`; the recipe resolves `cover.mid` against
  `baseUrl: "https://remanga.org/"`. Detail maps `dir`, `main_name`,
  `description` (`strip-html`; the API returns HTML paragraphs),
  `cover.mid` (`absolute-url`) and `tags` from `genres` sorted by `name`
  (`select: "name"`; a title carries 7–11 genre labels). Covers are fetched
  from `remanga.org` and answer 200 `image/jpeg`/`image/webp` without a
  Referer.
- **Chapters mapping.** `chapterId` is the numeric row `id` (stringified by
  the mapper), `title` is `chapter` (the upstream display number, for example
  `"133"`; `name` is empty for most rows and the grammar has no fallback),
  `index` is the numeric `index` (engine sorts ascending; branch 375 of
  `one_punchman_one` has 116 chapters across 3 pages: index 1 → id 186550,
  index 116 → id 419977, chapter 1 → chapter 133), and `publishedAt` is
  `upload_date` through `date-iso`. A title with several branches uses the
  first branch (`branches[0].id`), matching the detail page's default branch.
- **Long chapter feeds hit the engine budget.** The feed follows pages at
  `limit` 50 for at most 20 requests / 2,000 raw rows. `one_punchman_one` (116
  chapters) finishes in one pass (`complete: true`); `martial_peak`
  (3,865 chapters on one branch) returns `complete: false` with a
  continuation token.
- **Pages and nested image slices.** Chapter JSON `pages` is an array of
  arrays of page objects. The outer array is a logical page and inner entries
  are image slices (often one image; `ryasnya` chapter 2832647 has 38 outer
  entries and 72 images, with small 100px trailing slices). `items:
  "json.pages[][]"` flattens both levels in document order so no slice is
  lost: `one_punchman_one` chapter 186550 yields 16 ordered pages, `ryasnya`
  chapter 2832647 yields 72. The first two pages of chapter 186550 fetched
  200 `image/jpeg` (41,717 and 94,681 bytes) with no Referer.
- **Image hosts and Referer decision (no `imageReferer`).** Every observed
  `pages[].link` is on `img3.reimg2.org`; the chapter JSON `server` block
  also names the primary `https://img3.reimg.org/` and fallback
  `https://img3.reimg2.org/`, and the site CSP lists `img`, `img3` and `img5`
  on both roots plus `img-reserve.reimg2.org`, so domains declare
  `*.reimg.org` and `*.reimg2.org`. Live probes of an
  `img3.reimg2.org` image returned **200 `image/webp` with no Referer, with
  `Referer: https://remanga.org/`, with `Referer: https://api.remanga.org/`,
  with the chapter page URL as Referer, and with no User-Agent**. The same
  path on `img3.reimg.org` answered 403, so only the URLs returned by the API
  are used. Covers on `remanga.org` also answer 200 without a Referer.
  Therefore the recipe declares **neither** the pages-operation
  `imageReferer` nor the document-root cover `imageReferer`; the generated
  SDK schema still accepts both fields.
- **Paid chapters have no pages.** Licensed/paid chapters (for example
  `solo-leveling_` chapter 211773, `is_paid: true`, `purchase_type: 3`, and
  many fresh releases on the latest feed) return `pages: []` to anonymous
  callers. The `pages` operation then yields an empty page list; the recipe
  does not bypass payment, cookies or access control. `martial_peak` older
  free chapters (for example chapter 1, id 26163) still return 18 pages.
- **Content flags.** The site carries explicit/18+ catalogue entries: titles
  with `age_limit: 18+` (including `solo-leveling_`, `martial_peak` and the
  title `hentai`), the `Этти` genre, and search hits for adult terms;
  violence/action titles are common. All three flags are `true`. The source
  and chapter text are Russian (`languages: ["ru"]`); operations declare
  `language: {"mode": "none"}` because the API has no language parameter.

## Publish

1. Fork or copy the template, rename it and use `main`. In `family.json` set
   `name`, stable unique registry, publisher and key IDs, and the exact public
   HTTPS Pages `baseUrl` including the trailing slash.
2. Add SDK v1/v2 JSON recipes under `recipes/`. Use unique provider IDs and
   simple filenames. Remove `signed/<id>.json` when dropping a provider.
   Increase the family-wide `revision` on each changed release, including
   reverts; clients reject rollback and conflicting digests at the same
   revision.
3. [Generate keys and set the Actions secret](keys/README.md). Commit the
   public key.
4. With Node 24, run `npm ci --ignore-scripts` and `node scripts/validate.mjs`.
   Pull requests validate without secrets. Enable **Settings → Pages → GitHub
   Actions**, protect main, then merge or run the workflow on main. It signs,
   verifies and uploads a Pages artifact. The deployed `index.json` is
   authoritative; CI rewrites the checked-in `signed/` and `index.json` in the
   working tree before staging `dist/`.
5. Check the deployed registry and publish its fingerprint independently. Share
   the Pages URL. Users can choose **Add to web app** or **Add to desktop app**,
   compare fingerprints and review permissions before confirming. To import the
   family in a registry-capable client, use the absolute Pages `index.json` URL.
   App versions without link support can import a `signed/<id>.json` URL manually.

## Wire format

`registry-import.ts` reads `name`, `registryUrl`, `publisherKeys`, and `entries`.
Each entry has `name`, `manifestUrl` and a v2 descriptor. `manifestUrl` equals
`artifactLocator` and serves the raw recipe. For individual installs,
`recipe-install.ts` accepts `{descriptor, recipe, publisherKeys}`. The app derives
the provider manifest itself. `installUrl` (bundle), `fingerprint` (full) and
`displayFingerprint` (grouped, also used for `fp`) are Pages conventions outside
the signed descriptor. The links assume client route support. A same-site
fingerprint alone cannot establish publisher identity.

`scripts/sdk.mjs` is a generated ESM snapshot from MangaVerse
`dce364f4bec8b91aef609fe67440b7d6f021e5d0` (esbuild 0.28.2, Node platform,
external `zod` and `tldts`). It was regenerated from `origin/main` because the
template snapshot predated both `imageReferer: z.literal("origin")` fields:
the pages-operation opt-in and the document-root cover opt-in (PR #741), plus
the recipe schema and canonical SHA-256 digest, descriptor parsing,
agreement, signing bytes and fingerprint helpers from
`registry-signatures.ts`. Verify the checked-in registry with
`node scripts/sign.mjs --verify`. CI runs `node scripts/sign.mjs` with the
secret before verifying. Verification checks the local public key, signatures,
recipe digests, bundles and index; device trust and revocation remain client
decisions.

## Source policy

The 2026-12-20 policy guidance calls for declaring clearance needs where
supported, GET-only web access for approved sources, and user-assisted desktop
clearance once per domain. The checked-out `docs/overhaul/05-providers.md`
excludes circumvention and spoofing. The current strict schema has no generic
clearance field. Document requirements in the family README until supported;
never distribute cookies, credentials or bypass code. Signing does not grant
web approval. The recipe does not bypass DDoS-Guard, payment or any access
control: all operations are direct anonymous GETs of public JSON endpoints, and
paid chapters are returned as empty page lists rather than circumvented.
