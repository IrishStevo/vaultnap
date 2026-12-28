# Repository assistant guidance

Read the latest [AI Repo Framework](https://github.com/IrishStevo/ai-repo-framework) first, then [README.md](README.md), [docs/PROJECT_STATE.md](docs/PROJECT_STATE.md), all active project documentation and the [game catalog](games/README.md). The framework governs general repository work; this file contains VaultNap-specific operational guidance.

VaultNap's `Update games` is the owner's explicit authorization to validate and commit each run directly to `main`, then verify the complete remote tree. Prefer a single atomic, expected-head, fast-forward-only commit under the framework. ZIP delivery is a fallback if direct publication is unavailable: report the blocker and obtain owner approval before creating a ZIP, or deliver a ZIP when explicitly requested instead. Discussion, discovery, and individual game approvals alone do not authorize repository writes. Queue other individually approved changes in [Pending updates](docs/PROJECT_STATE.md#pending-updates). For named commands, see [Update games](docs/UPDATE_GAMES.md) (maintenance of existing entries) and [Find new games](docs/FIND_NEW_GAMES.md) (discovery of new candidates; seek owner approval before adding).

Keep the game list free of development and process notes; use the project state for handoff details. For every `Update games`, report section moves, popularity-star gains/losses and `n/a` transitions, and all changed Early Access `Start`/`Est. End` and Coming Soon `When` dates in chat; omit routine review fluctuations. See [UPDATE_GAMES.md §6](docs/UPDATE_GAMES.md#6-in-chat-summary-of-meaningful-changes-owners-standing-preference).

## Efficient repository updates

1. Use the GitHub connector as the first-choice source for current repository files; fetch once and in parallel where practical, record blob SHAs, and reuse fetched results. Direct shell/Python downloads are not a prerequisite (October 26, 2026 direct DNS failures were avoided with the connector).
2. Reuse local files only when their Git blob hashes match the latest remote tree. For raw bytes, the Git blob SHA is `sha1(b"blob " + str(len(data)).encode() + b"\0" + data)`.
3. Make focused edits to the required game rows, instructions or supporting notes. Keep unrelated content intact.
4. Validate the affected game data: for `Update games`, check exact-count sorting, review/popularity snapshot consistency, dates, section membership and Played preservation. Follow the framework for repository delivery and verification.
5. Handle ordinary unavailable game facts and source age gates using the runbooks: retain existing verified values or mark `n/a` as instructed; do not invent data.
