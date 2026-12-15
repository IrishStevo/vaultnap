# Repository assistant guidance

The owner replaced the golden rules on December 14, 2026 for all repository-backed projects. The authoritative rules are in [README.md](README.md#chatgpt-instructions). VaultNap’s `Update games` remains explicit standing authorization to package each run; other small changes wait for an explicit ZIP request. Keep the new-chat prompt brief.

Follow the current [ChatGPT Instructions](README.md#chatgpt-instructions) in the repository's root README, then review [project context](docs/PROJECT_CONTEXT.md) and the [game list](games/README.md).

**Read-only GitHub and connected services:** Never mutate them. Only the owner applies changes, commits and pushes. Every authorized ZIP contains every repository file, changed and unchanged, with original relative paths, an appropriate commit message and a single copyable terminal command block. See the delivery and verification procedure below.

For named commands, see `docs/UPDATE_GAMES.md` (maintenance of existing entries) and `docs/FIND_NEW_GAMES.md` (discovery of new candidates; seek owner approval before adding).

Keep the game list free of development and process notes; use `docs/PROJECT_CONTEXT.md` for handoff details. For every `Update games`, **report in chat** section moves, popularity-star gains/losses and `n/a` transitions, and all **changed** Early Access `Start`/`Est. End` and Coming Soon `When` dates; omit routine review fluctuations. See `docs/UPDATE_GAMES.md` §6.

## Efficient repository updates

1. **Use the read-only GitHub connector by default; fetch once and in parallel:** Read the current GitHub documentation with the connector at the start, record blob SHAs, and reuse those fetched results. Do not repeatedly fetch unchanged files or attempt direct container downloads as a prerequisite.
2. **Reuse verified local copies:** If a working-directory file's Git blob SHA matches the latest remote GitHub SHA, copy it directly instead of reconstructing it from output chunks. If they disagree, refetch the changed file before editing.
3. **Make focused edits:** Change only the rows, instructions, or supporting notes that the task requires. Keep all other text and unchanged documents byte-for-byte intact.
4. **Validate proportionally:** Check relevant content changes and links; for `Update games`, check review/popularity snapshot consistency, exact-count sorting, dates, section membership and Played preservation. Every ZIP must pass the full inventory, fingerprint, Git mode, permission and test-extraction checks below, even for documentation-only changes.
5. **Package automatically for `Update games`:** Each run authorizes a complete ZIP, commit message and terminal command block. Other tasks require express packaging authorization. Never write to GitHub or connected services.

## Default GitHub connector workflow and offline ZIP packaging

**Default approach for every repository task:** Read the latest authoritative GitHub content using the available **read-only GitHub connector** (such as `fetch_file`) and record Git blob SHAs. Do not first try direct shell/Python downloads of `raw.githubusercontent.com` or GitHub archives. Those downloads are optional, not a prerequisite or a preferred first step. Never use GitHub write, commit, push, or PR actions.

**Why:** On October 26, 2026, direct requests from the file-building environment failed with DNS/network restrictions while the GitHub connector continued to work. A failed direct download does **not** mean GitHub content is unavailable or that local ZIP creation is impossible. Do not repeatedly retry a failing network path.

1. **Read from the source of truth.** Use the read-only GitHub connector as the primary access route, reading current repository instructions and documentation and recording each blob SHA. Check the latest GitHub version on each new task, even when a local archive is available.
2. **Reuse existing verified local bytes.** Check whether the working directory or a ZIP produced earlier in this conversation already contains each current file. Verify every candidate's Git blob SHA against the *current* GitHub connector result, not just its filename or prior date. The SHA for raw bytes is `sha1(b"blob " + str(len(data)).encode() + b"\0" + data)`. If a SHA matches, safely reuse those bytes without another download. If it differs, obtain the new bytes via the read-only connector.
3. **Stop on file-transfer blockers.** If current files cannot be made available in the local working environment by a straightforward supported method, **stop and tell the owner**. Ask them to upload a current repository ZIP rather than attempting custom encoding, multi-part transfers, repeated failed downloads, or other elaborate bridges. After an upload, verify file integrity and compare to the latest read-only GitHub blob SHAs.
4. **Make a complete ZIP offline** after every `Update games` run or an express packaging request. Include every repository file, with original relative paths, correct Unix permission metadata and unchanged bytes/modes. Follow the complete validation procedure below.
5. **Only report ZIP success after verification.** Confirm the exact download path and all mandatory validation checks. Stop and ask the owner for assistance if current source bytes or required validation are technically blocked.

## ZIP delivery and post-push verification

1. **Baseline:** Read the latest complete GitHub tree (including every file's path, blob SHA and Git mode; confirm the listing is not truncated). Verify the source inventory and file bytes against it before editing. If the owner-supplied ZIP lacks Unix modes, use the verified remote modes as authority. Do not include `.git` or unrelated files.
2. **Expected result:** Identify intended additions, edits and any expressly approved removals; the expected inventory must retain every other current file. Compare all expected file fingerprints and modes against the baseline, ensuring unchanged files remain byte-for-byte and mode-for-mode identical. Preserve normal regular files as `0644` (Git `100644`) and executables as `0755` (Git `100755`); preserve other tracked types correctly or stop if unsupported. Do not silently remove files; merge extraction never deletes existing files. Retain the complete expected path/blob/mode manifest or equivalent Git tree fingerprint for post-push verification, and include the expected tree fingerprint in chat when available.
3. **Archive validation:** Store Unix permission metadata for every file. Verify archive inventory against the expected inventory, reject duplicate/unsafe paths, validate member fingerprints, modes and ZIP integrity, and perform an actual test extraction using a permission-preserving extractor into a fresh temporary directory. Check the extracted complete file inventory, readable contents, fingerprints and exact permission bits. A successful integrity test alone does not qualify. Stop and report genuine failures rather than devising complex workarounds.
4. **Delivery:** Link the verified complete ZIP and provide the suggested commit message plus one copyable terminal command block with the actual filename and shell-quoted message, assuming the owner is already at the repository root with a clean working tree and the ZIP in `~/Downloads`. Use `&&` between each command. For example (replace placeholders with the actual archive name and message):

   ```sh
   unzip -o "$HOME/Downloads/actual-filename.zip" &&
   git add -A &&
   git commit -m "Appropriate commit message" &&
   git push &&
   rm -- "$HOME/Downloads/actual-filename.zip"
   ```

   Extract into the current directory without deleting existing files. Delete the downloaded archive only after successful push. Never run these commands on the owner's behalf or use any connected-service write action.
5. **After owner push:** When the owner confirms the push, read the latest complete remote tree and verify every file path, blob SHA and Git mode against the expected packaged result, including all unchanged files (an identical complete Git tree SHA also establishes this). Report the verification and any discrepancies; never assume that the push succeeded or silently repair it. If the expected result is not available, request the needed evidence rather than claiming verification.

### Technical blockers — owner checkpoint

If a **technical issue prevents completing a requested step** (especially accessing repository files, getting them into the working environment, or creating an owner-requested ZIP), **stop and tell the owner promptly** what failed and how it blocks the task. Ask for guidance or a fresh upload of the repository ZIP rather than silently attempting elaborate troubleshooting, custom file-transfer encodings, or lengthy unplanned workarounds. Do not keep retrying the same failed network path.

Use good judgment: ordinary missing data, routine source age gates, code mistakes or documentation typos that can be handled directly are not reasons to interrupt the owner. The checkpoint applies to actual technical blockers, not every small correction. Proceed with verified routine work and honestly label any unavailable game facts as `n/a` or unchanged as the runbook requires.

**Repository packaging rule:** Each `Update games` command always includes a complete validated ZIP, suggested commit message and copyable terminal command block; other small changes wait for explicit packaging authorization. Verify the remote result after owner push. Keep the README continuation prompt and project context current.

This is the **default read-only access and packaging procedure**, not permission to mutate any connected service, reuse stale game data, skip fresh verification where required, or change the complete-repository ZIP rule and automatic `Update games` exception.
