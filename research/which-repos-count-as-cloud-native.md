# Which repos count as cloud-native?

Research for issue #2. All data was pulled on **2026-12-11** from the primary sources linked below. The counts are a snapshot and will drift a little before launch.

## Answer

"Cloud-native" means **repos belonging to a CNCF project** (graduated, incubating, sandbox, plus projects archived during 2026). Build the allowlist at build time from two CNCF-owned sources:

1. **Project list and metadata:** the CNCF Landscape JSON API, `https://landscape.cncf.io/api/projects/all.json`. It is generated from `cncf/landscape`'s `landscape.yml` and is a documented, stable public contract.
2. **Repo scope per project:** DevStats' `projects.yaml` in `cncf/devstats`. Each project's `command_line` lists the GitHub orgs and repos it covers, and `env.GHA2DB_EXCLUDE_REPOS` / `GHA2DB_EXCLUDE_ORGS` lists exclusions. CNCF uses this scope to compute its official contributor stats.

Join the two, apply a short curation list (below), and commit the generated `owner → project` / `owner/repo → project` map as a pinned JSON file. Landscape alone is **not** enough, because it lists only one or a few repos per project (Kubernetes has just `kubernetes/kubernetes`). CLOMonitor is not enough either, because it is curated for health checks, not completeness.

**Rough size:** 269 projects (41 graduated / 38 incubating / 162 sandbox / 28 archived) → about 270 GitHub owners plus about 35 explicitly listed repos → **7,664 public repos, of which about 5,400 are non-fork and non-archived, and about 4,000 were pushed in 2026**.

## Sources compared

| Source | What it gives | Verdict |
|---|---|---|
| [`cncf/landscape` `landscape.yml`](https://github.com/cncf/landscape/blob/master/landscape.yml) (last commit 2026-12-10) | All landscape items (2,458). Items with a `project:` field are CNCF projects (269). Per item: `repo_url`, optional `additional_repos`, `logo`, category/subcategory, `second_path`, `extra.accepted/incubating/graduated/archived`, `extra.dev_stats_url`, `extra.clomonitor_name`, `summary_tags`… | Authoritative for **which projects** and their **metadata**. Too thin for repo scope. |
| [Landscape API `api/projects/all.json`](https://landscape.cncf.io/api/projects/all.json) ([docs](https://github.com/cncf/landscape2/blob/main/docs/api.md)) | Same 269 projects as JSON, with fields already normalised: `name, maturity, category, subcategory, additional_categories, logo_url, accepted_at, incubating_at, graduated_at, archived_at, devstats_url, repositories[] (url, primary, stars, languages…)`, `description`, `homepage_url`. | **Use this for metadata.** The docs declare `api/*` "Public, stable", with additive-only changes within a major version. |
| [`cncf/devstats` `projects.yaml`](https://github.com/cncf/devstats/blob/master/projects.yaml) (last commit 2026-12-11) | 285 entries: 269 CNCF projects with `status` (Graduated/Incubating/Sandbox/Archived) plus 16 non-CNCF/aggregate entries (`status: '-'`, e.g. Linux, Zephyr, Node.js, `cncf`, `all`). Per project: `command_line` (orgs / `org/repo` / `regexp:`), `hist_command_line`, `main_repo`, `env.GHA2DB_EXCLUDE_REPOS`, `GHA2DB_EXCLUDE_ORGS`, dates. | **Use this for repo scope.** It is the most complete machine-readable org/repo list CNCF maintains. |
| [`cncf/devstats` `util_data/project_re.txt`](https://github.com/cncf/devstats/blob/master/util_data/project_re.txt) | One repo regexp per project, including historical pre-transfer names (e.g. `jetstack/cert-manager`). | Optional alternative to parsing `command_line`. Noisier because of the historical names. |
| [`cncf/clomonitor` `data/cncf.yaml`](https://github.com/cncf/clomonitor/blob/main/data/cncf.yaml) (last commit 2026-11-27) | 258 projects, 701 repos. Each project also carries `maturity`, `category`, `logo_url`, `devstats_url`. | Curated subset for health scoring (Kubernetes has 3 repos). **Not** a completeness source. |
| [`cncf/foundation` `project-maintainers-.project.json`](https://github.com/cncf/foundation/blob/main/project-maintainers-.project.json) (refreshed daily) | Maintainer roster per project, with GitHub handles. | Not a repo source. Possible "you're a maintainer of X" signal (see *Surprises*). |

The landscape and DevStats project sets match. Both have exactly 269 CNCF projects with identical maturity counts, and every project's maturity agrees between them.

## How to build the allowlist

1. **Fetch projects:** `GET https://landscape.cncf.io/api/projects/all.json` (269 items). Keep `maturity != "archived"` plus archived projects whose `archived_at >= 2026-01-01` (Hexa 2026-06-15, Vineyard 2026-07-10).
2. **Fetch scope:** `projects.yaml` from `cncf/devstats`. Keep entries whose `status` ∈ {Graduated, Incubating, Sandbox, Archived}, which drops the 16 `'-'` entries including `all` and `cncf`.
3. **Join landscape ↔ DevStats:**
   - by the `devstats_url` subdomain: `https://<key>.devstats.cncf.io/` → DevStats key (229 projects);
   - otherwise by normalised name (lowercase alphanumerics; 38 more);
   - 2 manual aliases, both archived: SMI → `smi`, Fonio → `ingraind`.

   Result: 269/269 joined.
4. **Parse `command_line[0]`:** comma-separated tokens. Per the [DevStats USAGE docs](https://github.com/cncf/devstats/blob/master/USAGE.md), a bare token is an org and `org/repo` is an exact repo. Some projects (fluentd, spire, meshery, velero, kubefleet, podman, cozystack, apicurio, openshell, …) use a `regexp:(?i)^(...)$` token instead. Subtract `GHA2DB_EXCLUDE_REPOS` and `GHA2DB_EXCLUDE_ORGS`.
5. **Union with landscape `repositories[].url`** to catch anything DevStats lacks. Today the only landscape-only owners belong to archived projects.
6. **Curate** (see gotchas): drop non-CNCF orgs that DevStats over-includes, drop empty historical orgs, and decide on the foundation's own orgs.
7. **Emit** `{ owners: {owner: projectId}, repos: {"owner/repo": projectId}, exclude: [...] }` plus per-project metadata. Matching is case-insensitive, and an exact repo match beats an owner match. Commit the output with the source commit SHAs so it is reproducible.

## Metadata available per project (landscape API)

- `maturity` (graduated / incubating / sandbox / archived) and dates `accepted_at`, `incubating_at`, `graduated_at`, `archived_at`
- `category` / `subcategory`, plus `additional_categories` (from `second_path`; 41 projects appear in more than one category)
- top-level categories in use: Provisioning, Orchestration & Management, App Definition and Development, Runtime, Observability and Analysis, plus newer AI/Wasm/Serverless/Platform groupings
- `logo_url` (SVG hosted on landscape.cncf.io), `artwork_url`, `homepage_url`, `description`
- `repositories[]` with `stars`, `languages`, `contributors`, `latest_release`, `license`
- `devstats_url`, `lfx_slug`, and `summary.*` / `summary_tags` (for 86 projects)
- `tag`: the CNCF TAG(s), an array since landscape2 0.13.0

## Size (2026-12-11)

| | Count |
|---|---|
| CNCF projects (landscape API) | 269 = 41 graduated + 38 incubating + 162 sandbox + 28 archived |
| Joined CNCF in 2026 / archived in 2026 | 25 / 2 |
| Repo URLs listed in landscape | 313 (268 primary + 45 `additional_repos`, the latter on 12 projects only) across 266 owners |
| DevStats CNCF-wide scope (`all` entry) | 292 owners + 33 explicit repos, 95 excluded repos |
| …of those owners with ≥1 public repo today | 272 (20 are empty historical orgs: `kubernetes-incubator`, `kubernetes-helm`, `crossplaneio`, `knative-sandbox`, …) |
| Public repos under those 272 owners | **7,664**: 925 forks, 1,515 archived, **5,435 live non-fork**, **4,047 pushed in 2026** |
| Largest owners | kubernetes-sigs 211, cncf 175, crossplane-contrib 144, cilium 140, nats-io 134, ray-project 127, kubewarden 115, opentofu 114, open-telemetry 113, kubevirt 112 |

## Gotchas

- **Multi-org projects are the norm.** Kubernetes spans 17 org names in DevStats (`kubernetes`, `kubernetes-sigs`, `kubernetes-client`, `kubernetes-csi`, `kubernetes-retired`, …). Many others span several too: Argo (`argoproj`, `argoproj-labs`), Knative (`knative`, `knative-extensions`, `knative-sandbox`), Prometheus (`prometheus`, `prometheus-community`), Istio (`istio`, `istio-ecosystem`), Crossplane (`crossplane`, `crossplane-contrib`), Dapr (`dapr`, `dapr-sandbox`), Flatcar (3 orgs). Landscape lists none of these extra orgs.
- **Repos outside the project's org.** Examples: Velero (`vmware-tanzu/*velero*`), KubeFleet (`Azure/*fleet*`), Podman tools (`containers/{image,storage,…}`), OpenShell (`NVIDIA/OpenShell*`), Agones (`googleforgames/…`), Kuma (`Kong/…`), Apicurio (`Apicurio/apicurio-registry` only), HolmesGPT (`robusta-dev/…`). These must be matched **per repo**, never per org.
- **Overlap between projects:** `kubernetes-sigs/headlamp` belongs to **Headlamp** (sandbox), not Kubernetes, and DevStats excludes it from Kubernetes. The same pattern applies to `notaryproject/ratify*` → Ratify. Rule: the most specific match wins.
- **DevStats over-includes some non-CNCF orgs.** It is tuned for historical completeness over GH Archive, not precision:
  - `ray-project` (127 repos, including `ray-project/ray`, which is **not** a CNCF project) is listed because KubeRay moved from `ray-project/kuberay` to `kuberay-project`;
  - `ovn-org` (OVN itself, not CNCF) is there for ovn-kubernetes history;
  - `cdfoundation` is the CD Foundation, a different LF foundation.

  Drop these orgs and rely on the current org (`kuberay-project`, `ovn-kubernetes`). GitHub's API reports current repo names, and transferred repos redirect.
- **Foundation orgs** (`cncf` 175 repos, `cncf-tags`, `crosscloudci`) are community work (TOC, TAGs, landscape, mentoring), not a project. This is a product decision: a separate "CNCF community" bucket, or excluded. `cncf/` is the second-largest owner, so it matters for totals.
- **Kubernetes staging mirrors.** `kubernetes/client-go`, `api`, `apimachinery`, … are bot-published copies of `kubernetes/kubernetes/staging`, and the client-go README says to contribute upstream. DevStats excludes 19 such `kubernetes/*` repos, and we should too, to avoid double counting.
- **Forks inside project orgs** (925, e.g. `k3s-io/kubernetes`, `k3s-io/etcd`, `accuknox/cilium`): exclude `fork == true` repos. DevStats excludes the notable ones by name.
- **Archived repos/projects:** archived repos are read-only, so any 2026 activity happened before archival. Keep them, because they are harmless. Include archived *projects* only if `archived_at` falls in 2026.
- **Maturity is "as of now", not as of the event.** Seven projects graduated in 2026 (Kyverno, Karmada, Kubeflow, NATS, Buildpacks, KubeVirt, OpenTelemetry) and nine moved to incubating. 25 projects joined mid-2026, including Tekton (from the CD Foundation, accepted directly to incubating), Velero, gVisor, KubeRay and llm-d. Decide whether pre-acceptance 2026 contributions count; counting the whole calendar year is simplest.
- **Regex dialect:** DevStats `regexp:` tokens are Go RE2 with a leading `(?i)`. JavaScript does not accept a leading `(?i)`, so strip it and use the `i` flag.
- **Case and renames:** owners differ in case between sources (`wasmCloud`, `AthenZ`, `FabEdge`), so compare case-insensitively. Some DevStats tokens are pre-rename names (`crossplaneio`, `kubernetes-helm`, `chubaofs`, `devspace-cloud`). They are harmless once current names are used.
- **`project_org` in landscape.yml** (18 items) is a legacy field that is not in the landscape2 schema. Ignore it.
- **Freshness:** all sources change almost daily. Pin a snapshot at build time and regenerate right before launch.

## Sources

- CNCF Landscape data file: https://github.com/cncf/landscape/blob/master/landscape.yml
- Landscape data format docs: https://github.com/cncf/landscape2/blob/main/docs/config/data.yml and schema https://github.com/cncf/landscape2/blob/main/docs/config/schema/data.schema.json
- Landscape API contract: https://github.com/cncf/landscape2/blob/main/docs/api.md; endpoint https://landscape.cncf.io/api/projects/all.json (also consumed by cncf.io's own project sync, `cncf/cncf.io` `sync-projects.php`)
- DevStats project scopes: https://github.com/cncf/devstats/blob/master/projects.yaml, https://github.com/cncf/devstats/blob/master/util_data/project_re.txt
- DevStats org/repo argument and exclude semantics: https://github.com/cncf/devstats/blob/master/USAGE.md, https://github.com/cncf/devstats/blob/master/ADDING_NEW_PROJECTS.md
- CLOMonitor CNCF data: https://github.com/cncf/clomonitor/blob/main/data/cncf.yaml
- CNCF maintainers roster: https://github.com/cncf/foundation (README, "Project maintainers")
- Kubernetes staging repos: https://github.com/kubernetes/kubernetes/tree/master/staging, https://github.com/kubernetes/client-go
- Repo counts: GitHub REST `GET /users/{owner}/repos?type=owner` over the 292 DevStats owners, 2026-12-11
