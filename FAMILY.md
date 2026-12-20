# Remanga family — site knobs

This family documents the knobs that differ between Remanga-family sites. The
first (and currently only) provider is `recipes/remanga.recipe.json`, so every
site-specific value lives in one JSON document plus the table below.

## Template knobs (change these per site)

| Knob | remanga value | How it was verified live |
| --- | --- | --- |
| `source` / origin | `https://remanga.org` | `remanga.org` answers 200 with DDoS-Guard cookies and a server-rendered Next.js App Router page. All data operations use `api.remanga.org` (the same `/api/v2/...` routes also answer on `remanga.org`). |
| `domains` | `api.remanga.org`, `remanga.org`, `*.reimg.org`, `*.reimg2.org` | Every observed page image link is `img3.reimg2.org`; chapter JSON `server.link` is `https://img3.reimg.org/` and `server.fallback_link` is `https://img3.reimg2.org/`; the site CSP names `img`, `img3`, `img5` on both roots and `img-reserve.reimg2.org`. Covers live at `remanga.org/media/titles/...`. |
| `languages` / operation `language` | `["ru"]`; every operation `{"mode": "none"}` | Russian titles, descriptions and chapters; the API has no language query parameter. `capabilities` equals operation names. |
| `contentFlags` | `nsfw: true`, `suggestive: true`, `violence: true` | `age_limit: 18+` on titles (for example `solo-leveling_`, `martial_peak`, `hentai`), genre `Этти`, adult-term search hits, and many action/violence series. |
| Search route | `GET https://api.remanga.org/api/v2/search/?query={query}&page={page}&count={limit}` (count max 100, default 30) | `query=ванпанчмен` count=5: page 1 and page 2 are 5 disjoint rows each (`meta.total_items: 13`); `query=один удар` returns 2; empty `query=` → HTTP 400 `parse_error`; `query=наруто` count=30 page 3 → 0 rows, `meta.total_pages: 2`; count=100 works (100 rows for `query=one`, 877 total). Response has `meta.total_items`, so `totalPath: json.meta.total_items`. |
| Browse latest | `GET https://api.remanga.org/api/v2/search/catalog/?page={page}&count={limit}&ordering=-chapter_date` (count max 30, default 30) | `ordering=-chapter_date` page 1 and 2 each 30 rows, 0 overlap; overlaps 25/30 titles with `last-chapters` page 1 because catalog rows are unique titles while `last-chapters` lists chapter rows (30 raw rows → ~25 deduped titles, 3-title overlap across pages). `last-chapters` count=100 returns 50; `count=31` on catalog → HTTP 400. |
| Browse popular | `GET https://api.remanga.org/api/v2/search/catalog/?page={page}&count={limit}&ordering=-views` (count max 30, default 30) | `ordering=-views` page 1 starts `martial_peak` with 152,319,740 views and is strictly descending; page 1 and 2 each 30 rows, 0 overlap. `ordering=-total_views` → HTTP 400; `/api/v2/titles/` ignores ordering and caps at 20; `/api/v2/titles/top/` is not strictly sorted by views. |
| Search/browse cards | JSON items `json.results[]`; `mangaId` `dir`, `title` `main_name`, `coverUrl` `cover.mid` (`absolute-url`, baseUrl `https://remanga.org/`) | Search rows and catalog rows both carry `dir`, `main_name` and `cover.{low,mid,high}` relative paths. `dir` can include an angle-bracket date prefix such as `<13.10.2026>one_punch_man_`, percent-encoded by the engine for detail/chapters. Covers fetched 200 `image/jpeg`/`image/webp` without a Referer. |
| Series detail | `GET https://api.remanga.org/api/v2/titles/{mangaId}/` (trailing slash required) | No slash → 301. `one_punchman_one` → 200: `dir`, `main_name` "Ванпанчмен", HTML `description`, `cover.mid`, 7 `genres`, `branches[0].id` 375. Angle dir `<13.10.2026>one_punch_man_` percent-encoded → 200, branch 48. `items: "json"`. |
| Detail selectors / map | `mangaId` `dir`, `title` `main_name`, `description` `strip-html`, `coverUrl` `cover.mid` (`absolute-url`), `tags` `genres` sorted by `name` `select: "name"` | v2 detail returned 7 genre chips for `one_punchman_one` and 11 for the angle-bracket dir; tags sorted alphabetically by the selection grammar. |
| Chapter list | Two steps: `GET /api/v2/titles/{mangaId}/` → `branchId` from `${step0.body.branches[0].id}` → `GET /api/v2/titles/chapters/?branch_id={branchId}&page={page}&count={limit}`; items `json.results[]`; map `chapterId` `id`, `title` `chapter`, `index` `index` (`number`), `publishedAt` `upload_date` (`date-iso`) | Response `{next, previous, results}` has no total count; `count` max 50 (100 returns 50). Branch 375 (`one_punchman_one`): page 1..3 = 50+50+16 rows, feed `complete: true`, 116 chapters sorted ascending index 1..116 (chapter "1" id 186550 … chapter "133" id 419977). `name` is empty for most rows, so `title` is the chapter number; engine sorts ascending. Step 0 detail runs once per feed pass (verified 1 request + 3 page requests). |
| Chapter feed budget | page pagination `pageParam: page`, `limitParam: limit`, no `totalPath`; limit default/max 50 | `hasMore` is the page-size rule (`items.length >= limit`). Feed cap is 20 requests / 2,000 rows; `martial_peak` branch 284 has 3,865 chapters so it cannot finish one pass and returns a continuation (`complete: false`). |
| Pages | `GET https://api.remanga.org/api/v2/titles/chapters/{chapterId}/?title_dir={mangaId}`; items `json.pages[][]`; `imageUrl` `link` | Chapter ids are global numeric ids. The `title_dir` query is an ignored echo required because the app passes both `mangaId` and `chapterId` and every declared param must be used in the template; API 200 identical with/without it. `one_punchman_one` chapter 186550 → 16 ordered pages; `ryasnya` 2832647 → 72 ordered images (38 outer arrays, nested 100px slices); first two of 186550 fetched 200 `image/jpeg` (41,717 / 94,681 bytes, no Referer). |
| Image Referer | No `imageReferer` on `pages` and no root `imageReferer` | `img3.reimg2.org` image: 200 `image/webp` with no Referer, `Referer: https://remanga.org/`, `Referer: https://api.remanga.org/`, chapter-page Referer, and no User-Agent. Same path on `img3.reimg.org` → 403 (not used). `remanga.org` covers → 200 without Referer. |
| Paid chapters | Surfaced as chapters; `pages` returns `[]` for `is_paid: true` | `solo-leveling_` branch 8214 has `is_paid: true` on all 38 rows; chapter 211773 returns `pages: []`. Recent paid chapters on `/api/v2/titles/last-chapters/` also return 0 pages. Free chapters (for example `martial_peak` chapter 1 id 26163 → 18 pages) work. No clearance, cookies or bypass is bundled. |

## Porting checklist for the next Remanga-family site

1. Measure the route shapes before copying: the family name does not imply the
   same JSON API. Check search, catalog orderings, detail, branch-based
   chapter list, chapter-image retrieve and pagination semantics
   (`meta.total_items` vs `next`/`previous` with no count).
2. Check the image host classes and the hotlink gate on a real image: no
   Referer, root Referer, API-origin Referer and chapter-page Referer. Prefer
   no `imageReferer` when the CDN answers 200 without one; declare the field
   only when measured needed. Both the pages-operation and document-root
   `imageReferer` fields are supported by the regenerated `scripts/sdk.mjs`.
3. Rename recipe params to the app's provider contract names (`query`, `page`,
   `limit` for search/browse; `mangaId`, `chapterId` for detail/chapters/pages)
   even when the upstream query parameter has another name (`count`), and make
   sure every declared param appears in the URL template.
4. Flatten nested page arrays with repeated `[]` in the items path only after
   confirming inner arrays hold slices rather than alternate variants; samples
   here were 100px trailing slices in document order.
5. Bump the family `revision` in `family.json` on every changed release and
   commit recipe + docs together. Never fork the shared scripts, `index.html`
   or the CI workflow per site.

## Grammar and runtime limits hit

- **Chapter titles have no upstream fallback.** `name` is empty for most
  chapter rows; the v2 map has no fallback, so `title` maps to the chapter
  number (`"133"`), as in the Asura family.
- **Paid chapter pages are empty.** `pages` returns 0 items for paid chapters;
  no payment or clearance is attempted.
- **Nested page slices are flattened.** One logical page may be several slice
  images; `json.pages[][]` returns each image as a page in order (38 → 72 for
  `ryasnya` 2832647).
- **Catalog count cap 30.** `count=31` is HTTP 400; search accepts up to 100,
  chapter list 50, last-chapters 50.
- **No total on chapters or browse catalog.** Page-mode `hasMore` uses the
  page-size rule; an out-of-range page returns 0 rows and stops. Search has
  `meta.total_items` for `totalPath`.
- **Chapter feed caps.** 20 requests / 2,000 raw rows per pass; series with
  3,865 chapters (martial_peak) return a continuation.
- **Response byte cap.** 2 MiB per response; the largest sampled chapter JSON
  was ~13.5 KB, while HTML chapter pages were ~371 KB–1.1 MiB and were not
  used.
- **Extra step per feed pass.** Chapters issue one title-detail request before
  the branch chapter requests; long feeds stay well inside the 20-request cap.
- **Echo query on pages.** `title_dir={mangaId}` is required by the grammar's
  every-param-used rule and ignored by the API; it is stable across the
  measured chapter retrieve.
- **GET-only.** All operations are direct anonymous GETs of the public JSON
  API; no cookies, session state, POST or payment endpoints.
