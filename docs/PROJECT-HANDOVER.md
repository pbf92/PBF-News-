# PROJECT HANDOVER: PIJ (Personal Intelligence Journal / "PBF News")

| | |
|---|---|
| Project | PIJ: Pete's automated morning newspaper (web app + news pipeline) |
| Repository | GitHub `pbf92/PBF-News-` (the trailing dash is part of the name; git clones use lowercase `pbf92/pbf-news-`). **Public repository.** |
| Live app | GitHub Pages: `https://pbf92.github.io/PBF-News-/` (public, no login) |
| Owner | Pete (GitHub user `pbf92`) |
| Document written | 2026-12-21, by Claude (Anthropic), from the build conversation plus a fresh audit of the repo, GitHub Actions history and the scheduled-task configuration on that date |
| Scope | **This project only.** Other PBF applications (ORIB, W2W tracker, Gamma/GEX dashboard, Trading OS, PBF Journal / self-employment app, indicators) are **not** documented here; they are mentioned only where they touch PIJ. |

## How to read this document

- **[V]**: verified on 2026-12-21 against the repo, GitHub's API or the scheduled-task list.
- **[A]**: assumption or recollection from the build conversation that I could not re-verify. Confirm before relying on it.
- **[?]**: unknown. Needs Pete or further investigation.
- **No secrets appear in this document.** Where credentials exist, only their *location* is given.
- **The repository is public**, so this file is public too. Keep it free of personal data and secrets.

---

## 0. Ten-line summary for a new maintainer

1. Every morning a **Claude scheduled task** (cloud, unattended) clones this repo, asks GitHub to fetch fresh headlines, runs five parallel "desk workers", edits the result into one JSON edition, validates it, and pushes it. **[V]**
2. **GitHub Actions** does all the free work: fetching about 75 sources (RSS and Google News), saving article text, publishing the app to Pages and sending push notifications. **[V]**
3. The **app** is a static PWA (vanilla JS, no build step) installed on Pete's iPhone home screen. It reads `data/editions/*.json`. **[V]**
4. **The authoritative data is the git repo itself.** There is no database. Deleting the repo deletes everything, including all editions. **[V]**
5. Schedules (Pacific time): weekday edition 05:20, weekend edition 05:50, weekday midday check 12:07 and after-close check 13:37. **[V]**
6. Editorial rules live in `EDITORIAL.md`. The run procedure lives in `RUNBOOK.md`. The approved sources live in `sources.json`. **These three files are the "brain".** Edit them, not the scheduled-task prompts. **[V]**
7. The scheduled runs must **never open web pages** (WebFetch). Unattended runs would block on per-site approval prompts that Pete can't answer. **[V]**
8. Four **GitHub repository secrets** hold the credentials: push keys and Discord bot access. Their values are not in the repo. **[V]**
9. Cost: about **2–3% of Pete's weekly Claude Pro allowance per weekday edition** (Pete's own reading of Settings → Usage, Nov 2026). **[A]**
10. **Pete's standing rule: no code changes without his explicit go-ahead.** Present the plan or audit first. **[V, user preference]**

---

## 1. PROJECT PURPOSE

### 1.1 Original objectives and requirements
- **Origin:** Pete had a "PIJ Morning Paper" as a ChatGPT scheduled chat. It kept erroring and failing to report, so he moved it to Claude on 2026-11-15. **[V]**
- **Content brief (from his ChatGPT setup, preserved in `EDITORIAL.md`)**: 10 "desks":
  1. Manchester United & Football
  2. Futures & Prop Firms
  3. Trading Technology
  4. Artificial Intelligence
  5. Business & E-commerce
  6. Christianity & Theology
  7. World Affairs & Politics (US/UK/AU, strictly nonpartisan)
  8. Health & Wellness (evidence grading essential)
  9. Gaming & PlayStation
  10. Expand My World

  Overall editorial preference: curated, evidence-led, "what happened, why it matters, what changed, what happens next", with no filler, sensationalism or recycled headlines. **[V]**
- **Requirements Pete stated while it was being built** (Nov 2026). **[V]**:
  - Ready **before he leaves for work at 08:30 PT** and before the NQ market open at 06:30 PT.
  - A desk reports **only when news clears the bar**. "Nothing" is a valid answer.
  - **Balanced politics**: Pete describes himself as right-leaning but explicitly wants balance. Facts come from wires and official data, and perspectives are always paired left/right.
  - Prop-firm watchlist: **Lucid, Topstep, Tradeify, Take Profit Trader (TPT), Apex, MyFundedFutures, FuturesElite, Tradesea**, all equal priority. Other firms appear only for industry-wide changes.
  - Women's health news is welcome on the Health desk.
  - A visually appealing **"Broadsheet" design**, used as a **native-feeling iPhone app** with push notifications.
  - **Midday updates only for genuinely breaking news.** If nothing clears the bar, no update and no push.
  - Light weekend editions.
  - Cost-efficient on a Claude **Pro** plan.
  - A fortnightly review of new sources that Pete approves.

### 1.2 Current capabilities (as of 2026-12-21) [V]
- Daily editions since 2026-11-15: 34 editions (26 weekday, 8 weekend). Missing days: Sat 12-05, Sun 12-06, Sun 12-13 (see §6).
- A full edition has:
  - a desk status strip (story / quiet / failed)
  - "Before the open" (US economic releases in PT) on weekdays
  - "Week ahead" on Sundays
  - 1–3 top stories
  - desk stories with tap-to-expand bullets, sources and paired left/right perspectives
  - "Still watching" (live story threads with a day count)
  - "Expand my world"
  - fortnightly "Source candidates"
- Midday and after-close checks append "updates" to the day's edition and push them.
- The app is a PWA:
  - offline cache, archive drawer, swipe between days
  - automatic dark mode
  - push notifications (iOS web push)
  - auto-refresh when reopened
- Story threads persist across days (`data/threads.json`), so the app can show "Day N · changed".
- Free headline fetching:
  - about 75 sources (RSS, Google News searches, two calendar pages and a Discord channel)
  - de-duplication
  - saved full-text articles, so workers can confirm stories without browsing
- Self-healing publishing and notifications:
  - publish retry
  - daily safety re-publish
  - a push sent only after the app is live
  - a watchdog push if today's edition is missing from the live app

### 1.3 Actively used vs experimental vs abandoned
| Feature | Status |
|---|---|
| Weekday and weekend editions, app, push | **Active** [V] |
| Midday / after-close checks | **Active**, strict bar since 11-18. Most days end "no update" [V] |
| Discord prop-firm feed | **Active** if the secrets are set [A: code path runs; few real posts verified] |
| Full-text article saving (GitHub) | **Active** [V] |
| Fortnightly source candidates | **Partly working**: produced once (2026-11-29, 4 candidates). The 12-13 round was lost because that edition is missing [V] |
| Quick-read card mode | **Mocked only** (design canvas). Not built. Pete hasn't decided [V] |
| X/Twitter feed | **Not built.** Costed (official X API pay-per-use, about $10–30/mo estimated). Pete hasn't decided [V] |
| "Story cards" and "Command desk" designs | **Rejected** in favour of Broadsheet (kept on the design canvas for reference) [V] |
| Cloudflare login in front of the app | **Rejected** (Pete accepted a public site) [V] |
| ChatGPT scheduled chat | **Abandoned** (replaced by this) [V] |

---

## 2. ARCHITECTURE

### 2.1 Directory and file structure [V]
```
PBF-News-/
├── .github/workflows/
│   ├── fetch.yml        # free headline + article fetch (GitHub Actions)
│   ├── pages.yml        # publish app + editions to GitHub Pages (retry + daily safety re-publish)
│   └── notify.yml       # push notifications after publish; 06:25 watchdog
├── .gitignore           # ignores data/work/, __pycache__/
├── README.md            # short overview
├── RUNBOOK.md           # step-by-step procedure the Claude scheduled runs follow (authoritative)
├── EDITORIAL.md         # Pete's editorial rules (authoritative)
├── sources.json         # approved source list + desks (authoritative)
├── prompts/desk_worker.md   # template prompt for the 5 parallel desk workers
├── scripts/
│   ├── fetch.py         # fetch feeds/Google News/Discord, dedupe, save article text, outlet tally
│   ├── prepare.py       # turn inbox into per-group desk briefs (code triage, no model cost)
│   ├── publish.py       # validate edition/update JSON, write editions, index, threads, state, push file
│   ├── notify.py        # send web push; watchdog; test
│   └── candidates.py    # list frequently-seen outlets not yet approved (fortnightly)
├── index.html           # app shell (contains the PUBLIC VAPID key, which is fine to be public)
├── app/app.js, app/style.css   # app logic and Broadsheet styling
├── sw.js                # service worker (offline cache, push display, notification click)
├── manifest.webmanifest # PWA manifest
├── icons/               # app icons (192, 512, apple-touch 180)
├── docs/PROJECT-HANDOVER.md    # this file
└── data/
    ├── editions/YYYY-MM-DD.json  # one edition per day (AUTHORITATIVE CONTENT)
    ├── editions/index.json       # list of editions for the app
    ├── threads.json              # story threads across days
    ├── state.json                # last run timestamps
    ├── push/latest.json          # the notification to send for the latest edition/update
    ├── inbox/rolling.json        # fetched headlines (~72 h rolling window)
    ├── inbox/health.json         # per-source fetch status of the last fetch
    ├── inbox/pages/*.txt         # text of BLS/Fed calendar pages
    ├── articles/<key>.txt        # saved full article text (see Known Issues: never pruned)
    ├── seen.json                 # dedupe memory (14 days)
    ├── outlets.json              # daily outlet tally (30 days) for source candidates
    ├── requests/fetch.txt        # touched by the edition run to trigger a fresh fetch
    └── work/                     # NOT committed (gitignored): per-run scratch (briefs, desk JSON, edition draft)
```
Sizes on 2026-12-21: `data/` is about 96 MB, of which about 14,000 article files are the bulk. The `.git` folder is about 58 MB. Total commits: 381. **[V]**

### 2.2 Languages, frameworks, dependencies [V]
- **Python 3.12** on GitHub Actions:
  - `feedparser==6.0.11`
  - `trafilatura==2.3.1` (article text extraction)
  - `googlenewsdecoder==0.2.2` (turns Google News links into real URLs)
  - `pywebpush==2.5.0` (web push)
  - The rest is standard library.
- **App**: plain HTML/CSS/JS with no framework and no build step. Google Fonts (Source Serif 4, Inter) are loaded from fonts.googleapis.com and cached by the service worker.
- **Claude scheduled runs** use the Claude Code cloud environment:
  - `git`, `python3`
  - the Agent tool (desk workers on the `sonnet` model)
  - WebSearch
  - The `feedparser` pip install is only needed if a script complains.
- **GitHub Actions** used:
  - `actions/checkout@v4`, `actions/setup-python@v5`
  - `actions/configure-pages@v5`, `actions/upload-pages-artifact@v3`, `actions/deploy-pages@v4`

### 2.3 Entry points, build, deployment
| What | Entry point | How it runs |
|---|---|---|
| Headline fetch | `.github/workflows/fetch.yml` → `python scripts/fetch.py` | GitHub cron (UTC) 11:40, 12:40 daily, plus 19:40 and 21:20 Mon–Fri. Also runs on a push that changes `data/requests/fetch.txt`, and on manual dispatch. Commits `data/inbox`, `data/seen.json`, `data/outlets.json`, `data/articles`. [V] |
| Edition / midday | Claude scheduled tasks (see §4) → `RUNBOOK.md` → `scripts/prepare.py`, desk workers, `scripts/publish.py` | Claude cloud session clones the repo, works, commits `data/`, pushes. [V] |
| App publish | `.github/workflows/pages.yml` | Runs on a push that changes `index.html`, `app/**`, `icons/**`, `manifest.webmanifest`, `sw.js`, `data/editions/**` or `data/threads.json`. Also a daily cron at 14:10 UTC and manual dispatch. It builds the `_site/` folder (app + editions + threads only; **not** inbox or articles) and deploys to Pages, retrying once after 90 s. [V] |
| Push | `.github/workflows/notify.yml` → `scripts/notify.py` | Runs after a successful "Publish app" run triggered by a push whose commit changed `data/push/latest.json` → mode `send`. Cron 14:25 UTC → mode `watchdog`. Manual dispatch with mode `send`, `watchdog` or `test`. [V] |
| Build | none | Static site; `pages.yml` copies files only. [V] |
| Local preview | `python3 -m http.server` in a folder laid out like `_site/` | Used during development; not part of operations. [V] |

### 2.4 Startup / shutdown behaviour
- **Nothing runs continuously.** There are no servers or daemons. Every component is a short scheduled job:
  - GitHub Actions jobs take a few minutes; the fetch timeout is 25 min.
  - Claude runs take about 4–14 min each. **[V: last-run durations]**
- The app starts when Pete opens it. On becoming visible it refreshes `data/editions/index.json` and loads the newest edition. Offline, it serves the service-worker cache. **[V]**
- To stop everything:
  - disable the four Claude scheduled tasks;
  - disable the three workflows (GitHub → Actions → each workflow → Disable).

  Nothing else needs shutting down. **[V]**

### 2.5 Integrations with other applications and services [V unless marked]
| Integration | Direction | Purpose |
|---|---|---|
| Claude scheduled tasks (claude.ai / Claude Code cloud) | writes to the repo | Produce editions and midday checks |
| GitHub (repo, Actions, Pages, Secrets) | hosts everything | Storage, compute, hosting, secrets |
| Google News RSS search | read | Most of the source searches (34 queries) |
| Publisher RSS feeds (BBC, Guardian, Fed, BLS, BoE, RBA, PlayStation Blog, etc.) | read | Direct sources |
| BLS schedule page, Fed calendar page | read | "Before the open" times |
| Discord (Pete's private server, channel "#pij-feed"; prop-firm announcement channels are *Followed* into it; a bot application "PIJ" with read access to that server only) | read via Discord REST API | Official prop-firm announcements, plus a Man United fan gossip feed (rumour-grade) |
| Apple Web Push (`web.push.apple.com`) | write | iPhone notifications via VAPID |
| Gmail (Pete's inbox) | receives | GitHub's own failure emails (not part of PIJ logic) |
| claude.ai artifacts | reference only | "PIJ Morning Paper — Mockups" design canvas (4 artboards incl. Quick-read mock) and "PIJ Source List" sheet. **Neither is read by the pipeline.** The sheet is **out of date** vs `sources.json` (see §3) |
| **Other PBF applications** | **none** | PIJ has no data link to ORIB, W2W, Gamma, Trading OS or the PBF Journal. [V: no code references] |

---

## 3. DATA

### 3.1 Authoritative data sources and exact locations [V]
| Data | Location | Authoritative? |
|---|---|---|
| Editions (all published content) | repo `data/editions/YYYY-MM-DD.json` | **Yes**: the only copy besides the Pages deployment |
| Edition list | repo `data/editions/index.json` | Derived (rebuilt by `publish.py` from the edition files) |
| Story threads | repo `data/threads.json` | **Yes** (history of continuing stories) |
| Run state | repo `data/state.json` | Yes (controls each run's look-back window) |
| Approved sources | repo `sources.json` | **Yes.** Supersedes the "PIJ Source List" sheet |
| Editorial rules | repo `EDITORIAL.md` | **Yes** |
| Run procedure | repo `RUNBOOK.md` + `prompts/desk_worker.md` | **Yes** |
| Fetched headlines | repo `data/inbox/rolling.json` (~72 h) | Transient working data |
| Source health | repo `data/inbox/health.json` | Transient (last fetch only) |
| Article text | repo `data/articles/*.txt` | Transient (intended 3-day retention; see bugs) |
| Dedupe memory | repo `data/seen.json` (14 days) | Transient but important: losing it re-surfaces old headlines once |
| Outlet tally | repo `data/outlets.json` (30 days) | Needed for fortnightly source candidates |
| Last push payload | repo `data/push/latest.json` | Transient |
| Credentials | GitHub → repo Settings → Secrets and variables → Actions | **Yes**; values not in the repo |
| Scheduled-task prompts | Claude (claude.ai scheduled tasks list) | Yes. They point at `RUNBOOK.md`; keep them thin |

### 3.2 Databases, spreadsheets, cloud services, local files
- **No database.** All state is JSON and text files in git. **[V]**
- **Spreadsheet:** the "PIJ Source List" Claude Sheets artifact (claude.ai, owned by Pete). It was a **one-off approval tool** and is **not synced**: since 2026-11-16 the repo replaced the per-firm searches with two combined "propwatch" searches, and "techwatch" and topic searches were consolidated. **Treat `sources.json` as the truth.** **[V]**
- **Cloud services:** GitHub, Claude, Google News, Discord, Apple push. **[V]**
- **Local files on Pete's PC: none required.** PIJ never touches the PC. **[V]**

### 3.3 Schemas and field definitions [V: read from current files]

**Edition** `data/editions/YYYY-MM-DD.json`
```
date            "YYYY-MM-DD" (Pacific date)
type            "weekday" | "weekend"
read_minutes    int
note            string (optional) – anything Pete should know about the run
before_open     [ {time, what, detail?, url?} ]   weekday market box (PT times)
week_ahead      [ {when, what, url?} ]            Sundays
top             [ story ] (≤3)                     top stories, removed from their desk lists
desks           [ {id, name, status: story|quiet|failed, note?, stories:[story]} ] — all 10, fixed order:
                united, world, prop, tradetech, ai, business, faith, health, gaming, expand
watching        [ {thread: <thread id>, line} ]    up to 5 live threads with no story today
close_threads   [ thread id ]
expand          story | null
source_candidates [ {outlet, desk, seen, lean, why, verdict} ]   fortnightly Sundays only
updates         [ story + {time} ]                 appended by midday/after-close checks
generated_at    ISO UTC (set by publish.py)
status          {story, quiet, failed} counts (set by publish.py)
test            bool (only on the first 2026-11-15 test edition, later replaced)
```
**story**
```
headline, why, points[], next, confidence (confirmed|official data|reported|claim|rumour),
grade (A|B|C, health only), study (health only), region (US|UK|AU|Global, world only),
perspectives [ {side: R|L, outlet, line, url} ], impact (high|medium|low),
thread {id, name, status: new|changed|no_change, day (stamped by publish.py)},
sources [ {name, url} ]  — at least one real http(s) URL required, desk
```
**Thread** (`data/threads.json` → `threads[]`): `id` (kebab-case, stable key), `name`, `desk`, `started`, `last_changed`, `last_seen`, `status` (active|closed), `last_line`, `day` (days since started).

**State** (`data/state.json`): `last_morning_at`, `last_edition_at`, `last_midday_at` (ISO UTC), `last_date`.

**Inbox item** (`data/inbox/rolling.json` → `items[]`):
- `key`, `desk`, `source_id`, `source`, `tier`, `side`
- `status` (Keep|Unsure), `paywall`
- `first_seen`, `title`, `link`, `outlet`, `published`, `summary`
- `via` (feed|gn|discord)
- `resolved_url`, `article` (repo path of the saved text), `article_tried`

**health.json**: `updated`, `new_this_run`, `failed_sources[]`, `sources[] {id, desk, ok, fetched, new, errors[]}`.

**outlets.json**: `days{date:{outlet:{n, desks{desk:n}, sample}}}`, last 30 days.

**push/latest.json**: `created`, `messages[] {title, body, url, tag}`.

**sources.json**:
- `desks{id:{name, short}}`
- `sources[] {id, desk, name, tier 1|2|3, lean, side?, status?, paywall?, feeds[], gn[], pages[], max?}`
- `watch_topics[] {desk, gn[]}`

### 3.4 Unique identifiers and duplicate prevention [V]
- **Edition:** the date (one file per Pacific date). Re-publishing the same date overwrites it, which is intentional; this is how the 11-15 test edition was replaced.
- **Headline:** `key` = sha1 of the normalised title (lowercase, alphanumerics only), first 16 hex characters. Discord posts use `discord-<message id>`. A headline is "new" only if its key is not in `seen.json` (14-day memory). Consequence: the **same title from two outlets is kept only once** (the first outlet fetched wins).
- **Thread:** `id` is chosen by the model (kebab-case). Workers are told to reuse a live thread's id. **There is no hard dedupe** of near-identical thread ids (see §6).
- **Article file:** `data/articles/<headline key>.txt`.
- **Push:** the iOS notification `tag` (`pij-<date>`, `pij-u-<stamp>-<i>`) replaces a same-tag notification on the phone.

### 3.5 Historical coverage and known gaps [V]
- Editions run from **2026-11-15 to today**. Missing: **2026-12-05 (Sat), 2026-12-06 (Sun), 2026-12-13 (Sun)**. There were no fetch-request commits on those days, so the weekend run either didn't start or died before step 1. **Cause unknown** [?].
- 2026-11-15 is a test edition: replaced by a real run the same day, but still built before the fetcher existed.
- 2026-11-16 is weak: Google News throttled 44 of 78 sources. This was fixed that day.
- Before 2026-11-16 there are no saved articles. Before 2026-11-22 there is no outlet tally.
- Fetch workflow: 4 failures in 100 runs since 11-23 (exit code 134, an abort). The edition then uses the previous inbox.

### 3.6 Backup, restoration, export
- **The only backup is git history on GitHub.** There is no second copy. Claude cloud sessions are temporary. **[V]**
- **Recommended before any migration:** `git clone --mirror https://github.com/pbf92/pbf-news-` to two places (e.g. Pete's PC and a cloud drive). Also download the repository ZIP from GitHub. **[recommendation]**
- **Restore:** push the mirror to a new repo. Then:
  - re-create the 4 secrets (the VAPID key and subscription must match, see §5.6);
  - enable Pages (Source = GitHub Actions);
  - point the Claude scheduled-task prompts at the new repo name.
- **Export of content:** `data/editions/*.json` is the whole archive, as self-describing JSON.

### 3.7 Data in unexpected places [V unless marked]
| Location | What | Notes |
|---|---|---|
| GitHub Secrets | `VAPID_PRIVATE_KEY`, `PUSH_SUBSCRIPTIONS`, `DISCORD_BOT_TOKEN`, `DISCORD_CHANNELS` | Write-only in GitHub's UI; cannot be read back |
| Pete's iPhone (PIJ home-screen app) | Service-worker cache (app shell + recent edition JSON), `localStorage` key `pij:last`, and the **push subscription** (Apple endpoint) | Deleting the home-screen app or clearing Safari data drops the subscription. The app must then be re-subscribed and `PUSH_SUBSCRIPTIONS` updated |
| Discord | Pete's private server channel "#pij-feed" with Followed announcement channels; the bot application "PIJ" in the Discord Developer Portal | Configuration lives only in Discord |
| Claude | 4 scheduled tasks (prompts, schedules, approval mode); the design canvas and Source List sheet artifacts | See §4 |
| Claude conversation history | **The VAPID private key and the push-subscription JSON were pasted into the build chat on 2026-11-15** | **Recommend rotating both** (§6.6) |
| Claude memory (claude.ai) | A memory note about this project | Not used by the pipeline |

### 3.8 What would be lost if the app or repo were deleted [V]
- **Deleting the repo:**
  - every edition, story thread, the source list, the editorial rules, the runbook and the scripts;
  - the GitHub secrets;
  - the Pages site.

  The iPhone app would keep showing its cached last edition and then stop updating. The Claude scheduled tasks would fail at the clone step every run.
- **Deleting only the Pages site:** recoverable by re-running "Publish app". No data loss.
- **Deleting the iPhone app:** only the push subscription is lost. Re-add to the home screen, turn notifications on, and update the secret.
- **Deleting the Discord bot or server:** the prop desk falls back to websites and searches. No data loss.

---

## 4. AUTOMATION

### 4.1 Claude scheduled tasks [V: list on 2026-12-21]
All run in the Claude cloud, with approval mode **auto** and **no Claude notifications** (the app pushes instead). None needs Pete's computer. Model: claude-opus-5-5 for the editor; desk workers are launched with `model: "sonnet"`.

| Name | ID | Schedule (America/Los_Angeles) | Job |
|---|---|---|---|
| PIJ weekday edition | `trig_018FKrHbL6Fo6X1yvF1DCGDX` | 05:20 Mon–Fri | RUNBOOK "Morning and weekend editions", type weekday |
| PIJ weekend edition | `trig_01SRQQYwmuh8aZVdfqK8vHxK` | 05:50 Sat–Sun | Same procedure, type weekend; Sunday adds the week ahead and (even ISO weeks) source candidates |
| PIJ midday check | `trig_01BmDLm7eYzgCrskgzB3sFaj` | 12:07 Mon–Fri | RUNBOOK "Midday check" |
| PIJ after-close check | `trig_01FMiYKub83M7L2FZ32qga7U` | 13:37 Mon–Fri | Same as midday |

Each prompt only sets up the clone and git identity, says "never use WebFetch", and points to `RUNBOOK.md`. **Change behaviour in `RUNBOOK.md`/`EDITORIAL.md`, not in the prompts.** The prompts carry an `add_repo` step for push access to `pbf92/PBF-News-`.

### 4.2 GitHub Actions [V]
| Workflow | Trigger (UTC) | Does |
|---|---|---|
| Fetch headlines (`fetch.yml`) | cron 11:40, 12:40 daily; 19:40 and 21:20 Mon–Fri; push to `data/requests/fetch.txt`; manual | `fetch.py`, then commits inbox/seen/outlets/articles (3 rebase+push retries) |
| Publish app (`pages.yml`) | push to app/edition paths; cron 14:10 daily; manual | Builds `_site`, deploys to Pages, retries once |
| Push notifications (`notify.yml`) | after a successful push-triggered "Publish app" run; cron 14:25 daily; manual | `notify.py send` (only if the published commit changed `data/push/latest.json`), `watchdog`, or `test` |

The 14:10/14:25 UTC crons fire at 06:10/06:25 PST and 07:10/07:25 PDT. GitHub cron times are often delayed by 5–30 minutes. **[V: observed]**

### 4.3 Order of execution, morning [V]
1. ~04:40 PST: GitHub cron fetch (head start).
2. 05:20: the Claude run starts. It clones, writes a timestamp to `data/requests/fetch.txt` and pushes, which triggers a fresh fetch. It then polls `data/inbox/health.json → updated` for up to 12 minutes. If the fetch is late, it carries on and notes it.
3. `prepare.py morning` builds 5 group briefs in `data/work/briefs/`:
   - g1 united+gaming
   - g2 world+markets
   - g3 prop+tradetech
   - g4 ai+business
   - g5 faith+health+expand
4. 5 desk workers run in parallel and write `data/work/desks/<group>.json`. A failed group is relaunched once; if it fails again, its desks are marked "failed".
5. The editor (top model) writes `data/work/edition.json`, then runs `publish.py morning`, which validates the edition and writes the edition, index, threads, state and push file. It fixes errors until `PUBLISHED_OK`.
6. Commit `data` and push.
7. That push triggers "Publish app". Its success triggers "Push notifications" (send).
8. 06:10: safety re-publish. 06:25: watchdog (pushes "PIJ is late" if the live app lacks today's edition).

Typical finish: about 05:28–05:35 (run durations 7–14 min). **[V]**

**Midday/after-close:**
- Request a fetch and poll for up to 3 minutes.
- Run `prepare.py midday`, which keeps only tier-1 headlines and headlines touching live threads since the last edition.
- If there are no candidates, write `{"updates": []}` and publish it, which records state only (no push).
- Otherwise one worker returns 0–2 stories. The editor applies the strict "midday bar" and publishes the update, which goes through the same publish → push chain.

### 4.4 Failure detection, recovery, notification [V]
| Failure | Detection | Recovery |
|---|---|---|
| Google News throttling | `health.json` errors | Sequential requests with a 1.5 s gap; backoff of 8/25/60 s on 429/503; if more than 25% of sources fail, wait 120 s and retry the failed sources once |
| Fetch job crash / late | Edition run polls `health.json` | Uses the previous inbox; the editor notes it in `note` |
| Desk worker failure | Missing or invalid desk JSON | One relaunch, then the desk is marked `failed` with a note |
| Malformed edition | `publish.py` validation | The run fixes and re-runs until `PUBLISHED_OK` |
| Pages deploy glitch (happened 11-21, 11-22) | `pages.yml` | Automatic retry after 90 s; daily 14:10 UTC re-publish |
| Edition missing in the live app | `notify.py watchdog` at 14:25 UTC | iPhone push "PIJ is late", saying whether the paper was written but not published, or not written |
| Run failed before writing | Run's final message begins `PIJ FAILED:` | Visible only in the Claude scheduled-task run history (Claude notifications are off). The watchdog push is the practical alert |
| Expired push subscription | `notify.py` logs 404/410 | Pete re-enables notifications in the app and updates `PUSH_SUBSCRIPTIONS` |
| GitHub workflow failure emails | GitHub → Pete's email | Pete may have disabled these [?] |

### 4.5 Dependencies on other projects [V]
None. PIJ is fully independent of the PC and the trading stack. It shares the Claude Pro weekly usage allowance with every other Claude scheduled task Pete runs (e.g. ORIB daily review). That shared allowance is the main cross-project coupling.

---

## 5. BUSINESS LOGIC (rules and settings with rationale)

### 5.1 Editorial (`EDITORIAL.md`) [V]
- **Desk status:** every desk is exactly one of `story`, `quiet` (checked, nothing worth reporting) or `failed` (could not check), so that silence is trustworthy. A desk must do a "quiet check" on its main live thread before saying quiet.
- **Source tiers:** Tier 1 = facts (wires, official data, primary sources); Tier 2 = context; Tier 3 = perspective (always paired left and right, always labelled).
- **Political claims** need a Tier 1 source or two independent outlets from different sides; otherwise `reported`. Strictly nonpartisan.
- **Tip-off sources** (`status: Unsure`, aggregators, the Man United gossip Discord feed) can **never be a story's only source**. `publish.py` rejects stories whose every source name contains "aggregator", "unconfirmed" or "tip-off".
- **Prop desk:** the 8-firm watchlist, all equal priority. Rule changes must come from the firm itself (site, help centre or official Discord announcement, which counts as Tier 1). Lucid and TPT have no followable Discord channel, so check their sites. Promotions only if unusually large.
- **Health:** every item graded **A** (large RCTs/meta-analyses), **B** (single RCT or strong cohort) or **C** (small, observational, animal, preprint), with study type, population and limitation. Women's health is included.
- **Never invent** a figure, date, quote or URL.
- British spelling is fine.

### 5.2 Run rules (`RUNBOOK.md`) [V]
- **Never WebFetch** (unattended runs would block on site-approval prompts). Articles are read from `data/articles` and everything else via WebSearch.
- **Top stories:** 1–3 by impact. A story in `top` is removed from its desk. All 10 desks are listed in fixed order.
- **read_minutes** is about 1 per 3 stories, minimum 2.
- **Weekend:** light edition, about 2 minutes of reading. Sunday adds the week ahead.
- **Source candidates:** Sundays in **even ISO weeks**:
  - run `candidates.py` (last 14 days; outlet seen at least 4 times on at least 3 days; not approved; not generic platforms);
  - pick up to 5;
  - at most 3 searches to check reputation and bias;
  - Pete approves by telling Claude, and the outlet is then added to `sources.json`.
- **Midday bar** (since 2026-11-18, at Pete's request after too many updates): a push only for news that **cannot wait for tomorrow's paper**:
  - market-moving now (Fed or data surprise, big earnings shock, geopolitical shock moving Nasdaq futures);
  - an official prop-firm rule change at a watchlist firm;
  - major confirmed United news (manager, completed signing, serious injury to a key player);
  - a major breaking world event.

  At most 2 updates per check. If today already has 2 or more updates, a further one only for something truly major.

### 5.3 Worker limits (`prompts/desk_worker.md`) [V]
- At most **4 WebSearch calls per group** (morning). Midday: 2.
- Read saved article files with the Read tool and cite `resolved_url`, not Google News links.
- Thread reuse: keep the existing id. New threads get a short kebab-case id.

### 5.4 Code constants [V]
| Setting | Value | Where | Why |
|---|---|---|---|
| Headline window | 72 h | fetch.py `WINDOW_HOURS` | Covers weekends |
| Rolling inbox retention | 72 h | `ROLLING_HOURS` | Same |
| Dedupe memory | 14 days | `SEEN_DAYS` | Stops recycled headlines |
| Per-source cap | 15 new items (arXiv/Nature 10, propwatch 40, Discord 40) | `DEFAULT_MAX`, `max` | Volume control |
| Google News gap / backoff | 1.5 s / 8, 25, 60 s | `GN_GAP`, `GN_BACKOFF` | Google throttled bursts on 11-16 |
| Failure guard | >25% sources failed → wait 120 s and retry | fetch.py main | Same incident |
| Article saving | 15 per desk, 140 total, 420 s budget (decode ≤ half) | `ARTICLE_*` | Replaces WebFetch; keeps the fetch time bounded |
| Article retention | 3 days (by file mtime; **broken**, see §6) | `enrich_articles` | Repo size |
| Brief caps | world 90, markets 25, others 45 headlines | prepare.py | Token cost |
| Morning look-back | since the last morning run, at least 20 h; default 30 h (60 h Mon/Sat/Sun) | prepare.py | Weekends |
| Midday look-back | since the last edition, default 8 h; tier 1 or live-thread words only | prepare.py | Strict midday |
| Thread auto-close | 10 days without change | publish.py | Keeps "watching" relevant |
| Headline max length | 140 chars (rules say ≤100) | publish.py | Validation |
| Push TTL | 6 h | notify.py | Old news is not delivered late |
| Combined searches | 34 Google News queries (e.g. all 8 prop firms in 2 queries) | sources.json | Throttling, cost |

### 5.5 Cost model [A: Pete's own Settings → Usage readings]
- Weekday edition: about 10% of the 5-hour window and about 2–3% of the weekly Pro allowance.
- Projected full week (5 weekday, 2 weekend, 10 checks): about 15–18% of the weekly allowance.
- GitHub Actions, Pages and push are free (public repo).
- Levers if the cost needs cutting: fewer midday checks; research only desks with new headlines; an earlier run time.

### 5.6 Push notification mechanics [V]
- VAPID key pair: the **public** key is embedded in `index.html` (`window.PIJ_VAPID`); the **private** key is the `VAPID_PRIVATE_KEY` secret. **They must match.** Rotating one means rotating both, re-subscribing the phone and updating `PUSH_SUBSCRIPTIONS`.
- `PUSH_SUBSCRIPTIONS` holds one subscription JSON object, or a JSON list of them for several devices.
- iOS only delivers web push to a PWA added to the home screen (Safari → Share → Add to Home Screen) with notifications allowed in the app (☰ → Turn on notifications).
- Morning push: title `PIJ · Ddd D Mon`, body = top 3 headlines as bullets.
- Update push: one notification per story.
- Watchdog push: "PIJ is late".

### 5.7 Discord feed [V code / A configuration]
- Secrets:
  - `DISCORD_BOT_TOKEN`
  - `DISCORD_CHANNELS` (format `<channel id>:<desk>[,<channel id>:<desk>]`, currently one channel mapped to `prop` [A])
- Only message types 0 (normal) and 19 (reply) are read. "X followed Y" system posts (type 12) are skipped.
- Posts are routed by poster name:
  - "muppetiers" or "gossip" → United desk, tier 3, Unsure;
  - Manchester United names → United, tier 1;
  - TradingView/Quantower → tradetech;
  - otherwise the channel's desk (prop), tier 1.
- Followed channels as reported by Pete on 2026-11-15: Topstep, Tradeify, Apex, MyFundedFutures, FuturesElite, Tradesea (announcements/promotions) and "The United Muppetiers #latest-gossip". **Lucid and TPT have no Follow button.** [A]

---

## 6. KNOWN ISSUES

### 6.1 Bugs and technical debt [V]
1. **Article pruning never works.** `enrich_articles` deletes files older than 3 days by *file modification time*, but every fresh checkout gives files the current time, so nothing is ever deleted. About 14,000 files and ~90 MB since 11-16, growing about 2–3 MB/day. GitHub warns at 1 GB repo size, so this is roughly a year away.
   - Fix idea: prune by the `first_seen` date in `rolling.json`, or by git commit date.
   - Pages is unaffected, because articles aren't published.
2. **Threads are never pruned.** 303 threads (114 active) in `threads.json`, growing. It is harmless for now but slowly increases the token cost of briefs.
3. **Fetch job occasional crash** (exit code 134, abort): 4 of about 100 runs since 11-23 (e.g. 12-04, 12-16). Likely a native crash in article extraction under threads [A]. The editions still published using the previous inbox.
4. **Missing weekend editions** 12-05, 12-06, 12-13: no trace in the repo. The scheduled-task run history in Claude may show why [?]. Possible causes: Claude service or usage limits, or a session failure before step 1 [A]. This also lost the 12-13 source-candidates round.
5. **PPC Land feed** fails persistently. It's an "Unsure" source and harmless.
6. **The `prepare.py` cap** can cut lower-tier context on very busy days (world 90). This is by design but worth knowing.
7. **Google News links** that can't be decoded leave stories as `reported` (paywalled or blocked sites too). This is an accepted trade-off.
8. **Headline length:** the validation limit (140) is looser than the editorial rule (≤100).
9. **The Source List sheet is stale** relative to `sources.json`.

### 6.2 Previous failures and lessons [V]
| Date | Failure | Lesson / fix |
|---|---|---|
| 11-15 | First test: nearly every desk "quiet" (web search returned stale pages) | Never trust "quiet" from search alone. Built the GitHub fetcher, approved source lists and quiet checks |
| 11-15 | Discord "followed" system posts read as news | Filter message types |
| 11-16 | 44 of 78 sources failed (Google News 503 throttling from 12 parallel requests) | Sequential, polite Google requests; combined queries (80 → 34); failure guard |
| 11-16 | Google News decoder returned `success` rather than `status` | Accept both flags |
| 11-18 | Pete kept getting "permission to access websites" prompts he couldn't answer | **Scheduled runs never WebFetch**; read saved article text instead |
| 11-18 | Too many midday pushes (3/day) | Strict midday bar |
| 11-21/22 | Pages deploy failed (GitHub artifact glitch); push arrived but the app couldn't show the edition | Deploy retry; push only after a successful publish; daily re-publish; watchdog checks the live app |
| 11-15 | Topstep search matched sports "top step" | Query refined |

### 6.3 Fragile dependencies [V]
- **Google News RSS** (unofficial, rate-limited; its link format can change and break `googlenewsdecoder`).
- **`googlenewsdecoder`** (small third-party package).
- **GitHub Pages and Actions** availability.
- **Apple web push** (subscription can expire; iOS-PWA specific).
- **Claude scheduled tasks and the Pro usage allowance**, shared with Pete's other automations.
- **Publisher feed URLs** (they change without notice; check `health.json`).
- **Discord follow channels** (firms can change channels).

### 6.4 Incomplete / outstanding development [V]
- Quick-read mode: mocked, not built. Awaiting Pete.
- X/Twitter feed: costed, not built. Awaiting Pete; it could double as his separate "X digest" project.
- Fortnightly source candidates: only one round has run. The next due is Sun 2026-12-27 (ISO week 52).
- Article-pruning fix and thread pruning (above).

### 6.5 Workarounds in place [V]
- The edition run triggers its own fetch by committing `data/requests/fetch.txt`, because GitHub cron can be late.
- The midday "no update" path still publishes `update.json` to record `last_midday_at`.

### 6.6 Security notes [V]
- The repository and site are **public by Pete's choice**. Anyone with the URL can read editions, `sources.json`, `EDITORIAL.md` (which mentions his political lean) and this file.
- **Rotation recommended:** the VAPID private key and the push-subscription JSON appeared in the 2026-11-15 build conversation. To rotate:
  1. generate a new VAPID pair;
  2. update `index.html` and the `VAPID_PRIVATE_KEY` secret together;
  3. re-subscribe in the app;
  4. update `PUSH_SUBSCRIPTIONS`.
- The Discord bot token was never shown in chat [A].
- No credentials are stored in the repo. [V: searched the files listed above; secrets are only referenced as `${{ secrets.* }}`]

---

## 7. INTEGRATION (into the PBF Control Centre)

### 7.1 Recommended approach
- **Keep PIJ as an independent pipeline and treat the Control Centre as a reader.** The cleanest integration point is the published JSON:
  - `https://pbf92.github.io/PBF-News-/data/editions/index.json`
  - `…/data/editions/<date>.json`
  - `…/data/threads.json`

  It is read-only, already public, versioned in git, and needs no changes to PIJ.
- A Control Centre panel can show today's top stories, desk status, "Before the open" (useful next to trading tools) and push history, simply by fetching those files.
- Do **not** move PIJ's data into a shared database yet. If that's wanted later, mirror the edition JSON into it (one-way), with git remaining the source of truth until reconciliation tests pass.

### 7.2 Components that should stay independent
- The GitHub Actions fetcher (free compute, and Google throttling has been tuned there).
- The Claude scheduled editions (unattended, no PC dependency). **Do not make PIJ depend on Pete's PC being awake**; the trading automations already compete for that.
- The push pipeline (VAPID keys and subscription are tied to this repo's secrets and the PWA's origin `pbf92.github.io/PBF-News-/`). **Changing the app's URL breaks the existing iPhone install and its push subscription.**

### 7.3 Reusable functionality
- `fetch.py`: polite Google News client, RSS/Discord ingestion, article extraction and decoding. Reusable for an X-digest or trading-news feed.
- `publish.py` validation pattern (schema checks before anything goes live).
- `notify.py` plus `sw.js` push handling (reusable for Control Centre alerts, if the Control Centre is a PWA on the same or a new origin with its own keys).
- `prepare.py`: cheap code triage before any model cost.
- Broadsheet CSS and design (Source Serif 4 + Inter, cream/ink/red palette, dark mode).

### 7.4 Migration risks
1. **Data loss by deletion or rename:** renaming or transferring the repo changes the Pages URL, which breaks the iPhone app, the push subscription, the watchdog URL in `notify.py`, the app URL in `RUNBOOK.md` and the clone URLs in all four scheduled-task prompts.
2. **Dual writers:** Claude runs push to `main` four times a day, and GitHub Actions pushes the fetch data several more times. Any other agent committing to `main` must `pull --rebase` first and must never rewrite history (force-push), or editions can be lost.
3. **Workflow path triggers:** touching `index.html`, `app/**`, `sw.js` or `data/editions/**` publishes the app immediately. Touching `data/push/latest.json` sends a push to Pete's phone.
4. **Secrets can't be copied** out of GitHub. A move to a new repo means re-creating them, which needs Pete for the Discord token and a phone re-subscription.
5. **Usage budget:** adding Control Centre automations on the same Claude Pro plan competes with PIJ's 15–18% weekly share.
6. **Repo size growth** (article pruning bug).

### 7.5 Verification and reconciliation tests (before and after any change)
1. **Inventory:** `git clone --mirror` and record `git rev-list --count --all` (381 on 2026-12-21) and the list of `data/editions/*.json` (34 files plus index).
2. **Edition integrity:** for every edition file, `python3 -c "json.load(...)"` passes, and `index.json` dates equal the file names. Re-run `publish.py`'s `validate()` against each edition (read-only) and expect no errors, except the 11-15 test edition, which has empty top stories.
3. **Live parity:** `index.json` on the Pages URL has the same `latest` as the repo.
4. **Thread reconciliation:** every `watching[].thread` and `story.thread.id` in the last 7 editions exists in `threads.json`.
5. **Fetch health:** run "Fetch headlines" manually and check `health.json` → `failed_sources` (expected: only `ppcland`) and the log line `articles: … full texts saved`.
6. **Push:** run "Push notifications" with mode `test`. Pete confirms receipt.
7. **Watchdog:** run it with mode `watchdog`. Expect "app is serving today's edition".
8. **End-to-end:** fire the weekday scheduled task manually (this costs about 2–3% of the weekly allowance). The edition should land, the app update and one push arrive.
9. **Cost check:** Pete compares Settings → Usage before and after.

---

## 8. PROJECT HISTORY

### 8.1 Key decisions and rationale [V]
| Date | Decision | Why |
|---|---|---|
| 11-15 | Move from ChatGPT to Claude scheduled tasks | ChatGPT runs kept failing |
| 11-15 | Desk statuses story/quiet/failed; report only what clears the bar | Silence must be trustworthy; no filler |
| 11-15 | Parallel desk workers on a cheaper model, top model edits | Cost and failure isolation (one desk failing doesn't sink the paper) |
| 11-15 | Story threads with day counts | Stop re-explaining ongoing stories |
| 11-15 | Broadsheet design; GitHub-hosted PWA instead of a Claude artifact page | Pete wanted a native-feeling iPhone app he owns |
| 11-15 | Public GitHub Pages without Cloudflare login | Pete: privacy not needed |
| 11-15 | Tiered, balance-by-structure source list approved by Pete (sheet) | Pete wants unbiased news despite his own lean |
| 11-15 | Prop watchlist expanded to 8 firms, all equal | Pete |
| 11-15 | Discord feed via *Followed* channels into Pete's own server + bot reading only his server | ToS-compliant; firms announce on Discord before help pages |
| 11-15 | App's own push replaces Claude notifications | No double buzz |
| 11-16 | GitHub does the fetching and article reading; fewer, combined Google searches | Free, avoids throttling, more confirmed stories, lower Claude cost |
| 11-18 | Ban WebFetch in scheduled runs | Approval prompts Pete couldn't answer |
| 11-18 | Strict midday bar | Too many interruptions at work |
| 11-15 (fortnightly from 11-29) | Source candidates every 2 weeks ("bi-weekly" interpreted as fortnightly) | Pete wants to approve sources himself |
| 11-23 | Push only after the app is live; retries; watchdog on the live app | Weekend Pages glitch |

### 8.2 User preferences established [V]
- **No code changes without Pete's explicit go-ahead.** Present plans and audits for sign-off first. (This is his standing preference across all projects.)
- Direct, non-agreeable communication: point out when he's wrong; no sugar-coating.
- Mobile-first: he reads on an iPhone, often at work. He needs short, numbered, plain-English steps.
- He prefers doing manual setup himself when Claude can't automate it (GitHub secrets, Discord), with very clear step lists.
- Balanced politics, evidence grading, no hype.
- Cost-aware (Claude Pro).

### 8.3 Rejected approaches [V]
- A Claude-hosted artifact page as the paper. Rejected for his own GitHub PWA.
- The "Story cards" and "Command desk" designs. Rejected for Broadsheet (cards kept as the possible "Quick read" mode).
- Cloudflare Pages + Access login: not needed.
- An App Store native app: cost and review process for no gain.
- Telegram/Discord bot delivery: not reachable from the runs; more moving parts.
- Email delivery of the full paper: needs a sending service the runs can't reach.
- Hourly updates: against the anti-doomscrolling goal.
- twitterapi.io for X: cheapest, but unofficial (not affiliated with X Corp). The official X API is recommended if the X feed goes ahead.
- Scraping Discord servers or logging in as Pete: ToS risk.

### 8.4 Future plans / ideas [V: discussed, not built]
- Quick-read card mode (one story per screen, about 90 seconds).
- X feed via the official API (top ~15 accounts, ~$10–20/mo), shared with the X-digest project.
- Fix article pruning; prune old closed threads.
- Possibly "research only desks with new headlines" to cut cost.

---

## 9. CROSS-AI CONTINUITY

### 9.1 Safe-operation checklist for any AI agent
1. **Read first:** `RUNBOOK.md`, `EDITORIAL.md`, `sources.json`, `prompts/desk_worker.md`, then this file.
2. **Never** force-push, rewrite history, or delete `data/editions/*`, `data/threads.json`, `data/state.json` or `data/seen.json`.
3. Before committing: `git pull --rebase`. Expect concurrent commits from "PIJ editor" (Claude runs) and "pij-fetcher" (Actions).
4. **Know which commits trigger effects:**
   - app or edition files → a live publish;
   - `data/push/latest.json` → **a notification on Pete's phone**;
   - `data/requests/fetch.txt` → a fetch run.
5. Never add WebFetch or browsing steps to the scheduled runs.
6. Never put secrets in the repo (it is public). Reference them as `${{ secrets.NAME }}`.
7. Don't change the Pages URL or repo name without a migration plan (§7.4).
8. Behaviour changes go in `RUNBOOK.md`/`EDITORIAL.md`. Keep the scheduled-task prompts thin.
9. Validate locally with `publish.py` on a copy before letting it touch `data/`.
10. Get Pete's explicit go-ahead before any code change.

### 9.2 How to test without side effects
- Run `scripts/*.py` in a **copy** of the repo with `get`/`discord_get` monkey-patched (no network), as was done during development.
- Preview the app with `python3 -m http.server` from a copy of `_site`.
- Use manual workflow dispatch with mode `watchdog` (no push if healthy). Mode `test` *does* push to Pete's phone.

### 9.3 Assumptions to confirm with Pete
1. Should PIJ be **inside** the Control Centre, or linked as an independent app (recommended)?
2. Is the documentation directory `docs/` in this repo the right home for this file? (The repo had no docs folder before; this file created it.)
3. Is the repo still meant to stay **public**?
4. Are the current Discord followed channels and the `DISCORD_CHANNELS` mapping still as listed in §5.7?
5. Has Pete turned off GitHub's failure emails?
6. Why did the 12-05, 12-06 and 12-13 weekend editions not run? (Check the scheduled-task run history in Claude.)
7. Decisions pending: X feed (yes/no, budget), Quick-read mode (yes/no).
8. Rotate the VAPID key and push subscription now that they've appeared in a chat transcript?
9. Is the "PIJ Source List" sheet to be retired, or re-synced from `sources.json`?
10. Is the weekly cost still about 15–18% of the Pro allowance (Settings → Usage)?
11. Which other agents (e.g. OpenAI Codex) will have push access to this repo, and should they be restricted to branches and pull requests rather than `main`?

### 9.4 What I could not verify
- Contents of the GitHub secrets (by design), and whether `DISCORD_CHANNELS` lists more than one channel.
- Whether Discord posts from every followed firm actually arrive (few real posts observed during the build).
- Run histories of the Claude scheduled tasks before their last run (only the last run is visible via the API used).
- Pete's current Claude usage figures.
- Whether GitHub email notifications are still on.
