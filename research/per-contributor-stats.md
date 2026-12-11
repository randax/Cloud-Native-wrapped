# What per-Contributor 2026 stats can public data give us?

Research for [#3](https://github.com/randax/Cloud-Native-wrapped/issues/3) (map: [#1](https://github.com/randax/Cloud-Native-wrapped/issues/1)). Researched 2026-12-11.

The numbers below come from live probes run that day against real public data with a classic user token (`gh`). The probe logins were `liggitt`, a Kubernetes API reviewer with medium-heavy activity, and `dims`, a very heavy cross-repo contributor. Each claim cites the doc, source file or probe that backs it.

## TL;DR / recommendation

**Use the GitHub GraphQL API as the only live source.** Make about 3 to 4 GraphQL calls per **Recap**, run in parallel, at 1 point each. Filter locally against a curated list of CNCF orgs and repos. GraphQL `search` covers the two stats `contributionsCollection` cannot give.

**Do not use GH Archive or BigQuery for 2026.** The archive has collapsed to roughly 2% of public events since 2026-10-27.

**DevStats is optional, for a "rank" card only.** It is fast for its precomputed "Last year" window, but it is a single community server with no documented SLA.

| Source | Verdict for an end-Dec launch |
|---|---|
| GraphQL `contributionsCollection` | **Primary.** Exact counts, 1 point per query, about 2–4 s. One query with 100 repos per list covers almost everyone. The 100-repo cap is per list and per time window; split the year into monthly windows to get around it. |
| GraphQL `search` (REST search as fallback) | **Secondary.** Use it for the first-ever CNCF PR or issue, and for the count of issues and PRs commented on in 2026. In GraphQL it costs 1 point and does not use the 30/min REST search bucket. |
| CNCF DevStats API | **Optional garnish.** Use it for a "#N of all CNCF contributors" rank on the rolling "Last year" window. Custom 2026 ranges time out. |
| GH Archive / BigQuery | **Rejected.** The 2026 data is badly incomplete (see below), and BigQuery adds cost and seconds of latency. |

## 1. GitHub GraphQL `contributionsCollection`

### What it gives (verified)

`user(login){ contributionsCollection(from, to, organizationID?) }` returns the following, according to the schema introspection field descriptions (see the [ContributionsCollection reference](https://docs.github.com/en/graphql/reference/objects#contributionscollection)):

- **Totals:** `totalCommitContributions`, `totalPullRequestContributions` (PRs *opened*), `totalPullRequestReviewContributions`, `totalIssueContributions` (issues *opened*), and `totalRepositoriesWithContributed{Commits,PullRequests,PullRequestReviews,Issues}`.
- **Per-repo breakdown:** `{commit,pullRequest,pullRequestReview,issue}ContributionsByRepository(maxRepositories:)`. The default is 25. **The maximum is 100**; asking for 150 fails with `ARGUMENT_LIMIT: "Only up to 100 repositories is supported."` (probe).
- **Event lists:** `pullRequestContributions`, `pullRequestReviewContributions` and `issueContributions` are paginated at 100 per page. Each node carries `occurredAt` (an exact UTC timestamp) plus the PR, review or issue object (`merged`, `mergedAt`, `additions`, `deletions`, `repository`, …).
  - Review contributions return "the most recently submitted review for each PR reviewed by the user" (schema). So the review stat means reviewed PRs, not individual review submissions.
- **Commits per repo:** commit contributions are **day-bucketed**. Each node is `{occurredAt: "2026-11-09T08:00:00Z", commitCount: 1}`, i.e. midnight US-Pacific (probe). So commits support busiest-day or busiest-month stats, but **not time of day**.
- **Calendar:** `contributionCalendar` gives daily counts, but for *all* of GitHub, not just CNCF.
- **Fun extras:** `popularPullRequestContribution` (the most-commented PR in the window) and `restrictedContributionsCount` (private work, only shown if the user opted in; ignore it).
- **`organizationID:` argument:** filters the whole collection to one org (schema). With `liggitt`, a per-org kubernetes query gave 98 PRs, exactly matching REST search `is:pr author:liggitt org:kubernetes created:2026` = 98 (probe).

### Limits found by probing

- **Window:** at most one year. `from:2025-01-01 to:2026-12-31` fails with `"The total time spanned by 'from' and 'to' must not exceed 1 year"`. Calendar 2026 fits exactly.
- **Cost:** every query probed cost **1 point**: the summary, 12 monthly aliased windows, 4 org-filtered aliases, and a 100-node page.
- **GitHub's 10 s server timeout is the real constraint, not points:**
  - One "everything" query (four by-repo lists with 100 nested nodes each, plus the calendar) returned **502 after about 10.8 s** for both users.
  - 50 aliased org-filtered collections took 8.8 s, and 100 aliases returned 502.
  - This matches the documented 10 s timeout ([GraphQL limits](https://docs.github.com/en/graphql/overview/rate-limits-and-query-limits-for-the-graphql-api)).
- **The 100-repo cap does bite heavy users:**
  - `dims` has `totalRepositoriesWithContributedCommits: 103`, and `k8s-ci-robot` has 198.
  - The lists come back sorted by count, descending, so the repos that get dropped are the low-count tail.
  - Use the `totalRepositoriesWith…` fields to detect truncation.
  - **Fix:** split the year into 12 monthly windows, aliased in one query. Each window gets its own cap of 100 repos per list. For `dims` this took 6.0 s at 1 point. Its 12 monthly PR counts summed exactly to the yearly total in the 146-PR `liggitt` case.
- **Paging large event lists is slow and sequential:**
  - `dims` has 1,628 PRs, which took 17 pages, **42.5 s** and 17 points.
  - Cursors cannot be parallelized.
  - With `additions`/`deletions` included, a single page took 10.1 s, right at the timeout.
  - **So time-of-day must come from a bounded sample** (for example, the most recent 100–200 PRs and reviews), or from monthly or quarterly windows paged in parallel. It cannot come from exhaustive paging.

### Filtering to "CNCF" and counting repos outside the user's own

- Contributions are counted in **any public repo**, whoever owns it. PRs, issues and reviews in `kubernetes/*` all appear for a user who does not own the repo (probe).
- **Commits** count only if they meet all of the following ([GitHub docs](https://docs.github.com/en/account-and-profile/reference/why-are-my-contributions-not-showing-up-on-my-profile)):
  - They are on the repo's **default branch** (or `gh-pages`).
  - They are authored with an **email linked to the account**.
  - They are **not in a fork**.

  In practice, a PR's commits count toward the upstream repo once they land on its default branch.
- **Surprise: staging-repo inflation.**
  - Kubernetes publishes `staging/` into dozens of mirror repos (`kubernetes/api`, `client-go`, `apiserver`, …) with the original authorship intact.
  - So `liggitt` shows **44 commit repos in the kubernetes org** and 62 overall, even though most of the work was in `kubernetes/kubernetes`.
  - **"Repos touched" needs to be "projects touched"**: map repo to CNCF project and count projects.
- The single unfiltered query, filtered locally against an org list, gave **exactly the same numbers** as 12 parallel org-filtered fan-out queries:
  - commits 547, PRs 146, reviews 607;
  - unfiltered: 1 point, about 3 s;
  - fan-out: 12 points, 6.9 s wall.

  So local filtering is the right default. Keep the `organizationID:` fan-out as an exact fallback only when a cap is hit.
- **Org list:**
  - `cncf/landscape` `landscape.yml` has 241 graduated, incubating and sandbox projects, giving about 242 distinct GitHub owners (probe).
  - It needs curation, because it only lists the orgs of the projects' main repos:
    - Vendor-hosted projects need `repo:` granularity, not the whole org: `trailofbits`, `containers`, the user `ctz`, a parsing artifact named `orgs`, and others.
    - Secondary orgs are missing (for example `kubernetes-csi`, `kubernetes-client`, `prometheus-community`).
  - DevStats' per-project repo lists (`cncf/devstats` `projects.yaml`, and the `Repos` API) are the better-maintained mapping.

### Proposed per-Recap call plan (about 3 GraphQL calls in parallel, about 3–7 s cold)

1. **Summary:** totals, the four `…ByRepository(maxRepositories:100)` lists with `contributions{totalCount}` only, `contributionCalendar`, and `popularPullRequestContribution`. 1 point, about 3–4 s.
2. **Monthly:** 12 aliased monthly windows with by-repo counts. This gives busiest month, CNCF-only per-month counts and cap-proof totals. 1 point, 6–7 s; split it into 2 × 6 months to stay well under 10 s.
3. **Recent events:** the first 100 `pullRequestContributions` (`occurredAt`, `merged`, `repository`) and the first 100 `pullRequestReviewContributions`. This feeds time of day (UTC) and merged ratio. 1 point each, 2–3 s.
4. **GraphQL search:**
   - `is:pr author:X sort:created-asc <orgs…>` with `first:1` gives the first-ever CNCF PR. For `dims` this returned kubernetes/website#412 from 2016-04-20.
   - `commenter:X updated:2026 <orgs…>` with `first:0` gives the number of issues and PRs commented on.

   1 point, and the REST search bucket stays at 30/30 (probe).

**Total: about 4–5 GraphQL points per uncached Recap.**

## 2. GitHub REST / Search API

- **Endpoint:** `GET /search/issues` gives counts (`total_count`) and the first or last item:
  - PRs opened: `is:pr author:X created:2026…`
  - PRs merged: `is:merged merged:2026…`. For `liggitt` in the kubernetes org: 83 merged of 98.
  - PRs reviewed: `reviewed-by:X`, counting PRs not reviews. 593 for `liggitt` in kubernetes.
  - Threads commented on: `commenter:X`, a count of issues and PRs, not of comments.
  - First-ever: `sort=created&order=asc`. 2014-11-12 for `liggitt`'s first kubernetes PR.
- **Limits** ([REST search](https://docs.github.com/en/rest/search/search)):
  - **30 requests/min** authenticated, 10 unauthenticated.
  - 1,000 results per search.
  - 256 characters, **not counting qualifiers**.
  - At most 5 AND/OR/NOT operators.
  - Probe: **all 241 `org:` qualifiers in one query worked** (3,769 characters, about 2 s, `incomplete_results:false`). A kubernetes-only query took 0.7 s.
- **The 30/min bucket makes REST search the throughput bottleneck** (2 searches per Recap is about 15 Recaps/min per token). The same queries through GraphQL `search(type: ISSUE)` cost 1 GraphQL point each, so prefer GraphQL.
- **Exact comment counts are impractical:**
  - `user.issueComments` can be ordered by `UPDATED_AT` only, and has no date filter.
  - `liggitt` has 54,571 lifetime comments; 100 per page covered about 3 weeks.
  - Use the search "threads commented on" count, or the DevStats `Comments` metric.

## 3. CNCF DevStats API

- **Endpoint:** `POST https://devstats.cncf.io/api/v1` with `{"api": …, "payload": …}` ([API.md](https://github.com/cncf/devstatscode/blob/master/API.md)). 281 projects, including an `all` ("All CNCF") project (probe).
- **`DevActCnt`** with `github_id`:
  - Returns `rank` and `number` for that login.
  - Valid metrics ([`cmd/api/api.go`](https://github.com/cncf/devstatscode/blob/master/cmd/api/api.go)): Comments, Commit comments, Commits, GitHub Events, GitHub pushes, Issue comments, Issues, PRs, Merged PRs, Review comments, Contributions, Active repositories. `Reviews` and `Approves` exist only in the Kubernetes DB.
  - Probe on `project:"all"` with `range:"Last year"`: liggitt had PRs 129 (rank 459), Merged PRs 96, Comments 2,460 (rank 19), Contributions 4,777 (rank 65), Active repos 51. Each call took **about 0.5–0.9 s**.
  - With an empty `github_id` it returns the whole ranking table (4,978 rows for PRs, under 1 s). We could cache that table daily and compute percentiles without a per-Recap call.
- **Custom ranges such as `range:2026-01-01,2026-12-09` returned 504 after 60 s.**
  - The docs say new ranges are slow and support `BG=1` background computation, and that the end date must be at least one day ago.
  - Only the precomputed rolling windows (`Last year`, …) are fast. On 28–31 Dec, "Last year" is about calendar 2026.
- **`GithubIDContributions`** takes **34 s**, returns *all-time* totals, and is cached for 36 h. Not useful.
- **No documented rate limits or SLA.** It is one community-run server.
  - Its main input is GH Archive (see below). Its maintainer says they now "backfill everything from the GitHub API and git clones" ([gharchive.org#326](https://github.com/igrigorik/gharchive.org/issues/326)), so its 2026 numbers depend on that backfill.
  - Treat it as a best-effort extra: fetch it server-side, cache it hard, and let the card disappear quietly on failure.

## 4. GH Archive (+ BigQuery)

- **What it is:** hourly archives of GitHub's public **Events API**, mirrored to BigQuery `githubarchive.{day,month,year}` ([gharchive.org](https://www.gharchive.org/)). The site cites a BigQuery free tier of about 1 TB processed per month. I could not render the current on-demand per-TiB price from the [pricing page](https://cloud.google.com/bigquery/pricing), so it is not verified here.
- **It is badly incomplete for 2026, which kills it for per-person stats:**
  - The raw hourly file sizes and event counts collapsed (probe):
    - `2024-11-13-15`: 166 MB
    - `2025-11-12-15`: 36 MB, 145,023 events
    - `2026-12-09-15`: **3.2 MB, 3,113 events**
  - This matches [gharchive.org#326](https://github.com/igrigorik/gharchive.org/issues/326): "dropped to ~3k events per hour since 2026-10-27 (normal is 60k-170k)". The DevStats maintainer lists five unrecovered drops since 2025-05-24.
  - Earlier issues: [#312](https://github.com/igrigorik/gharchive.org/issues/312) (a 100× drop on 2025-10-09) and [#310](https://github.com/igrigorik/gharchive.org/issues/310).
  - Since 2025-10-07, [Events API payloads are stripped](https://github.blog/changelog/2025-08-08-upcoming-changes-to-github-events-api-payloads/): `PushEvent` carries no commits.
  - The [Events API docs](https://docs.github.com/en/rest/activity/events) state 30 s–6 h latency and say it is "not built to serve real-time use cases".
- **ClickHouse's public `github_events` mirror** (play.clickhouse.com) answered per-user queries in about 0.2 s, but it inherits the same holes:
  - For `liggitt` in 2026 it has 24 `PullRequestEvent`s and **0–4 PRs opened per month**, against 146 PRs from GraphQL.
  - Its monthly total fell from about 110M (H1 2026) to 5M (November).
- **A community replacement exists:** [OpenDigger](https://github.com/igrigorik/gharchive.org/issues/323) has published a GH Archive-compatible archive since 2026-09-06. It is unproven, bandwidth-limited and does not cover January–August. **Not a launch dependency.**

## Stats coverage matrix (CNCF-filtered, calendar 2026)

| Stat | GraphQL contributions | GraphQL/REST search | DevStats | GH Archive |
|---|---|---|---|---|
| PRs opened | ✅ exact | ✅ count | ✅ rolling year | ❌ incomplete |
| PRs merged | ✅ via nodes (`merged`), sampled if >100 | ✅ `is:merged` count | ✅ `Merged PRs` | ❌ |
| Reviews | ✅ reviewed PRs (latest review per PR) | ✅ `reviewed-by` (PRs) | K8s only | ❌ |
| Issues opened | ✅ exact | ✅ | ✅ | ❌ |
| Comments | ❌ (no date filter; impractical) | ✅ threads commented on | ✅ `Comments` + rank | ❌ |
| Commits | ✅ default-branch, linked-email, day granularity | ❌ (commit search is separate, untested) | ✅ | ❌ (no commits since 2025-10) |
| Repos / projects touched | ✅ (100-repo cap per list per window; map repo to project) | — | ✅ `Active repositories` | ❌ |
| First-ever CNCF contribution | ❌ (`first*Contribution` is GitHub-wide and null outside the window) | ✅ `sort:created-asc` over the org list | — | ❌ |
| Busiest month / day | ✅ monthly windows + per-day commit nodes | — | — | ❌ |
| Time of day | ⚠️ UTC only, from PR/issue/review `occurredAt` (sample); commits have none | — | — | ❌ |
| Rank vs all CNCF contributors | ❌ | ❌ | ✅ (rolling "Last year") | ❌ |

There is no public timezone per user, so time-of-day cards must say "UTC" or guess from the free-text profile `location`. I recommend labelling it "UTC".

## Rate limits under public traffic (token model)

- **Token:** one server-side token, as in github-unwrapped. A classic PAT or fine-grained token has 5,000 points/hour; a **GitHub App installation token** has 5,000/hour and can scale to 12,500 ([REST rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)).
  - Secondary limits: at most 100 concurrent requests, **2,000 GraphQL points/min**, 90 s CPU per 60 s ([GraphQL limits](https://docs.github.com/en/graphql/overview/rate-limits-and-query-limits-for-the-graphql-api)).
  - The docs warn that continuing to request while rate limited "may result in the banning of your integration". Don't rotate a pool of tokens to dodge limits.
- **Budget:** at about 5 points per cold Recap, one token gives about **1,000 cold Recaps/hour** (about 2,500 with an App at 12,500). Cached hits cost 0.
  - A launch spike, for example a CNCF Slack post or a viral share, can exceed that. **Caching is mandatory, not optional.**
  - Also consider precomputing Recaps for a seed list of known contributors (DevStats' top-N tables) before launch.
- **Unknown logins** return `NOT_FOUND` at a cost of 1 point. Bots like `k8s-ci-robot` return huge commit counts; consider a denylist or a "bot" card.

## Vercel fit (brief)

- **Function duration is fine.** With Fluid compute, the default and maximum duration is 300 s on Hobby, and up to 800 s on Pro ([Vercel docs](https://vercel.com/docs/functions/configuring-functions/duration)). A cold Recap is about 3–7 s with the calls in parallel, well inside those limits.
- **The binding limit is GitHub's 10 s per-query timeout.** Keep queries small and parallel.
- **Caching:**
  - **Don't rely on per-instance in-memory caching** like github-unwrapped's 1 h map. Fluid instances are reused but not shared.
  - Store the computed Recap JSON in the **Runtime Cache**, or the **CDN cache** via `Cache-Control: s-maxage` on `/u/<login>` and its API route. Use a long TTL (24 h or more; 2026 data barely changes after launch) with stale-while-revalidate.
  - Optionally persist precomputed Recaps and the daily DevStats ranking tables in **Blob**.

## Sources

- GitHub GraphQL schema introspection (`__type(name:"ContributionsCollection")`, `User`). Live, 2026-12-11.
- GitHub GraphQL [rate and query limits](https://docs.github.com/en/graphql/overview/rate-limits-and-query-limits-for-the-graphql-api).
- GitHub [REST search](https://docs.github.com/en/rest/search/search) and [REST rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api).
- GitHub [why contributions aren't showing](https://docs.github.com/en/account-and-profile/reference/why-are-my-contributions-not-showing-up-on-my-profile).
- GitHub [Events API](https://docs.github.com/en/rest/activity/events) and [2025-08-08 payload changes](https://github.blog/changelog/2025-08-08-upcoming-changes-to-github-events-api-payloads/).
- CNCF DevStats [API.md](https://github.com/cncf/devstatscode/blob/master/API.md) and [`cmd/api/api.go`](https://github.com/cncf/devstatscode/blob/master/cmd/api/api.go). Live probes of `https://devstats.cncf.io/api/v1`.
- [gharchive.org](https://www.gharchive.org/), with issues [#326](https://github.com/igrigorik/gharchive.org/issues/326), [#323](https://github.com/igrigorik/gharchive.org/issues/323), [#312](https://github.com/igrigorik/gharchive.org/issues/312) and [#310](https://github.com/igrigorik/gharchive.org/issues/310). Raw hourly files from `data.gharchive.org`.
- [cncf/landscape `landscape.yml`](https://github.com/cncf/landscape/blob/master/landscape.yml), for the project and org list.
- Vercel [function duration](https://vercel.com/docs/functions/configuring-functions/duration).
