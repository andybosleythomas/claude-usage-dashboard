# Research: how AI-coding usage data gets turned into insight/billing elsewhere

Overnight research pass (2026-08-03/04), five parallel research agents, feeding
directly into the feature additions in this same session. Sources are linked
inline in each section.

## 1. Competitor AI-coding-assistant dashboards

- **GitHub Copilot** (Metrics API/Business dashboard): acceptance rate +
  suggestions shown/accepted, broken out by language and editor. Adoption rate
  = active seats ÷ licensed seats — a seat-utilization metric. No cost/ROI
  framing at all.
- **Cursor + minware**: minware is the standout — regresses delivery metrics
  against token spend ("extra PRs shipped per dollar of AI spend"), ties spend
  to epics/cost centers for capitalization reporting, links session → commit →
  ticket across tools. The clearest "ROI dashboard for AI coding" concept found.
- **Sourcegraph Cody**: frames value as **time saved**, with **admin-editable
  time-saved-per-event constants** so admins tune the ROI assumption to their
  own environment rather than trust a vendor default. Weighted Completion
  Acceptance Rate (wCAR) weights by characters accepted, not just accept/reject
  counts.
- **Claude Code's own analytics dashboard**: matches session diffs against
  merged PRs (21-day window, 20%-rewrite exclusion) for "% of merged PRs
  containing Claude-assisted code." Requires git/PR data we don't ingest.
- **ccusage** (closest OSS sibling): 5-hour billing-block report with live
  burn-rate monitoring; cache-creation vs. cache-read as distinct cost lines;
  per-project grouping and custom pricing overrides.
- **Amazon Q Developer**: breaks accepted-lines down by *which agent
  capability* was used (`/dev`, `/doc`, `/test`) — a segmentation angle
  applicable to our tool-call taxonomy.

Sources: [copilot-metrics-dashboard](https://github.com/microsoft/copilot-metrics-dashboard), [minware Cursor guide](https://www.minware.com/blog/cursor-dashboard-complete-guide-tracking-team-usage-cost-roi), [Sourcegraph admin analytics](https://sourcegraph.com/blog/admin-analytics), [Claude Code analytics docs](https://code.claude.com/docs/en/analytics), [ccusage](https://github.com/ryoppippi/ccusage), [Claude-Code-Usage-Monitor](https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor), [AWS Q Developer dashboard metrics](https://docs.aws.amazon.com/en_us/amazonq/latest/qdeveloper-ug/dashboard-metrics-descriptions.html).

## 2. Engineering-intelligence platforms (DX, Swarmia, LinearB, Jellyfish, SPACE/DORA)

- **Investment Profile / time-allocation charts** (LinearB, Jellyfish, Pluralsight
  Flow, Swarmia, DX "Innovation Ratio") are the single most common
  leadership visual: work bucketed into New Work / Enhancement /
  Maintenance / Rework, as a stacked-bar or trend-over-time %, often against
  an industry benchmark line (LinearB cites ~55/20/15/10). True work-type
  classification needs git/PR data tied to issue-tracker labels, which we
  don't ingest — but a **derivable proxy** exists: Claude Code sessions map
  1:1 to a project directory, so a stacked-area **"investment by
  client/repo over time"** chart is buildable today from data we already
  have. **Implemented tonight** (frontend-only — reuses existing `/api/data`
  records).
- **Cost-per-commit / cost-per-PR** (Faros AI, built explicitly for
  AI-coding-tool ROI) — derivable if we detect `git commit` inside the
  Bash tool-call commands already logged in every session transcript.
  **Implemented tonight** (new `CommitCount` column, populated during sync
  by pattern-matching Bash commands).
- **Cycle-time breakdown** (coding → pickup → review → deploy) needs PR/git
  review timestamps we don't have. A derivable analog — think-time vs.
  tool-execution-time vs. idle gaps within a session — is a reasonable
  future addition, not built tonight.
- **DXI/SPACE satisfaction scores, DORA's deploy-frequency/MTTR/change-failure
  metrics** all require survey data or CI/CD+incident-tracker integration we
  don't have. Not usable as-is; noted as a real gap rather than faked with a
  proxy.
- **Executive $-denominated reporting** (DX "GenAI Impact Report", Jellyfish
  DevFinOps) — the presentation pattern (translate cost+time into $/client)
  is exactly what our Invoicing tab already does; their underlying
  "hours-saved" figures are self-reported/estimated too, same limitation we
  inherit and already handle by labeling it an assumption (see §4).

Sources: LinearB Investment Profile, Jellyfish Work Allocation Model, Pluralsight Flow Investment Profile, Swarmia Investment Distribution, DX Core 4 / Innovation Ratio, Faros AI cost-per-commit/PR, dora.dev.

## 3. Consulting time-billing & invoicing conventions

- **Rounding**: Harvest supports rounding to nearest/round-up increments of 6,
  15, or 30 minutes **at export/invoice time only** — raw tracked time stays
  unrounded. 15 minutes is the de facto dev-consulting standard (vs. 6 min in
  legal). Round to a finer grain before applying the billing unit to avoid
  systematic overcharging.
- **Line-item grouping**: detailed mode (one line per session) vs. summarized
  (by task/person/project/day) — collapsing a day's sessions into one
  descriptive line for the client-facing export, while keeping the detailed
  view for internal audit.
- **Utilization**: billable ÷ total available hours, 65–80% is the typical
  professional-services target (20–35% non-billable overhead is *normal*, not
  a problem to eliminate).
- **AI-billing transparency**: no dev-specific consensus; legal-ethics opinions
  (ABA Op. 512 and state bars) converge on disclosing AI use in the engagement
  terms, not discounting fees just because AI sped things up (bill actual time,
  not a pre-AI benchmark), and keeping tool-cost pass-through as a distinct
  line from professional fees. Practical takeaway: **keep AI-usage provenance
  in the internal/audit layer, not stamped on every client invoice line**,
  unless the contract specifically calls for it.

Sources: [Harvest rounding](https://www.getharvest.com/blog/2010/01/rounding-up-incremental-billing), [Harvest 15-min billing](https://www.getharvest.com/calculators/how-to-bill-in-15-minute-increments), [Minnesota Lawyer — AI billing ethics](https://minnlawyer.com/2024/07/29/ethical-considerations-in-billing-for-ai-assisted-work/), [My Shingle — passing AI costs to clients](https://www.myshingle.com/2026/07/the-one-about-passing-ai-costs-through-to-clients/).

## 4. AI-coding productivity measurement: pitfalls and defensible metrics

- **METR RCT (2025)**: 16 experienced OSS developers were measured **19%
  slower** with AI tools on real issues in mature repos they knew well, despite
  forecasting a 24% speedup and self-reporting a 20% speedup afterward — a
  genuine perception/reality gap. Caveats: only 1 of 16 had a week+ of prior
  tool experience (may be a learning-curve effect, not a ceiling); task context
  was narrow (large, unfamiliar-to-tooling brownfield OSS); METR itself calls
  the result "historical" given how fast tools moved since. A counter-study
  (Faros AI) found high-adoption teams handled 9% more tasks and shipped 47%
  more PRs/day — throughput effects look different from single-task speed.
- **Metrics to avoid**: lines of code (rewards verbosity, punishes valuable
  deletion/refactoring), suggestion acceptance rate (shows it was taken, not
  that it survived review), raw activity counts (trivially inflated —
  "velocity theater"), and self-reported time-saved (METR's own headline
  finding: self-perception ran ~40 points off measured reality).
- **Defensible alternatives**:
  1. **Rework rate** — DORA's newer 5th metric (% of delivery effort spent
     re-fixing "done" work) — directly derivable from our own `FileTouches`
     table: flag files re-touched repeatedly in a short window. **Implemented
     tonight** (see below).
  2. **Investigative vs. code-changing ratio** — tool-call mix (Read/Grep/Bash
     vs. Edit/Write) as a friction/overhead proxy instead of raw tool-call
     volume. **Implemented tonight.**
  3. Avoid before/after speed claims entirely; any "time saved" figure should
     be presented as an **adjustable assumption**, not a measurement (see
     Sourcegraph pattern above). **Implemented tonight.**
- **Security caveat**: 45–62% of AI-generated code samples in 2025 studies
  (Veracode, Cloud Security Alliance) carried OWASP-Top-10-class
  vulnerabilities. Worth a footnote so high tool-usage volume is never
  implied to equal quality.

Sources: [METR study](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) / [arXiv:2507.09089](https://arxiv.org/abs/2507.09089), [Faros AI — lab vs. reality](https://www.faros.ai/blog/lab-vs-reality-ai-productivity-study-findings), [Faros AI — LOC vanity metric](https://www.faros.ai/blog/lines-of-code-metric-ai-vanity-outcome), [LeadDev — 8 metrics AI broke](https://leaddev.com/ai/the-8-software-engineering-metrics-ai-broke), [DORA 2025 takeaways](https://www.faros.ai/blog/key-takeaways-from-the-dora-report-2025), [OX Security — vibe coding](https://www.ox.security/blog/vibe-coding-security/).

## 5. Cost anomaly detection & forecasting (simple, no ML required)

- **Anomaly flag**: day-of-week z-score baseline + a dollar floor (to avoid
  noise on quiet accounts), mirroring AWS Cost Anomaly Detection's threshold
  design and Datadog's "relative AND absolute" gate:
  ```
  baseline_mean/stddev = trailing 4–8 weeks of daily cost, same weekday, excluding today
  z = (today_cost - baseline_mean) / baseline_stddev
  flag = z > 2.0 AND (today_cost - baseline_mean) > min_dollar_threshold
  ```
  **Implemented tonight** (see below).
- **Month-to-date forecast**: Azure/AWS both use straight run-rate
  extrapolation as the base case:
  ```
  forecast_month_total = MTD_cost_so_far / days_elapsed * days_in_month
  ```
  with day-of-week weighting as the natural upgrade over a flat multiplier.
  **Implemented tonight.**

Sources: [AWS Cost Anomaly Detection thresholds](https://aws.amazon.com/about-aws/whats-new/2022/12/aws-cost-anomaly-detection-percentage-based-thresholds), [Datadog Cloud Cost Monitor](https://docs.datadoghq.com/monitors/types/cloud_cost/), [RisingWave — anomaly detection stats](https://risingwave.com/blog/effective-anomaly-detection-in-time-series-using-basic-statistics/), [Azure Cost Management — run rate](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/cost-analysis-common-uses).

## 6. Freelance/agency billing tools: any AI-specific billing features?

- **No billing tool has shipped AI-specific billing features.** Checked Bonsai,
  HoneyBook, Dubsado, Ignition/Practice Ignition, AND.co — none has an
  "AI work" line item, AI-effort category, or AI-usage rate card. Ignition's
  2026 "Price Insights" uses AI to *benchmark fees against industry data*
  (AI helping you price, not a mechanism for billing AI-assisted deliverables
  differently); Dubsado 3.0 tightened hours-to-invoice flow generally; none
  of it is AI-specific. This space is unsolved at the tooling layer — a
  genuine positioning gap, not just something we missed.
- **The hourly-billing "efficiency penalty" is the live debate.** Hourly
  billing structurally penalizes AI-driven speed: if AI cuts a task from 10
  hours to 4, the invoice drops 60% for identical delivered value — sharpest
  framing comes from the legal sector (a task that used to bill $5,000 now
  bills $500 once AI makes you 10x faster at it). Value-based/fixed pricing
  is the commonly-cited fix (sources cite 40%–2-3x higher effective realized
  rates), because efficiency gains become margin instead of lost revenue —
  the only model where getting faster with AI increases pay. Counter-argument
  for keeping hourly: simplicity and client trust (hours are easy to audit;
  value pricing needs more scoping/negotiation confidence).
- **Implication for this dashboard**: it's built entirely around hourly
  billing (active/idle rate × hours). That's a reasonable default (matches
  what Harvest/Toggl/every competitor does), but the "efficiency penalty"
  dynamic is real and worth surfacing, not silently absorbing. See the
  cost-per-commit / hours-per-commit trend note below.

Sources: Ignition Price Insights (Accounting Today 2026 Top New Product coverage), Dubsado 3.0 release notes, general 2025-2026 freelance-pricing and legal-billing commentary on hourly vs. value-based pricing under AI-driven efficiency gains.

## What got built from this (2026-08-03/04 overnight session)

See git log for the commit(s) following this file's creation. Summary:
rework-rate / hot-file-churn insight, tool-use taxonomy (code-changing vs.
investigative vs. execution vs. orchestration vs. external), day-of-week cost
anomaly flag, month-to-date spend forecast, an adjustable "estimated manual-work
multiplier" per client (clearly labeled as an assumption, not a measurement,
per the Sourcegraph/METR findings above), invoice rounding/minimum-increment
config, a cache-cost breakdown (input/output/cache-write/cache-read as
separate components), an "investment by client over time" stacked chart, a
utilization metric (billable vs. non-billable active hours), a rough session
cycle-time split (waiting on tool result vs. waiting on model, within
already-active time), cost-per-commit (detected via Bash command
pattern-matching), and CSV export for the invoice and the full per-repo
breakdown table.

**Update**: real git-log commit correlation got built after all (see below) —
narrower than Claude Code's own PR-diff attribution, but a genuine upgrade
from the Bash-text heuristic for any repo still on disk as a git repository.

**Deliberately not built**: PR-diff attribution / "% of merged PRs containing
Claude-assisted code" (Claude Code's own dashboard and minware both do this,
but it requires correlating session diffs against actual PR/merge data,
which is a materially bigger integration than reading `git log`) , 5-hour live
billing-block monitoring (ccusage's live-monitor use case doesn't fit a
historical/DB-backed tool well — this stays a `ccusage`-shaped niche), and any
"time saved" framing presented as a hard number rather than an adjustable,
clearly-labeled assumption (the METR findings make that an explicit
non-goal).

## Research update - 2026-08-23

Weekly check against this file's last entry (2026-08-03/04). Found genuine
movement in three of the five areas; freelance-billing tools (still no
AI-specific billing feature anywhere — Bonsai, HoneyBook, Dubsado all
confirmed unchanged) and simple anomaly/forecasting techniques (nothing
new beyond what §5 already covers) turned up no update worth recording.

- **Competitor dashboards**: GitHub Copilot's admin surface shipped an
  **Impact Dashboard** (22 Jul 2026) that groups engaged users into
  AI-adoption-phase cohorts — Phase 1 (code-first), Phase 2 (agent-first),
  Phase 3 (multi-agent) — each card showing merge velocity and
  lines-of-code-per-user-per-day, then added a **"Potential return on
  investment" section** (7 Aug 2026) that connects Copilot spend directly to
  PR output. That's the minware-style spend→output ROI framing (already
  noted in §1) now shipped by the platform vendor itself rather than a
  third party — the adoption-phase-cohort segmentation is a genuinely new
  angle (not just "active vs. licensed") worth remembering if we ever build
  a similar client/repo maturity view. Nothing else materially new in
  ccusage, Cursor/minware, or Claude Code's own analytics surface this week
  — Cursor's August changes were cloud-agent infrastructure, not
  dashboard/billing features, and Claude Code's new "Reflect" view is an
  individual habit-tracker, not a consultancy-billing-relevant surface.
- **Engineering-intelligence platforms**: LinearB's 2026 Software
  Engineering Benchmarks Report (8.1M PRs, 4,800 teams) found technical
  debt up 30–41% following AI adoption, only 32.7% of AI-authored PRs
  merging without modification (vs. 84.4% for human-authored PRs), and
  review time up 91% on high-AI-adoption teams — human review, not coding,
  is the new bottleneck. Directly relevant to this dashboard's rework-rate
  proxy (§4): independent confirmation that "AI wrote it fast" and "it
  shipped clean" are different claims, and that AI's time cost tends to
  resurface downstream as review/rework rather than disappearing. A
  separate large-scale study, "Debt Behind the AI Boom" (arXiv:2603.28592,
  302.6k verified AI-authored commits across 6,299 repos, 5 assistants
  including Claude and Copilot, before/after static analysis per commit),
  found a per-tool rate of AI-authored commits introducing at least one
  code-smell/correctness/security issue ranging roughly from the high
  teens to high 20s in percent depending on the assistant, with 22.7% of
  those issues still unresolved at the latest repository revision — same
  shape of finding as the Veracode/CSA caveat already in §4, now with
  commit-level attribution instead of a sampled snapshot.
- **AI-coding productivity research**: METR's early-2026 follow-up
  **reverses the sign** of the headline -19%-slower finding already cited
  in §4 — for the subset of original developers re-tested, the estimated
  effect flipped to a **+18% speedup** (CI -38% to +9%, still wide enough
  to cross zero); newly recruited developers showed -4% (CI -15% to +9%).
  METR itself frames this as inconclusive rather than a win: the intended
  larger follow-up experiment had to be abandoned because so many
  developers now refuse to work without AI assistance that a clean control
  group is no longer recruitable. The actionable takeaway isn't "AI is now
  proven faster" — it's that self-reported and even RCT-measured speed
  effects are still an unsettled, moving target, which reinforces (doesn't
  loosen) the existing rule in this codebase against presenting "time
  saved" as a hard number. Separately, a Microsoft-internal field study
  (arXiv:2607.01418, tens of thousands of engineers, first-half-2026
  Claude Code + Copilot CLI rollout) used direct developer telemetry
  rather than surveys and found adopters merged roughly 24% more PRs than
  a counterfactual baseline predicted — a throughput result in the same
  direction as the Faros AI counter-study already cited in §4, now from a
  much larger and more directly instrumented sample.

Sources: [Copilot impact dashboard](https://github.blog/changelog/2026-07-22-new-copilot-usage-metrics-impact-dashboard/), [Copilot impact dashboard ROI section](https://github.blog/changelog/2026-08-07-copilot-impact-dashboard-adds-a-return-on-investment-section/), [LinearB 2026 Benchmarks — 8M PRs](https://linearb.io/blog/8-million-prs-engineering-productivity), [LinearB — AI PRs merge at half the rate of human code](https://linearb.io/dev-interrupted/podcast/linearb-2026-benchmarks-ai-pr-merge-rate), [Debt Behind the AI Boom (arXiv:2603.28592)](https://arxiv.org/abs/2603.28592), [METR — changing our developer productivity experiment design (2026 update)](https://metr.org/blog/2026-02-24-uplift-update/), [Rob Bowley — summary of METR's 2026 update](https://blog.robbowley.net/2026/04/04/metrs-developer-productivity-research-2026-update/), [Microsoft Claude Code / Copilot CLI rollout study (arXiv:2607.01418)](https://arxiv.org/abs/2607.01418).

## Research update - 2026-09-20

Weekly check against this file's last entry (2026-09-13, 7 days prior). Searched
all six areas: competitor dashboards (GitHub Copilot's admin surface, Cursor,
minware, Sourcegraph Cody, Amazon Q Developer, Claude Code's own release
notes, ccusage), engineering-intelligence platforms (LinearB, Jellyfish, DX,
Swarmia), AI-coding productivity research, freelance billing tools (Bonsai,
Dubsado, Ignition/Practice Ignition), and anomaly/forecasting techniques.

- **Competitor dashboards**: GitHub's Copilot impact dashboard shipped a
  **feature-engagement breakdown** (17 Sep 2026, 4 days before this check) —
  for each 28-day reporting window it now shows how many active users
  engaged with each individual Copilot surface (code completion, agent
  edit, passive/active code review, cloud agent, CLI, app) on at least two
  days, so admins can see which specific features are sticking vs. which
  need enablement push, not just aggregate seat activation. The
  enterprise/org report APIs got the same breakdown plus a rolling-28-day
  population fix to the adoption-phase reporting already noted in the
  2026-08-23 entry. This is a genuinely new segmentation axis (per-feature
  engagement, not just per-user) worth remembering alongside that entry's
  adoption-phase-cohort note if a future per-tool-capability breakdown gets
  built here (this dashboard already has a comparable angle via
  `ToolUsage`/tool-call taxonomy). Nothing else new this week: Cursor,
  minware, Sourcegraph Cody, Amazon Q Developer, Claude Code's own release
  notes (auto-mode classifier billing change, AGENTS.md support — CLI
  ergonomics, not analytics/billing), and ccusage all turned up only
  comparison/explainer content or non-dashboard changes.
- **Engineering-intelligence platforms**: LinearB's 8.1M-PR 2026 Benchmarks
  report (already cited 2026-08-23) is still circulating with additional
  cut stats — "AI PRs wait 4.6–5.25x longer for review pickup," "1.7x more
  issues per PR" — but these are the same underlying dataset/report already
  recorded here, not a new report or a new finding; not re-cited as new.
  No new report from Jellyfish, DX, or Swarmia this week.
- **AI-coding productivity research**: no new study. The widely-recirculated
  "93% AI adoption, only ~10% productivity gain" framing traces to DX
  Research's ~135,000-developer study, published 28 Apr 2026 — predates
  this file's tracking window and is a rehash of ground already covered by
  the Cui et al. (Microsoft/Accenture, junior-vs-senior split) and
  Microsoft Claude Code/Copilot CLI rollout papers already cited in the
  2026-09-06 and 2026-08-23 entries.
- **Freelance billing tools**: Bonsai, Dubsado, Ignition/Practice Ignition
  confirmed still shipped no AI-specific billing feature.
- **Anomaly/forecasting techniques**: AWS shipped a **Detected Anomalies
  widget** for Billing and Cost Management Dashboards (15 Sep 2026) —
  surfaces anomaly count and total $ impact relative to month-to-date
  spend, filterable by severity/service/account, with per-anomaly root
  cause and duration. It's a presentation layer on top of the same AWS
  Cost Anomaly Detection service already cited in §5, not a new detection
  technique, so not implemented — but the "anomaly count + $ impact vs.
  MTD spend, with per-anomaly duration" framing is a reasonable future
  presentation upgrade for this dashboard's existing z-score flag if that
  UI ever gets its own dedicated view (currently just an inline flag).

Sources: [Copilot impact dashboard — feature engagement](https://github.blog/changelog/2026-09-17-copilot-impact-dashboard-now-shows-feature-engagement/), [LinearB 2026 Benchmarks — AI in software development](https://linearb.io/library/ai-in-software-development), [DX — AI productivity gains: more modest than expected](https://getdx.com/blog/ai-productivity-gains-more-modest-than-expected/), [AWS — Detected Anomalies widget for BCM Dashboards](https://aws.amazon.com/about-aws/whats-new/2026/09/monitor-detected-anomalies-using-dashboards/).

## Research update - 2026-09-13

Weekly check against this file's last entry (2026-09-06, 7 days prior). Searched
all six areas: competitor dashboards (GitHub Copilot's admin/enterprise
surface, Cursor, minware, Sourcegraph Cody, Amazon Q Developer, Claude Code's
own analytics surface, ccusage), engineering-intelligence platforms (LinearB,
Jellyfish, DX, Swarmia, DORA), AI-coding productivity research, freelance
billing tools (Bonsai, Dubsado, Ignition/Practice Ignition), and
anomaly/forecasting techniques. Nothing found post-dates and materially
updates what's already recorded above. Two items surfaced that looked
promising on first read but turned out to be older than they appeared: the
NBER working paper ["Writing Code vs. Shipping
Code"](https://www.nber.org/papers/w35275) (Demirer/Musolff/Yang; 100k+
GitHub developers across three tool generations; +180% code generation vs.
+36% production releases — a "weak-link"/bottleneck-moves-downstream finding
distinct from the Cui et al. paper already noted in the 2026-09-06 entry) is
dated May 2026, and Faros AI's ["Acceleration
Whiplash"](https://www.faros.ai/research/ai-acceleration-whiplash) report
(22,000 developers, median code review time +441.5% vs. +33.7% task
throughput) is dated April 2026 — both predate this file's tracking window
and would already have been in scope for earlier refreshes, so neither is
recorded as a new finding here. Cursor shipped "Projects" (10 Sep 2026,
longer-horizon multi-agent delegation) but this is an agent-workflow feature,
not a dashboard/billing/analytics surface, so out of scope. GitHub Copilot's
Code generation Metrics Dashboard reaching public preview is dated December
2025, older than this file itself. Freelance billing tools (Bonsai, Dubsado)
remain confirmed to have shipped no AI-specific billing feature. No
commit-worthy update found this cycle beyond this note.

## Research update - 2026-09-01

Monthly check against this file's last entry (2026-08-23, only 9 days prior —
the weekly-refresh cadence had already absorbed the month's genuine news).
Searched all six areas — competitor dashboards (GitHub Copilot, Cursor/minware,
Sourcegraph Cody, Claude Code's own analytics surface, ccusage, Amazon Q),
engineering-intelligence platforms (LinearB, Jellyfish, DX, Swarmia, SPACE/DORA),
AI-coding productivity research (including a fresh check on METR, which last
posted its self-reported-impact survey in May 2026 and a developer-productivity
experiment-design rework in February, both already cited above), freelance
billing tools (Bonsai, Dubsado, Ignition — still confirmed to have shipped no
AI-specific billing feature), and anomaly/forecasting techniques — and found
nothing that post-dates and materially updates what's already recorded above.
Notable items surfaced were all older than 2026-08-23 and already reflected
here: Claude Code's Artifacts-as-live-dashboards feature (shipped 18 Jun 2026,
predates even this file's creation), and the Veracode/Cloud Security Alliance
AI-code-vulnerability figures (April 2026, already captured by the §4 caveat).
No commit-worthy update found this cycle beyond this note.

## Research update - 2026-09-06

Weekly check against this file's last entry (2026-09-01, 5 days prior).
Searched all six areas: competitor dashboards (GitHub Copilot's admin
surface, Cursor, minware, Claude Code's own release notes, ccusage),
engineering-intelligence platforms (LinearB, Jellyfish, DX, Swarmia),
AI-coding productivity research, freelance billing tools (Bonsai, Dubsado,
Ignition/Practice Ignition), and anomaly/forecasting techniques. Everything
surfaced either predates 2026-09-01 and is already reflected above (GitHub
Copilot's Code Generation Metrics Dashboard, shipped Dec 2025/GA Feb 2026;
Ignition's Price Insights and AutoPricing, both already noted in §6; METR's
May 2026 self-reported-impact survey and February experiment-design
rework, both already cited) or is out of scope for this dashboard's
billing/analytics/productivity-measurement focus (Claude Code CLI's
September point releases were CLI ergonomics — output-size limits, org
policy diagnostics — not analytics/billing features; Cursor's September 2
update was self-hosted-machine/cloud-agent infrastructure, not a
dashboard or billing feature). One candidate worth flagging as *not* newly
relevant: a Management Science-published field-experiment paper ("The
Effects of Generative AI on High-Skilled Work," Cui/Demirer/Jaffe/
Musolff/Peng/Salz, across Microsoft/Accenture/a Fortune 100 manufacturer,
~4,867 developers) reporting an average 26% productivity gain concentrated
in junior/less-tenured developers with senior developers showing little
or no measurable speedup — directly relevant to §4's productivity-pitfalls
discussion, but the underlying working paper has circulated on SSRN since
2024/2025, so this is a journal-publication milestone rather than a new
finding; noted here in case a future refresh finds it got a fresh, truly
new follow-up. No commit-worthy update found this cycle beyond this note.

## Research update - 2026-09-27

Weekly check against this file's last entry (2026-09-20, 7 days prior). Searched
all five areas: competitor dashboards (GitHub Copilot's admin surface, Cursor,
minware, Sourcegraph Cody, Amazon Q Developer, Claude Code's own release
notes, ccusage), engineering-intelligence platforms (LinearB, Jellyfish, DX,
Swarmia, DORA), AI-coding productivity research, freelance billing tools
(Bonsai, Dubsado, Ignition/Practice Ignition), and simple anomaly/forecasting
techniques. Nothing found post-dates and materially updates what's already
recorded above.

- **Competitor dashboards**: Cursor shipped [Rollouts and Security
  Review](https://cursor.com/blog/rollouts-and-security-reviewer) bots
  (23 Sep 2026, enabled from its Teams/Enterprise dashboard) — per-environment
  deploy-health monitoring and per-PR exploit scanning. Out of scope here the
  same way prior entries excluded Cursor's cloud-agent infrastructure
  changes: neither is a cost/usage/billing analytics surface. GitHub
  Copilot's impact dashboard had no update this week beyond the 17 Sep
  feature-engagement breakdown already recorded in the last entry. [Amazon Q
  Developer is being wound down](https://aws.amazon.com/blogs/devops/amazon-q-developer-end-of-support-announcement/)
  in favor of AWS's new "Kiro" IDE, but that announcement dates to 30 Apr
  2026 — well outside this file's tracking window, not a new development.
  Sourcegraph Cody, minware, and ccusage turned up no changes this week.
- **Engineering-intelligence platforms**: no new report from LinearB,
  Jellyfish, DX, or Swarmia this week. DORA's [ROI of AI-assisted Software
  Development report](https://dora.dev/ai/roi/report/) (a J-curve
  value-realization model, with code review framed as the critical
  value-capture stage) looked promising on first read but is dated
  2026.01/early-to-mid 2026 — predates this file's tracking window, so not
  recorded as new.
- **AI-coding productivity research**: a [126-study systematic
  review](https://reinvently.co.uk/blog/ai-coding-productivity-evidence/)
  (coding-stage gains ~20-30%, release-output gains only 10-30%,
  "agent-native" delivery cases reporting a 4.5x median/18x task-specific
  upside) was updated 17 Sep 2026, but was originally published 28 Jul 2026
  and is a synthesis of studies already reflected in this file's earlier
  entries (Cui et al., Faros AI, the Microsoft Claude Code/Copilot CLI
  rollout paper) rather than new primary evidence — not recorded as new.
- **Freelance billing tools**: Bonsai, Dubsado, Ignition/Practice Ignition
  confirmed still shipped no AI-specific billing feature (Bonsai was
  acquired by Zoom in Dec 2025; no AI-billing feature has followed from
  that).
- **Anomaly/forecasting techniques**: no new simple, SQL-dashboard-suitable
  technique found beyond what §5 already covers.

No commit-worthy update found this cycle beyond this note.

## Research update - 2026-10-01

Monthly check against this file's last entry (2026-09-27, 4 days prior) — took a
broader/deeper pass than the weekly cadence, searching back past the prior
entry for month-over-month trend pieces and quarterly/benchmark reports in
addition to individual news items, across all six areas: competitor
dashboards (GitHub Copilot, Cursor, minware, Sourcegraph Cody, Claude Code's
own analytics, ccusage), engineering-intelligence platforms (LinearB,
Jellyfish, DX, Swarmia, DORA), AI-coding productivity research (including a
fresh McKinsey check), freelance billing tools (Bonsai, Dubsado,
Ignition/Practice Ignition), and anomaly/forecasting techniques. Nothing
found both post-dates this file's tracking window and materially updates
what's already recorded above; several items looked promising on first pass
but turned out to be older or unsubstantiated on closer check:

- **Competitor dashboards**: Sourcegraph Analytics' User Cohorts Explorer
  (per-user credit consumption + custom saved cohorts) looked like a new
  Cody-adjacent feature, but it shipped 9 Jul 2026 — well before this file's
  own creation, not a new development. Cursor's 23 Sep 2026 token-efficiency
  work (46.9% token reduction on MCP-calling agent sessions) and Rollouts/
  Security Review bots were already recorded in the 2026-09-27 entry. Claude
  Code's own analytics dashboard and ccusage turned up only incremental
  version bumps, no new dashboard/billing-relevant feature.
- **Engineering-intelligence platforms**: no new report from LinearB,
  Jellyfish, DX, or Swarmia this cycle beyond what's already cited.
- **AI-coding productivity research**: a figure circulating across several
  SEO/content-farm blogs ("McKinsey, 4,500 developers across 150
  enterprises, AI cuts routine-task time 46% but <10% on high-complexity
  work") does not trace to any actual McKinsey publication — a direct check
  of mckinsey.com's own 2026 output (the April 2026 "AI revolution in
  software development" report, ~300 public companies, 16–30% productivity
  gains in the top quintile; the September 2026 "Technology Trends Outlook
  2026," which repeats the NBER-style +180%-coding-activity-vs-+30%-shipped
  finding already cited in the 2026-09-13 entry and adds that 46% of
  developers worldwide distrust AI-tool output accuracy vs. 33% who trust
  it; and the August 2026 "State of AI" survey) shows no 4,500-developer/46%
  study. Flagging this here so a future refresh doesn't re-discover and cite
  it as real without the same check — it appears to be fabricated/
  misattributed content, not a genuine new finding.
- **Freelance billing tools**: Bonsai (now under Zoom, per the 2026-09-27
  entry), Dubsado, and Ignition/Practice Ignition confirmed still shipped no
  AI-specific *billing* feature. Ignition does have an MCP server letting an
  AI assistant (Claude, ChatGPT) interact with a firm's Ignition account
  directly, live since ~20 Aug 2026 — but that's AI-assistant tooling access,
  not a billing-feature change (no AI-work line item, no AI-usage rate card),
  and it predates this file's tracking window regardless.
- **Anomaly/forecasting techniques**: nothing new beyond what §5 already
  covers — GCP's ML-based cost anomaly detection (the one unfamiliar item
  that surfaced) dates to its original Google Cloud Next '24 launch, not a
  2026 development.

Sources: [Sourcegraph — User cohort explorer and new date range options](https://sourcegraph.com/changelog/user-credits-cohort-analytics), [McKinsey — The AI revolution in software development (Apr 2026)](https://www.mckinsey.com/~/media/mckinsey/business%20functions/tech%20and%20ai/our%20insights/the%20ai%20revolution%20in%20software%20development/the-ai-revolution-in-software-development_final.pdf), [McKinsey — Technology Trends Outlook 2026 (Sep 2026)](https://www.mckinsey.com/~/media/mckinsey/business%20functions/mckinsey%20digital/our%20insights/the%20top%20trends%20in%20tech%202026/mckinsey%20technology%20trends%20outlook%202026.pdf), [McKinsey — The state of AI in 2026: On the road to ROI (Aug 2026)](https://www.mckinsey.com/~/media/mckinsey/business%20functions/quantumblack/our%20insights/the%20state%20of%20ai/the-state-of-ai-in-2026-on-the-road-to-roi.pdf), [Ignition — Using the Ignition MCP with your AI assistant](https://support.ignitionapp.com/en/articles/15516480-using-the-ignition-mcp-with-your-ai-assistant), [Google Cloud — Introducing Cost Anomaly Detection](https://cloud.google.com/blog/topics/cost-management/introducing-cost-anomaly-detection/).

## Research update - 2026-10-04

Weekly check against this file's last entry (2026-10-01, 3 days prior). Searched
all five areas: competitor dashboards (GitHub Copilot, Cursor, minware,
Sourcegraph Cody, Claude Code's own analytics/changelog, ccusage), engineering-
intelligence platforms (LinearB, Jellyfish, DX, Swarmia), AI-coding productivity
research, freelance billing tools (Bonsai, Dubsado, Ignition/Practice Ignition),
and simple anomaly/forecasting techniques. Nothing found both post-dates this
file's tracking window and materially updates what's already recorded above.
Two items looked promising on first pass but turned out to be older than they
appeared: Jellyfish's ["State of AI in Software Engineering,
H1 2026"](https://jellyfish.co/resources/state-of-ai-in-software-engineering-report/)
report ("exploding spend, diverging returns" — 16x spend growth, a power-user
tail now rivaling a junior engineer's salary, top-10% engineers ~2x as
productive as the median but at ~10x the token spend) is genuinely relevant to
this dashboard's cost/ROI framing, but its research briefing dates to 5 Aug
2026 — well before this file's own 2026-08-23 entry, just not previously
surfaced by earlier refreshes; and LeadDev's ["AI Impact Report
2026"](https://leaddev.com/the-ai-impact-report-2026/) (591 engineering
leaders; 70% adoption, 26% report major productivity gains but only 31%
measure them, 57% call token-usage metrics ineffective) had its full release
in late August 2026, also predating this file's tracking window. Cortex.io's
Copilot-integrated "AI Impact Dashboard" similarly turned out to date to
October 2025, over a year before this check. Competitor dashboards (GitHub
Copilot's feature-engagement breakdown remains the latest change, already
recorded 2026-09-17/09-20; Cursor, Sourcegraph Cody, ccusage, and Claude
Code's own changelog show only routine point releases this week) and
freelance billing tools (Bonsai, Dubsado, Ignition/Practice Ignition confirmed
still shipped no AI-specific billing feature) turned up nothing new either.
No commit-worthy update found this cycle beyond this note.

## Research update - 2026-10-11

Weekly check against this file's last entry (2026-10-04, 7 days prior). Searched
all five areas: competitor dashboards ([GitHub Copilot's impact
dashboard](https://github.blog/changelog/2026-09-17-copilot-impact-dashboard-now-shows-feature-engagement/),
Cursor, minware, Sourcegraph Cody, Claude Code's own analytics surface,
ccusage), engineering-intelligence platforms (LinearB, Jellyfish, DX,
Swarmia, DORA), AI-coding productivity research (including a fresh METR
check), freelance billing tools (Bonsai, Dubsado, Ignition/Practice
Ignition), and simple anomaly/forecasting techniques. Nothing found this
cycle post-dates this file's tracking window and materially updates what's
already recorded above — every candidate was either already cited here, or
turned out to predate 2026-10-04 on closer inspection (e.g. Jellyfish's own
newsroom update this week is a user/PR-volume press release, not a new
survey or methodology; [Sourcegraph Cody's most recent change is a July 2026
pricing-plan removal](https://costbench.com/changelog/sourcegraph-cody-plan-removed-2026-07/);
DORA's AI-ROI report errata is still dated its original April 2026 update).
METR has posted no update since its [February/March 2026 experiment-design
rework](https://metr.org/blog/2026-02-24-uplift-update/) already cited in
the 2026-08-23 entry. Freelance billing tools (Bonsai, Dubsado,
Ignition/Practice Ignition) confirmed still shipped no AI-specific billing
feature. No commit-worthy update found this cycle beyond this note.

## Research update - 2026-10-18

Weekly check against this file's last entry (2026-10-11, 7 days prior). Searched
all five areas: competitor dashboards (GitHub Copilot's admin surface, Cursor,
minware, Sourcegraph Cody, Claude Code's own analytics surface, ccusage),
engineering-intelligence platforms (LinearB, Jellyfish, DX, Swarmia),
AI-coding productivity research (including a fresh METR check), freelance
billing tools (Bonsai, Dubsado, Ignition/Practice Ignition), and simple
anomaly/forecasting techniques. Nothing found this cycle post-dates this
file's tracking window and materially updates what's already recorded above.

One item looked promising on first read but turned out to be out of scope:
Anthropic launched a general **"Claude Dashboards"** beta (8 Oct 2026) that
builds a live dashboard from a plain-language question against a connected
data warehouse (Redshift, BigQuery, ClickHouse, Databricks, Snowflake). It's
a Claude-the-product BI feature, not a Claude Code coding-assistant
analytics/billing surface (same exclusion basis as prior entries' CLI
ergonomics items), so not recorded as a competitor-dashboard update. GitHub
Copilot's impact dashboard had no change this week beyond the
feature-engagement breakdown already cited in the 2026-09-17/09-20 entries;
a couple of third-party trackers claimed an October model-retirement
changelog entry but gave conflicting dates (2 Oct vs. 19 Oct) and neither
is a dashboard/billing feature regardless. Cursor, minware, Sourcegraph
Cody, and ccusage turned up no changes this week. No new report from
LinearB, Jellyfish, DX, or Swarmia. METR has posted no update since its
February/March 2026 experiment-design rework already cited. Freelance
billing tools (Bonsai, Dubsado, Ignition/Practice Ignition) confirmed still
shipped no AI-specific billing feature. On anomaly/forecasting techniques,
the only new-looking items (Snowflake's per-team anomaly-monitor scopes,
Databricks' rolling-14-day z-score system-table query, an Oracle
Autonomous-DB EM-model approach) either predate this file's tracking window,
restate the same z-score design already in §5, or require a full
unsupervised-ML pipeline unsuited to a simple SQL-backed dashboard — none
recorded as new. No commit-worthy update found this cycle beyond this note.

## Research update - 2026-10-25

Weekly check against this file's last entry (2026-10-18, 7 days prior). Searched
all five areas: competitor dashboards (GitHub Copilot's admin surface, Cursor,
minware, Sourcegraph Cody, Claude Code's own analytics surface, ccusage),
engineering-intelligence platforms (LinearB, Jellyfish, DX, Swarmia),
AI-coding productivity research, freelance billing tools (Bonsai, Dubsado,
Ignition/Practice Ignition), and simple anomaly/forecasting techniques.
Nothing found this cycle post-dates this file's tracking window and
materially updates what's already recorded above.

GitHub Copilot's impact dashboard, Cursor, minware, Sourcegraph Cody, and
ccusage turned up no changes dated after 18 Oct 2026 — the Sept 14/17
feature-engagement breakdown already cited remains the latest change.
No new report from LinearB, Jellyfish, DX, or Swarmia this week. Two
productivity-research items looked promising but couldn't be confirmed as
new: a paper titled "Fragmented Markers, Mixed Results" referenced in
connection with ASE 2026 (12-16 Oct 2026, Munich) couldn't be located or
dated precisely enough to cite with confidence, and a Stanford talk by Yegor
Denisov-Blanch ("Does AI Actually Boost Developer Productivity?", ~100k
developers across 600+ companies, reporting a ~15-20% net productivity gain
after rework/bug-fix costs are netted out of a 30-40% raw/apparent gain, with
greenfield work showing the strongest effect and high-complexity brownfield
work showing 0-10% or worse) has circulated since at least early September
2026 per secondary coverage, predating this file's tracking window and
already in the same shape as the Cui et al./Faros AI/Microsoft rollout
findings already cited in §4 — not recorded as a new primary finding, but
flagged here in case a future refresh finds its primary source/publication
date and it turns out to be newer than currently believed. Freelance billing
tools (Bonsai, Dubsado, Ignition/Practice Ignition) confirmed still shipped
no AI-coding-specific billing feature — Ignition's 9 Sep 2026 "billing,
payment, and recovery" release is general accounting-firm billing
automation, not an AI-coding-usage billing feature, and predates this file's
tracking window regardless. On anomaly/forecasting techniques, Snowflake's
preview-stage anomaly monitors (tag/service-scoped, with an
hourly-consumption-by-service-type breakdown added March 2026) and a BMW
Prophet-based seasonality forecast are the only items found, both
Snowflake/ML-pipeline-shaped rather than suited to this dashboard's simple
SQL z-score approach — not implemented, consistent with prior entries'
treatment of ML-based anomaly detection as out of scope. No commit-worthy
update found this cycle beyond this note.

## Research update - 2026-11-01

Monthly check against this file's last entry (2026-10-25, 7 days prior) — took
a broader/deeper pass than the weekly cadence, searching back for
month-over-month trend pieces and quarterly/annual reports in addition to
individual news items, across all six areas: competitor dashboards (GitHub
Copilot, Cursor, minware, Sourcegraph Cody, Claude Code's own analytics,
ccusage), engineering-intelligence platforms (LinearB, Jellyfish, DX,
Swarmia, SPACE/DORA), AI-coding productivity research, freelance billing
tools (Bonsai, HoneyBook, Dubsado, Ignition/Practice Ignition, AND.co), and
simple anomaly/forecasting techniques.

- **AI-coding productivity research — the most substantive find this
  cycle.** A Harvard Economics study using Jellyfish's engineering-analytics
  data (reported across ~718 firms, covered by
  [InfoQ](https://www.infoq.com/news/2026/10/jellyfish-ai-productivity/),
  [Jellyfish's own research writeup](https://jellyfish.co/blog/harvard-jellyfish-ai-is-making-developers-faster/),
  and [SD Times](https://sdtimes.com/ai/report-ai-productivity-gains-cancelled-out-by-friction-points-in-other-areas-that-slow-developers-down/))
  found AI coding **assistants** raised lines-of-code ~12% and commits ~9%
  with no measurable lift in resolved issues, while AI coding **agents**
  raised code volume ~30% and did lift resolved issues, by ~12% — but in
  both cases the gain is substantially absorbed downstream: PR review time
  rose ~49%, the share of PRs requiring revision roughly doubled, and
  comments-per-PR rose ~35%. This is a materially larger/fresher dataset
  than the LinearB 8.1M-PR study already cited in the 2026-08-23 entry, but
  reaches the same structural conclusion — code review, not code
  generation, is the bottleneck AI shifts work to — which is exactly the
  framing this dashboard's rework-rate/tool-taxonomy proxies (§4) were
  built around. Treat the "718 firms" figure and any attribution of the
  underlying working paper to specific named authors with some caution:
  this session's network access couldn't reach jellyfish.co or sdtimes.com
  directly to verify the primary writeup, so the figures above are
  triangulated across secondary coverage rather than confirmed against
  Jellyfish's own post.
- **Competitor dashboards / industry backdrop**: GitHub's own
  [Octoverse 2026 report](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)
  (28 Oct 2026, GitHub Universe) isn't a dashboard/billing feature, but is
  worth noting as backdrop: commits up ~6x, merged PRs up ~3.9x
  year-over-year (220M merged PRs/month), both inflecting sharply after
  June 2026 — GitHub attributes this to agentic coding. A widely-repeated
  "AI agents now open 40%+ of GitHub PRs" figure, attributed to Satya
  Nadella's Universe keynote via secondary coverage rather than GitHub's
  own post, conflicts with at least one independent third-party estimate
  (~27.6%) — not reliable enough to cite as a number, but the underlying
  trend (explosive agent-driven PR growth in H2 2026) is corroborated by
  GitHub's own commit/push/merge figures above. No new feature shipped by
  GitHub Copilot's impact dashboard, Cursor, minware, Sourcegraph Cody, or
  ccusage beyond what's already recorded (the Sept 2026 feature-engagement
  breakdown remains the latest Copilot change; Cursor's October pricing-tier
  overhaul is a packaging change, not an analytics/billing feature, same
  exclusion basis as prior entries).
- **Engineering-intelligence platforms**: beyond the Harvard/Jellyfish study
  above, no new report from LinearB, DX, or Swarmia found this cycle that
  post-dates 2026-10-25 and adds a materially new metric or finding.
- **Freelance billing tools**: Bonsai, HoneyBook, Dubsado, and
  Ignition/Practice Ignition confirmed still shipped no AI-coding-specific
  billing feature (no AI-work line item, no AI-usage rate card) — unchanged
  from every prior check in this file.
- **Anomaly/forecasting techniques**: nothing new beyond what §5 and prior
  entries already cover.

No other commit-worthy update found this cycle beyond the Harvard/Jellyfish
finding above.

## Research update - 2026-11-01 (weekly)

Weekly check landing the same calendar day as this file's own monthly refresh
above (committed hours earlier, which already searched all six areas back to
2026-10-25). Re-searched competitor dashboards (GitHub Copilot, Cursor,
minware, Claude Code's own analytics, ccusage), engineering-intelligence
platforms (LinearB, Jellyfish, DX, Swarmia), AI-coding productivity research,
and freelance billing tools (Bonsai, HoneyBook, Dubsado, Ignition/Practice
Ignition) for anything dated after that pass. Nothing new: GitHub Copilot's
impact dashboard, Cursor, minware, and ccusage show no changes past the items
already recorded above; no new LinearB/Jellyfish/DX/Swarmia report; the only
productivity-research item surfacing again is the still-unconfirmed Stanford
Denisov-Blanch 100k-developer study already flagged in the 2026-10-25 entry
(a conflicting "~7-9%" figure turned up this time vs. that entry's
"~15-20% net," underscoring it's not yet reliable enough to cite as a
number); and Bonsai/HoneyBook/Dubsado/Ignition confirmed still shipped no
AI-coding-specific billing feature (HoneyBook's and Bonsai's general AI
writing/meeting-prep assistants are not AI-usage billing features). No
commit-worthy update found this cycle beyond this note.

## Research update - 2026-11-08

Weekly check against this file's last entry (2026-11-01, 7 days prior). Searched
all five areas: competitor dashboards (GitHub Copilot's admin surface, Cursor,
minware, Sourcegraph Cody, Claude Code's own analytics/changelog, ccusage),
engineering-intelligence platforms (LinearB, Jellyfish, DX, Swarmia, DORA),
AI-coding productivity research, freelance billing tools (Bonsai, HoneyBook,
Dubsado, Ignition/Practice Ignition), and simple anomaly/forecasting
techniques.

- **Competitor dashboards — two items, one newly-shipped, one previously
  missed.** GitHub's Copilot impact dashboard shipped an **"Industry
  comparison" section** ([github.blog changelog, 22 Oct
  2026](https://github.blog/changelog/2026-10-22-industry-comparisons-in-the-copilot-impact-dashboard)):
  enterprises/orgs opt in, pick a company-size band (e.g. 1–999, 1,000–4,999,
  5,000+) and one of ten industries, and see their agentic-adoption numbers
  benchmarked against an aggregated, anonymized peer cohort (widened to "all
  industries" if their own peer group is too small); comparisons refresh
  daily, aggregates are deleted after 30 days, and the feature is
  dashboard-only (not in the usage-metrics API or NDJSON exports). This
  predates this file's 2026-10-25 and 2026-11-01 entries' own search windows
  but wasn't caught by either — same situation as the Jellyfish report
  flagged late in the 2026-10-04 entry — so it's recorded now rather than
  skipped: it's a genuinely new segmentation axis (peer-cohort benchmarking
  by size+industry) alongside the adoption-phase-cohort and
  per-feature-engagement axes already noted in the 2026-08-23/2026-09-20
  entries, worth remembering if a client/repo "how does your AI usage
  compare" framing ever gets built here. Separately, third-party release
  trackers (not Anthropic's own changelog, which this session's network
  access couldn't reach directly) report **Claude Code v2.1.317** (2 Nov
  2026) added a **gateway admin cost-reporting API** —
  `GET /v1/organizations/analytics/cost`, breaking down historical spend by
  total, per-developer, per-day, or per-IdP-group
  ([ai-tldr.dev](https://ai-tldr.dev/releases/anthropic-claude-code-2-1-317/),
  [havoptic.com](https://www.havoptic.com/r/claude-code-2.1.317)) — directly
  relevant to §1's note on Claude Code's own analytics dashboard, though
  flagged here with lower confidence than usual since it's sourced from
  secondary trackers rather than Anthropic's own release notes.
- **Engineering-intelligence platforms**: no new report from LinearB,
  Jellyfish, DX, or Swarmia this cycle beyond the Harvard/Jellyfish study
  already cited 2026-11-01. A claim that DORA had announced it would skip a
  2026 "State of AI-assisted Software Development" report could not be
  confirmed — dora.dev's own pages still reference a 2026 "ROI of
  AI-assisted Software Development" report (already noted as out-of-window
  in the 2026-09-27 entry) — so not recorded as a finding.
- **AI-coding productivity research**: nothing new. The widely-recirculated
  "741% more code, only 20% more releases" figure traces to the same NBER
  working paper (Demirer/Musolff/Yang) already cited in the 2026-09-13 entry
  as "+180% code generation vs. +36% production releases" — same paper,
  different granular cut (by tool-generation vs. by sync/async-agent type),
  not a new study. A University of Chicago/Cursor-sponsored study ("39% more
  PRs merged" after agent adoption, 24 orgs vs. 8) is dated January 2026 —
  predates this file's entire tracking window, not new. Faros AI's "98% more
  PRs, 91% longer review time" figure traces to its "AI Productivity Paradox
  Report 2025," also out of window.
- **Freelance billing tools**: Bonsai, HoneyBook, Dubsado, and
  Ignition/Practice Ignition confirmed still shipped no AI-coding-specific
  billing feature — unchanged from every prior check in this file.
- **Anomaly/forecasting techniques**: nothing new beyond the
  ARIMA_PLUS/Prophet/Snowflake-ML patterns already covered in the 2026-10-18
  and 2026-10-25 entries — this cycle's search surfaced the same GCP
  BigQuery ML, Databricks system-table, and Snowflake native-anomaly
  approaches, still ML-pipeline-shaped rather than suited to this
  dashboard's simple SQL z-score.

Sources: [GitHub Copilot impact dashboard — industry comparisons](https://github.blog/changelog/2026-10-22-industry-comparisons-in-the-copilot-impact-dashboard), [Claude Code 2.1.317 — gateway cost report and blocking Agent SDK hooks (third-party tracker)](https://ai-tldr.dev/releases/anthropic-claude-code-2-1-317/).

## Research update - 2026-11-15

Weekly check against this file's last entry (2026-11-08, 7 days prior). Searched
all five areas: competitor dashboards (GitHub Copilot's admin surface, Cursor,
minware, Sourcegraph Cody, Claude Code's own analytics/changelog, ccusage),
engineering-intelligence platforms (LinearB, Jellyfish, DX, Swarmia, DORA),
AI-coding productivity research, freelance billing tools (Bonsai, HoneyBook,
Dubsado, Ignition/Practice Ignition), and simple anomaly/forecasting
techniques. Nothing found this cycle post-dates this file's tracking window
and materially updates what's already recorded above.

- **Competitor dashboards**: no change to GitHub Copilot's impact dashboard
  beyond the 22 Oct 2026 industry-comparison section already recorded in the
  2026-11-08 entry. Claude Code shipped v2.1.318 (sign-in expiry warnings,
  repo-free cloud sessions) and v2.1.319 (background MCP tasks, auto-mode
  behavior behind gateways, a `denyInsteadOfPrompting` setting) in early
  November — all CLI/agent-workflow ergonomics, not analytics or billing
  surfaces, so out of scope the same way prior entries excluded similar CLI
  point releases. Cursor's dashboard changes found this week (a cost-detail
  regression, a Models/Other-Models usage-tab split) are dated back to
  May–August 2026, not new. Sourcegraph Cody, minware, and ccusage turned up
  nothing dated after 8 Nov 2026.
- **Engineering-intelligence platforms**: no new report from LinearB,
  Jellyfish, DX, or Swarmia this cycle. A widely-circulated claim that
  Gartner named LinearB, Jellyfish, and Atlassian DX "Leaders" in its first
  Magic Quadrant for Developer Productivity Insight Platforms dates to May
  2026 — predates this file's tracking window, not a new finding.
- **AI-coding productivity research**: nothing new. The Stanford
  Denisov-Blanch study already flagged as unconfirmed in the 2026-10-25 and
  2026-11-01 entries resurfaced again this week with yet another conflicting
  figure (~7-9%, vs. that entry's "~15-20% net" and this file's prior
  "~7-9%" note) — still not reliable enough to cite as a number. METR, the
  Harvard/Jellyfish study, and the NBER "741% more code" paper are the same
  findings already cited in the 2026-08-23, 2026-11-01, and 2026-09-13
  entries respectively, just recirculating.
- **Freelance billing tools**: Bonsai, HoneyBook, Dubsado, and
  Ignition/Practice Ignition confirmed still shipped no AI-coding-specific
  billing feature — unchanged from every prior check in this file.
- **Anomaly/forecasting techniques**: nothing new beyond the ARIMA_PLUS/
  Prophet/Snowflake-native-detector/Databricks-system-table patterns already
  covered in the 2026-10-18 and 2026-10-25 entries.

No commit-worthy update found this cycle beyond this note.

## Research update - 2026-11-22

Weekly check against this file's last entry (2026-11-15, 7 days prior). Searched
all five areas: competitor dashboards (GitHub Copilot's admin surface, Cursor,
minware, Sourcegraph Cody, Claude Code's own analytics/changelog, ccusage),
engineering-intelligence platforms (LinearB, Jellyfish, DX, Swarmia),
AI-coding productivity research, freelance billing tools (Bonsai, HoneyBook,
Dubsado, Ignition/Practice Ignition), and simple anomaly/forecasting
techniques. Nothing found this cycle post-dates this file's tracking window
and materially updates what's already recorded above.

GitHub Copilot's impact dashboard shows no changelog entry past the 22 Oct
2026 industry-comparison section already recorded in the 2026-11-08 entry.
Claude Code's November point releases (v2.1.317's gateway cost-reporting API,
v2.1.318's sign-in-expiry warnings) are the same items already cited in the
2026-11-08 entry; a claimed TechCrunch piece on Anthropic shipping "cost
intelligence tools" (28 Oct 2026) could not be located or verified this
cycle, so it isn't recorded. Cursor, Sourcegraph Cody, minware, and ccusage
turned up no dashboard/billing changes dated after 15 Nov 2026 — the
Cursor cost-detail/usage-tab items surfacing again this week are the same
May–August 2026 changes already dismissed as out-of-window in the 2026-11-15
entry. No new report from LinearB, Jellyfish, DX, or Swarmia this cycle.
On AI-coding productivity research, the NBER "Writing Code vs. Shipping
Code" paper, the METR July-2025/Feb-2026 findings, and a Cui-et-al.-shaped
~4,867-developer tenure field experiment all resurfaced, but each is the
same finding already cited in this file's earlier entries (2026-09-13,
2026-08-23/2026-09-06 respectively), not a new study. Freelance billing
tools (Bonsai, HoneyBook, Dubsado, Ignition/Practice Ignition) confirmed
still shipped no AI-coding-specific billing feature — Ignition's AutoCollect
invoice-import feature is general accounts-receivable automation, not an
AI-usage billing feature. On anomaly/forecasting techniques, this cycle's
search surfaced the same Snowflake native-detector, Databricks system-table,
GCP BigQuery ML (ARIMA_PLUS), and BMW/Prophet patterns already covered in the
2026-10-18/2026-10-25 entries — still ML-pipeline-shaped rather than suited
to this dashboard's simple SQL z-score, so nothing new to adopt.

No commit-worthy update found this cycle beyond this note.

## Research update - 2026-11-29

Weekly check against this file's last entry (2026-11-22, 7 days prior). Searched
all five areas: competitor dashboards (GitHub Copilot's admin surface, Cursor,
minware, Sourcegraph Cody, Claude Code's own analytics/changelog, ccusage),
engineering-intelligence platforms (LinearB, Jellyfish, DX, Swarmia),
AI-coding productivity research, freelance billing tools (Bonsai, HoneyBook,
Dubsado, Ignition/Practice Ignition), and simple anomaly/forecasting
techniques.

- **Engineering-intelligence platforms / AI-coding productivity research —
  one previously-missed report, genuinely relevant to this dashboard's
  cache-cost breakdown.** DX's ["State of AI Impact in Engineering: Q3
  2026"](https://getdx.com/report/state-of-ai-impact-in-engineering-q3-report/)
  report (500+ R&D companies, Jul–Sep 2026 data, published 14 Oct 2026 per
  [DX's own announcement](https://getdx.com/news/new-dx-data-finds-94-of-ai-token-usage-is-re-reading-existing-context/))
  slipped past six consecutive weekly checks (2026-10-18 through 2026-11-22)
  despite predating all of them — same situation as the Jellyfish report
  caught late in the 2026-11-08 entry and the GitHub industry-comparison
  feature caught late in that same entry. Its headline finding: **94% of AI
  token usage goes to re-reading existing context rather than generating new
  code** — directly relevant to this dashboard's cache-cost breakdown (input/
  output/cache-write/cache-read as separate components, per the "what got
  built" summary above), since it's independent confirmation that the
  cache-read line is the dominant cost driver in real AI-coding workloads,
  not a minor technical footnote. The report also found organizations with
  the highest AI-code volume waited **105% longer for a first PR review**
  than those with the lowest — the same review-bottleneck shape already
  documented via LinearB/Harvard-Jellyfish in §4 and the 2026-08-23/2026-11-01
  entries, now with a different metric (review wait time, not review
  duration or revision rate) — and that total AI spend growth decelerated to
  106% quarter-over-quarter (down from 342% the prior quarter) even as token
  volume kept climbing, via its "TrueThroughput" complexity-weighted PR
  metric growing only 19.0% Q2→Q3, the first dip below a ~20–22%/quarter band
  held for a full year. None of this changes any formula already implemented
  (§5's anomaly/forecast approach is unaffected), but the 94%-re-reading
  figure is worth keeping in mind if this dashboard's cache-cost presentation
  or copy ever gets revisited — it's a case for making the cache-read cost
  line more prominent, not less.
- **Competitor dashboards**: no change to GitHub Copilot's impact dashboard
  beyond the 22 Oct 2026 industry-comparison section already recorded in the
  2026-11-08 entry. Cursor, Sourcegraph Cody, minware, and ccusage turned up
  no dashboard/billing changes dated after 22 Nov 2026. Claude Code's
  changelog shows only version-number inconsistencies across third-party
  trackers (conflicting reports of v2.1.321/322/325) with no new
  analytics/billing-relevant feature beyond the v2.1.317 gateway cost-report
  endpoint already cited in the 2026-11-08 entry.
- **LinearB / Jellyfish / Swarmia**: no new report this cycle. A Cortex
  "Engineering in the Age of AI: 2026 Benchmark Report" (incidents-per-PR
  +23.5%, change-failure-rate +30%) looked promising on first read but its
  own webinar recap is dated 27 Jan 2026 — well before this file's tracking
  window, not new, and the same shape of finding (quality cost shifting
  downstream) is already covered via LinearB/Harvard-Jellyfish in §4.
- **Freelance billing tools**: Bonsai, HoneyBook, Dubsado, and
  Ignition/Practice Ignition confirmed still shipped no AI-coding-specific
  billing feature.
- **Anomaly/forecasting techniques**: nothing new beyond the ARIMA_PLUS/
  Prophet/Snowflake-native-detector/Databricks-system-table patterns already
  covered in prior entries.

Sources: [DX — State of AI Impact in Engineering: Q3 2026 report](https://getdx.com/report/state-of-ai-impact-in-engineering-q3-report/), [DX — new data finds 94% of AI token usage is re-reading existing context](https://getdx.com/news/new-dx-data-finds-94-of-ai-token-usage-is-re-reading-existing-context/), [Cortex — Engineering in the Age of AI: 2026 Benchmark Report](https://www.cortex.io/report/engineering-in-the-age-of-ai-2026-benchmark-report).

Weekly check against this file's last entry (2026-11-15, 7 days prior). Searched
all five areas: competitor dashboards (GitHub Copilot's admin surface, Cursor,
minware, Sourcegraph Cody, Claude Code's own analytics/changelog, ccusage),
engineering-intelligence platforms (LinearB, Jellyfish, DX, Swarmia),
AI-coding productivity research, freelance billing tools (Bonsai, HoneyBook,
Dubsado, Ignition/Practice Ignition), and simple anomaly/forecasting
techniques. Nothing found this cycle post-dates this file's tracking window
and materially updates what's already recorded above.

GitHub Copilot's impact dashboard shows no changelog entry past the 22 Oct
2026 industry-comparison section already recorded in the 2026-11-08 entry.
Claude Code's November point releases (v2.1.317's gateway cost-reporting API,
v2.1.318's sign-in-expiry warnings) are the same items already cited in the
2026-11-08 entry; a claimed TechCrunch piece on Anthropic shipping "cost
intelligence tools" (28 Oct 2026) could not be located or verified this
cycle, so it isn't recorded. Cursor, Sourcegraph Cody, minware, and ccusage
turned up no dashboard/billing changes dated after 15 Nov 2026 — the
Cursor cost-detail/usage-tab items surfacing again this week are the same
May–August 2026 changes already dismissed as out-of-window in the 2026-11-15
entry. No new report from LinearB, Jellyfish, DX, or Swarmia this cycle.
On AI-coding productivity research, the NBER "Writing Code vs. Shipping
Code" paper, the METR July-2025/Feb-2026 findings, and a Cui-et-al.-shaped
~4,867-developer tenure field experiment all resurfaced, but each is the
same finding already cited in this file's earlier entries (2026-09-13,
2026-08-23/2026-09-06 respectively), not a new study. Freelance billing
tools (Bonsai, HoneyBook, Dubsado, Ignition/Practice Ignition) confirmed
still shipped no AI-coding-specific billing feature — Ignition's AutoCollect
invoice-import feature is general accounts-receivable automation, not an
AI-usage billing feature. On anomaly/forecasting techniques, this cycle's
search surfaced the same Snowflake native-detector, Databricks system-table,
GCP BigQuery ML (ARIMA_PLUS), and BMW/Prophet patterns already covered in the
2026-10-18/2026-10-25 entries — still ML-pipeline-shaped rather than suited
to this dashboard's simple SQL z-score, so nothing new to adopt.

No commit-worthy update found this cycle beyond this note.

## Research update - 2026-12-01

Monthly check against this file's last entry (2026-11-29, 2 days prior) — took a
broader/deeper pass than the weekly cadence given the short gap, searching back
for month-over-month trend pieces and quarterly/industry roundups in addition to
individual news items, across competitor dashboards (GitHub Copilot's admin
surface, Cursor, minware, Sourcegraph Cody, Claude Code's own analytics/
changelog, ccusage), engineering-intelligence platforms (LinearB, Jellyfish, DX,
Swarmia), AI-coding productivity research, freelance billing tools (Bonsai,
HoneyBook, Dubsado, Ignition/Practice Ignition, AND.co), simple
anomaly/forecasting techniques, and — not re-checked explicitly since the
original 2026-08-03/04 pass — consulting billing conventions and AI-billing
ethics/disclosure norms.

- **Consulting billing conventions / AI-billing ethics — the one genuinely new
  item this cycle.** The New York State Bar Association's House of Delegates
  formally adopted **"Legal Ethics Guidelines for Lawyers' Use of Artificial
  Intelligence"** on 31 Oct 2026, per
  [FindLaw](https://www.findlaw.com/legalblogs/technologist/new-york-bar-issues-ai-guidelines-on-billing-confidentiality-and-court-filings)
  and the [NYSBA guidelines PDF itself](https://nysba.org/wp-content/uploads/2026/10/APPROVED-REPORT-AIETC-Ethics-Guidelines-2026-10-23-11AM-V7-FINAL-with-comments.pdf).
  On billing specifically, it treats the general cost of acquiring/maintaining
  AI tools as ordinary firm overhead, confirms lawyers cannot bill for time
  *saved* by AI (only time actually spent), and requires disclosure when
  AI-related expenses are charged to a specific client matter. This is the
  same substance as §3's existing ABA Op. 512 / Minnesota Lawyer / My Shingle
  citations (bill actual time, not a pre-AI benchmark; disclose AI use rather
  than discount fees for speed; keep tool-cost pass-through as its own line),
  now reinforced by a formal state-bar-adopted guideline rather than an
  opinion piece or single-state-bar ethics committee letter — worth noting as
  the clearest authoritative confirmation yet of the billing posture this
  dashboard already assumes (AI-usage provenance stays in the internal/audit
  layer, tool costs aren't a separate client-facing line unless the
  engagement calls for it). Texas's bar ethics committee reached the same
  no-billing-for-time-saved conclusion separately, per the same search pass,
  but with less specificity on how to account for AI use in invoices.
- **Freelance billing tools**: Ignition announced **WIP Billing and
  Integrated Time** on 19 Oct 2026
  ([ignitionapp.com](https://www.ignitionapp.com/news/ignition-expands-how-firms-bill-and-get-paid-with-more-than-15-5-billion-in-revenue-now-earned-through-the-platform))
  — billable/non-billable time capture against a client/service/work type,
  WIP review, and normalized time sync from Karbon/Financial Cents/QuickBooks
  Time/XPM for firms that track time elsewhere. General WIP/time-billing
  automation, not an AI-usage line item or AI-effort rate card — same
  conclusion as every prior check in this file (Bonsai, HoneyBook, Dubsado,
  and Ignition/Practice Ignition still confirmed to have shipped no
  AI-coding-specific billing feature).
- **Competitor dashboards**: no change to GitHub Copilot's impact dashboard
  beyond the 22 Oct 2026 industry-comparison section already recorded in the
  2026-11-08 entry; Claude Code's changelog shows no dated entry past 10 Nov
  2026 and no new analytics/billing feature beyond the v2.1.317 gateway
  cost-report endpoint already cited. Cursor, Sourcegraph Cody, minware, and
  ccusage turned up no dashboard/billing changes dated after 22 Nov 2026.
- **Engineering-intelligence platforms**: no new report from LinearB,
  Jellyfish, DX, or Swarmia this cycle beyond what's already cited.
- **AI-coding productivity research**: nothing new and verifiable. A dev.to
  opinion piece citing a "Q3 2026" study claiming 21.7% lower sprint velocity
  with AI assistants cites no locatable primary source and isn't reliable
  enough to record. The NBER "Writing Code vs. Shipping Code" paper and the
  METR RCT are the same findings already cited in earlier entries.
- **Anomaly/forecasting techniques**: nothing new beyond the z-score/rolling-
  average-multiplier and ARIMA_PLUS/Prophet/Snowflake-native patterns already
  covered — a DEV Community write-up on API-cost anomaly detection and a
  Metabase cost-anomaly-dashboard guide both just restate the same
  z-score-over-a-daily-rollup approach §5 already implements.

Sources: [NYSBA — Legal Ethics Guidelines for Lawyers' Use of Artificial Intelligence (adopted 31 Oct 2026)](https://nysba.org/wp-content/uploads/2026/10/APPROVED-REPORT-AIETC-Ethics-Guidelines-2026-10-23-11AM-V7-FINAL-with-comments.pdf), [FindLaw — New York bar issues AI guidelines on billing, confidentiality and court filings](https://www.findlaw.com/legalblogs/technologist/new-york-bar-issues-ai-guidelines-on-billing-confidentiality-and-court-filings), [Ignition — expands how firms bill and get paid (WIP Billing and Integrated Time, 19 Oct 2026)](https://www.ignitionapp.com/news/ignition-expands-how-firms-bill-and-get-paid-with-more-than-15-5-billion-in-revenue-now-earned-through-the-platform).

## Research update - 2026-12-06

Weekly check against this file's last entry (2026-12-01, 5 days prior). Searched
all five areas: competitor dashboards (GitHub Copilot's admin surface, Cursor,
minware, Sourcegraph Cody, Claude Code's own analytics/changelog, ccusage),
engineering-intelligence platforms (LinearB, Jellyfish, DX, Swarmia, SPACE/DORA),
AI-coding productivity research, freelance billing tools (Bonsai, HoneyBook,
Dubsado, Ignition/Practice Ignition), and simple anomaly/forecasting techniques.

- **Competitor dashboards — two previously-missed items, both predating this
  file's tracking window but never recorded, same situation as the
  DX/Jellyfish/GitHub items caught late in earlier entries.** First, and most
  directly relevant to §1's note on Claude Code's own analytics dashboard:
  Anthropic's **"More visibility and control over Claude spend for admins"**
  update went GA on 2 Jul 2026
  ([claude.com changelog](https://claude.com/changelog/enterprise-spend-analytics-and-alerts);
  [announcement article](https://claude.com/blog/giving-admins-more-visibility-and-control-over-claude-usage-and-spend)).
  For Enterprise accounts, Claude Code's admin console gained a **"value"
  tab** that estimates productivity gains, cost per commit, and annual value
  alongside a **"usage" tab** breaking down cost by SCIM group and by user
  (output metrics — artifacts created, files edited, skills/connectors used —
  shown next to cost, filterable by date/team/product/model), a
  natural-language query box ("which teams increased usage this month") with
  chart export, and spend alerts (admins notified at 75%/90% of an org spend
  limit; users alerted at 75%/95% and can request an increase in-app). This
  is Anthropic's own first-party answer to exactly the kind of
  cost-vs-productivity framing this dashboard builds from local JSONL logs —
  worth remembering as the closest thing to a "built-in competitor," even
  though it's Enterprise-only and server-side (no equivalent for individual
  Pro/Max/Ultra users, who are this dashboard's actual target). Second,
  smaller: GitHub's Copilot impact dashboard added **Copilot Chat and VS Code
  Agent window usage** to its per-feature engagement chart on 6 Nov 2026,
  renaming the "Passive users" adoption cohort to "Chat-first users" (adoption
  phases otherwise unchanged) — a continuation of the per-feature-engagement
  axis already noted in the 2026-09-20 entry, not a new segmentation
  approach, so recorded here only for completeness
  ([github.blog changelog](https://github.blog/changelog/2026-11-06-copilot-impact-dashboard-adds-chat-and-vs-code-agent-usage)).
  Beyond these two, Cursor, minware, Sourcegraph Cody, and ccusage turned up
  no dashboard/billing changes dated after 22 Nov 2026, and Claude Code's CLI
  changelog shows only v2.1.333/334 (30 Nov–1 Dec 2026), which changed the
  autocompaction threshold on 1M-context models — no analytics/billing
  relevance.
- **Engineering-intelligence platforms**: no new report from LinearB,
  Jellyfish, DX, or Swarmia this cycle. SPACE/DORA searches surfaced only
  vendor commentary pairing the two frameworks for AI-era measurement and a
  reference to DX Core 4 (announced 16 Apr 2026, already outside any
  plausible "new" window) — no actual new framework or dated report.
- **AI-coding productivity research**: nothing new. The Google 96-engineer
  trial, an open-source-maintainer RCT, the Anthropic skill-formation study,
  and a 151-participant maintainability trial all resurfaced, but each is
  either already cited in this file's earlier entries or (for the
  open-source RCT, sourced only to a LinkedIn summary) not reliable enough
  to add.
- **Freelance billing tools**: Bonsai, HoneyBook, Dubsado, and
  Ignition/Practice Ignition confirmed still shipped no AI-coding-specific
  billing feature since the Ignition WIP-billing item already recorded
  2026-12-01.
- **Anomaly/forecasting techniques**: nothing new beyond the
  z-score/rolling-average and Snowflake-ANOMALY_DETECTION/BigQuery-ARIMA_PLUS/
  Oracle-DBMS_DATA_MINING patterns already covered in prior entries — all
  still platform-specific ML pipelines, not a fit for this dashboard's plain
  SQL approach.

Sources: [Claude — More visibility and control over Claude spend for admins (changelog, GA 2 Jul 2026)](https://claude.com/changelog/enterprise-spend-analytics-and-alerts), [Claude — Giving admins more visibility and control over Claude spend](https://claude.com/blog/giving-admins-more-visibility-and-control-over-claude-usage-and-spend), [GitHub — Copilot impact dashboard adds chat and VS Code agent usage (6 Nov 2026)](https://github.blog/changelog/2026-11-06-copilot-impact-dashboard-adds-chat-and-vs-code-agent-usage).

## Research update - 2026-12-13

Weekly check against this file's last entry (2026-12-06, 7 days prior). Searched
all five areas: competitor dashboards (GitHub Copilot's admin surface, Cursor,
minware, Sourcegraph Cody, Claude Code's own analytics/changelog, ccusage),
engineering-intelligence platforms (LinearB, Jellyfish, DX, Swarmia, SPACE/DORA),
AI-coding productivity research, freelance billing tools (Bonsai, HoneyBook,
Dubsado, Ignition/Practice Ignition), and simple anomaly/forecasting techniques.
Nothing found this cycle post-dates this file's tracking window and materially
updates what's already recorded above.

GitHub Copilot's impact dashboard shows no changelog entry past the 6 Nov 2026
chat/VS-Code-agent-usage addition already recorded in the 2026-12-06 entry.
Cursor, Sourcegraph Cody (renamed/merged into "Sourcegraph Analytics," already
reflected by prior entries), minware, and ccusage turned up no dashboard/billing
changes dated after 6 Dec 2026 — ccusage shipped a v20 Rust-core rewrite and
broadened multi-agent support (Codex, Gemini CLI, Copilot CLI, and others) at
some point this year, but that's a performance/compatibility change, not a new
billing or dashboard feature, and no date in this session's search results
placed it inside this file's tracking window regardless. Claude Code's CLI
changelog shows only point releases (v2.1.333/334, v2.1.340/341, 1–9 Dec 2026) —
sandboxed-credential isolation, a custom-header helper for gateway auth, and
MCP sign-in port handling — all CLI/agent-workflow ergonomics, not
analytics/billing surfaces, same exclusion basis as every prior entry's
treatment of CLI point releases. No new report from LinearB, Jellyfish, DX, or
Swarmia this cycle, and no new SPACE/DORA publication. On AI-coding
productivity research, the Harvard/Jellyfish study already cited in the
2026-11-01 entry resurfaced with named authors (Fiona Chen and James Stratton)
and an apparent 7 Nov 2026 revision — but secondary coverage disagrees sharply
on the dataset (445 million vs. ~300 million work events, 655 vs. 700+ firms,
Jan 2021–Aug 2026 vs. Jan 2021–Mar 2026) and on the headline figures (30%/20%/23%
lift in LOC/commits/PRs in one summary vs. the 2026-11-01 entry's own
12%/9%/30%/12% split by assistant-vs-agent) — not reliable enough to update or
restate what's already recorded, consistent with this file's standing practice
of declining to cite a finding until its primary source and numbers settle.
The NBER "Writing Code vs. Shipping Code" paper surfaced again as background
corroboration of the same review-bottleneck shape, not as a new study.
Freelance billing tools (Bonsai, HoneyBook, Dubsado, Ignition/Practice
Ignition) confirmed still shipped no AI-coding-specific billing feature.
On anomaly/forecasting techniques, this cycle's search surfaced the same
BMW/Prophet-with-confidence-interval pattern already covered in the
2026-10-25 entry, plus generic rolling-mean/z-score and "increase-only
alerting" guidance that restates rather than extends what §5 already
implements — nothing new to adopt.

No commit-worthy update found this cycle beyond this note.
