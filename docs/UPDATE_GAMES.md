# Update games — repeatable maintenance command

When the owner says **“Update games”**, complete the following workflow using the latest `README.md`, `games/README.md`, and `docs/PROJECT_STATE.md` from `IrishStevo/vaultnap`. Do not ask the user to repeat the steps. Follow the latest [AI Repo Framework](https://github.com/IrishStevo/ai-repo-framework). **Every `Update games` invocation is explicit authorization to commit the validated result directly to `main` and verify the complete remote repository**, without requiring an additional request. A complete repository ZIP is a fallback only when direct publication is unavailable and the owner approves ZIP delivery, or when the owner explicitly requests a ZIP instead.

**Scope boundary:** `Update games` maintains **existing** game entries and may move already listed games between candidate sections when their verified release status changes. It does **not** search for new candidates. **Exception:** apply individual games that the owner already explicitly approved and queued in the project state’s Pending updates section, including approved Played transfers, during the next Update games run. Verify the latest data and deduplicate, then clear completed queue entries. Unapproved game discovery belongs to the separate [`Find new games`](FIND_NEW_GAMES.md) command, which requests owner approval before additions.

## 0. Apply owner-approved pending items

- Check the project state Pending updates section first. Approved pending game additions are not new discovery; verify current release state, review totals and links, add to the appropriate section, and reconcile the active and historical snapshot records. Process pending Played transfers with the owner-specified Who/When. Do not assume a queued change has not already been committed: deduplicate first.
- Record the outcome in PROJECT_STATE.md and clear completed queued items there. Individual-game discussions queue approved changes without a repository write or ZIP. **Every `Update games` run applies queued changes and delivers the update under the framework.**
- The owner may explicitly request only application of queued changes or a documentation update. In that case, apply the approved items and reconcile the affected snapshot without claiming all existing games were freshly reviewed. Reserve the **complete** review/timeline maintenance workflow for an actual **Update games** command.

## 1. Steam reviews: Possible Games and Early Access

1. Extract Steam app IDs from each existing game URL. Look up **all-time** Steam user-review positive percentage and underlying **exact review count**, preferring the **English-language** all-time review summary when separately exposed; otherwise use the all-time overall summary. Do **not** substitute Recent Reviews (past 30 days), a lifetime purchase or player count, or a stale secondary website number. Use the Steam listing and record when a figure is from a recently indexed Steam page because an age gate prevents direct reading. If a current number cannot be reliably verified, keep the existing value and flag the gap; do not fabricate one.
2. Show the original integer count if **below 1,000**; for **1,000 and above**, express thousands to **one decimal** using normal **half-up rounding**, including e.g. `1,250 → 1.3k` and `1,000 → 1.0k`.
3. Sort **each** updated review-bearing section by **positive Percent descending**, then **underlying exact review count descending** for percentage ties. Never use the abbreviated `k` value to break ties. Store the exact totals in `docs/REVIEW_SNAPSHOT.md` for future audits and re-sorting; its active table must have one matching entry per active review-bearing game.
4. Update each section's review snapshot date in its explanatory line. Preserve `Game` links, Quick Descriptions, all Early Access Start/Est. End values, and unrelated columns except for changes independently established in later steps.

## 1a. Independent Steam player-activity popularity (Possible Games and Early Access)

1. Use Steam Charts’ app-specific [30-day average concurrent players](https://steamcharts.com/) as the **Popularity** metric, with SteamDB as an optional corroborating source. Do not use current players, 24-hour/all-time peak, review count, or review percent as a substitute for the 30-day average. Beware launcher/hub app IDs with multiple games.
2. Assign 0–3 stars using raw average players: `☆☆☆` under 100; `★☆☆` 100–999.99; `★★☆` 1,000–9,999.99; `★★★` 10,000+. Use `n/a` if a reliable app-specific average is not accessible or the source is too stale (over 30 days); never confuse unavailable with zero.
3. Check every current Possible Games and Early Access title on each `Update games` run, update `Popularity` and the matching record in [`POPULARITY_SNAPSHOT.md`](POPULARITY_SNAPSHOT.md) (exact 30-day mean, source, retrieval/check date, and caveats), and preserve prior observations when a game cannot be refreshed while **clearly** marking unverified current popularity `n/a`.
4. **Do not change row order for activity changes.** Existing review Percent / exact-Count sorting remains authoritative. Do not include Coming Soon or Played in the activity snapshot.

## 2. Early Access timelines and status

- Verify each title's current status and **actual Steam Early Access launch date** (`Start`) against Steam or an official announcement. Distinguish this from its eventual 1.0 release date.
- `Est. End` represents the latest developer/publisher-stated 1.0 timing (specific date, month, quarter, season, or year). Where the developer specifies an expected Early Access *duration*, derive only a justifiable broad period from the confirmed Start. For any range, show **only the later/upper end**. Leave `n/a` for absent, expired, minimum-only or unreliable targets. Do not add `(est.)`/`(planned)` suffixes to the reader-facing table; document source, underlying range, certainty and inference in `docs/PROJECT_STATE.md`.
- If a title left Early Access for full release, move it to **Possible Games** and insert it into the rating/count sort using the retained or newly refreshed review metrics. Do not duplicate entries. Do not move games merely because they are already playable in Early Access.

## 3. Coming Soon release dates

- Check Steam and official developer/publisher updates for each game's **first public release**; private tests, betas, demos, and limited preorder access do **not** qualify.
- Show a concise exact date or developer-stated period in `When`, and use the **latest endpoint** of a published range. When first public release is explicitly planned as Early Access, prepend `EA ` (e.g. `EA Feb 8, 2027`, `EA Late 2027`); otherwise do not. If no current release period is confirmed, use `n/a`, **not** `EA n/a`. Prefer official worldwide dates to regional Steam unlock dates; document discrepancies.
- Sort **soonest first** by underlying calendar date/period, ignoring the `EA ` prefix; `n/a` rows must come **last, alphabetical by game title**. Compare coarse periods by the *end* of that period without pretending to know an exact day in the displayed table. Preserve the prior relative order for exact ties.
- If a Coming Soon game has actually entered Early Access or fully released, verify its status and move it to the appropriate table **only with source-supported review fields**; never make up missing ratings. Document any exception where review fields cannot be established.
- **Respect intentional exclusions and declined suggestions:** Do not reintroduce games the owner deliberately removed or re-suggest discovery titles the owner declined, even if Steam review numbers, release status, or multiplayer features change. Read both exclusion decisions in `docs/PROJECT_STATE.md` first; restoration requires an explicit owner request. Historical `docs/REVIEW_SNAPSHOT.md` rows are not candidate-list membership.

## 4. Preserve historical Played data

- Preserve all `Played` Game, Who, When values, Steam links and existing ordering (When newest first, alphabetical ties) unless the user explicitly requests a Played change. Do not refresh Played reviews or infer historical play dates.

## 5. Documentation, direct commit and handoff

- Reconcile the **active** `docs/POPULARITY_SNAPSHOT.md` activity rows (exact or `n/a`, source link, and current stars) and **active** `docs/REVIEW_SNAPSHOT.md` rows with every current Possible Games and Early Access title (app ID, section, percentage, exact count, source scope and check date). Preserve removed titles and owner-approved Played transfers in separate historical-only sections; transfers are not exclusions. If some source figures were not refreshed, retain their original per-row check dates and access caveats; never claim a uniform refresh date for mixed observations. Update `docs/PROJECT_STATE.md` with the run date, date/status findings, notable review-score movements, any transfers and remaining uncertainties.
- Keep the canonical `games/README.md` clean and reader-facing. Keep the top-level ChatGPT Instructions and this runbook correct as workflow preferences change.
- Deliver each `Update games` run under the latest [AI Repo Framework](https://github.com/IrishStevo/ai-repo-framework); see [AGENTS.md](../AGENTS.md) for VaultNap-specific validation. Record the starting SHA and validate the complete expected file inventory, blob fingerprints, Git modes and catalog/snapshot consistency. Publish all changes in one atomic commit to `main` using an expected-head, fast-forward-only update; recheck the baseline immediately before advancing the branch. Never force push, overwrite concurrent changes or resolve conflicts automatically. After publication, verify the commit and the entire remote tree against the expected result, and report the commit message, link and validation results. If publication or verification fails, stop and report it. If direct publication is unavailable, offer a complete repository ZIP and generate it only upon the owner's approval; if explicitly requested instead of a commit, provide the complete validated ZIP and baseline-checked deployment command under the framework.

## 6. In-chat summary of meaningful changes (owner's standing preference)

Every **`Update games`** command must deliver a concise change report **in chat alongside the verified commit link, commit message and validation results (or the approved fallback ZIP, suggested commit message and terminal command block)**, using the prior catalog/snapshots as the before-state and the newly prepared files as the after-state. Focus on:

1. **Section membership:** games moving among Possible Games, Early Access and Coming Soon; approved additions/removals; and explicit Played transfers if any. Show the old → new section and why.
2. **Popularity star movements:** separately list each game gaining or losing stars (old → new), using the 30-day player averages when available, and changes to/from `n/a` as data-availability changes rather than real population changes.
3. **Early Access dates:** show **changes** to `Start` or `Est. End` (old → new) for existing titles, with any meaningful new developer target, delay or expiration. Do not list every unchanged EA date.
4. **Coming Soon dates:** show **changes** to `When` (old → new), including new/withdrawn targets and Early Access prefixes, plus important official announcements. Do not list unchanged release dates.

Do **not** clutter the report with routine changes to review percentages, review counts, or raw player averages that stay in the same popularity band. Clearly distinguish verified changes, historical data gaps, and newly added games with no prior comparison. A separately authorized `Find new games` approved-addition update need not perform a full `Update games` refresh.
