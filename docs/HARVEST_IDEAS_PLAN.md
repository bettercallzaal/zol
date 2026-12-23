# Harvest ideas plan

Order: ORD-2252. Plan only; nothing posts without Zaal's go (the human-approval gate: `src/approval-bridge.js`, with `scripts/post-event.js` as the posting path).

No new app. Ideas 1 and 3 fold into the weekly curator's draft path. Idea 2 is a separate read-only collector. Casts from this plan post only through `scripts/post-event.js` approval.

## 1. Song of the week cast (smallest)

- Size: S. A prompt tweak and one handler test on a loop that already exists.

- Exists: `docs/WEEKLY_CURATOR_LOOP.md`, `capsules/zol-weekly-curator-v1.json`, `loops/weekly-curator-v1.manifest.json`, `src/handlers/weekly-curator.js`. It already picks the best find of the week and drafts a 280-char cast.
- Smallest change: make the highlight step require one track link, and use "ZAO song of the week" as the draft's framing. Add a handler test.
- Inputs: the bot's recent-casts state file (`recent-casts.json`) and Bonfire recall (`src/handlers/weekly-curator.js`, `bonfire-recall` source; the handler returns mock context today, so live recall is UNVERIFIED), both already used. No new key.
- Done when: a dry run (`scripts/dl-dry-run-weekly-curator.js`) stages one draft naming a track, and Zaal approves it.
- Risk: low. The loop is flag-gated off; the similarity guard may skip a week.

## 2. One curated link per member per day

- Size: M. A new read-only collector with its own state, one link per author per day, but needs channel rules from Zaal first.

- Exists: `scripts/zol-zabal-watch.js` polls a channel through Neynar and tracks seen authors and per-day counts; `loops/zabal-channel-watch-v1.manifest.json` and `loops/zabal-submissions-watch-v1.manifest.json` wrap it.
- Smallest change: a new script, not yet written, that records one link per author per day from the chosen channel into its own state file. It borrows the watcher's polling pattern only.
- Safety boundary: `scripts/zol-zabal-watch.js` can post replies (it needs `ZABAL_WATCHER_LIVE=1`, and `src/zol-lib.js` also requires `ZOL_POSTING_ENABLED=true`), so this collection does not extend, run or call it, and never sets either flag. The collector does not load `src/zol-lib.js` (which holds the write functions), has no cast or reply call, and has no live mode. A test must fail if any of that changes.
- Inputs: channel name from Zaal; a Neynar read key, supplied from outside the repo and never committed.
- Done when: a week of dry-run state shows one link per member per day and a count of members seen. The one-week window is a proposed limit, not from any source; Zaal sets the real one with the channel rules.
- Risk: highest. Needs channel rules from Zaal, and members may not want links collected. The collector must not reply or cast.

## 3. Music NFT metadata to weekly playlist cast

- Size: L. A new read-only chain adapter, an open chain and contract choice, an unverified key need, and wiring into the curator.

- Exists: `capsules/zol-music-curator-v1.json`, `loops/music-scout.manifest.json`, `loops/release-research.manifest.json`, `loops/curator-brief.manifest.json`. The weekly loop is the draft path. No chain reader exists in `src` or `src/adapters`.
- Smallest change: one read-only adapter in `src/adapters/` that fetches token metadata (title, artist, audio URL) for a fixed list of ZAO contracts on ONE chain. Feed the results into the weekly curator as a candidate list, drafted as one playlist cast.
- Inputs: chain choice (Base or Zora), contract list from Zaal, a public RPC or indexer. Whether a key is needed: UNVERIFIED.
- Done when: a dry run drafts a playlist cast of up to 5 tracks from real metadata, with source links. The five-track cap is a proposed limit, not from any source, picked to keep one cast short; Zaal can change it.
- Risk: medium. Metadata formats vary; the capsule blocks `wallet.sign`, which must stay blocked (read-only).
