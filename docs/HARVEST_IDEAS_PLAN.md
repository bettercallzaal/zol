# Harvest ideas plan

Order: ORD-2252. Plan only; nothing posts without Zaal's go (posting path: `scripts/post-event.js`).

No new app. Ideas 1 and 3 fold into the weekly curator's draft path. Idea 2 is a separate read-only collector. Casts from this plan post only when Zaal posts them through `scripts/post-event.js`.

That script has no approval check of its own. The gate is that a person must start it for one draft, from the command line or with the Post button in `scripts/dashboard.js`, and `src/zol-lib.js` refuses to post unless `ZOL_POSTING_ENABLED=true`.

## 1. Song of the week cast (first)

- Size: M. The loop's steps exist, but they run on fixed samples, so real data has to be wired in before the song of the week framing means anything.

- Exists: `docs/WEEKLY_CURATOR_LOOP.md`, `capsules/zol-weekly-curator-v1.json`, `loops/weekly-curator-v1.manifest.json`, `src/handlers/weekly-curator.js`.
- Not real yet (all in `src/handlers/weekly-curator.js`): the recent casts, the Bonfire recall, the pick of the week and the draft text are all fixed samples. The draft is the same sentence, naming the same artist, every week. The staging step reports success but writes no draft file. `docs/WEEKLY_CURATOR_LOOP.md` lists the data wiring as "Phase 5 TODO".
- First step: read the real `recent-casts.json`, pick from those casts, write the draft from the pick, and save it as a draft file `scripts/post-event.js` can read. If no real cast has a track and a link, stage nothing.
- Gap in that file: `scripts/zol-daily.js` keeps only the last 24 casts, each as text and time, with no link field. The first step therefore also has to keep seven days of casts and the track link for each.
- Then: make the highlight step require one track link, and use "ZAO song of the week" as the draft's framing. Add handler tests, including one that fails if the draft names a track that is not in the input casts.
- Inputs: the bot's recent-casts state file (`recent-casts.json`). Bonfire recall is optional context; live recall is UNVERIFIED, and its fixed sample must not reach a draft. No new key for reading the file.
- Done when: a dry run on the real `recent-casts.json` stages one draft naming a track that is in those casts, with its link, and Zaal approves it. Today's `scripts/dl-dry-run-weekly-curator.js` only exercises the fixed samples, so it has to change too.
- Risk: medium. Until the first step is done, a draft would praise a track nobody picked, so no draft from this loop should be approved before then. The loop is flag-gated off. The similarity check is also a fixed sample today.

## 2. One curated link per member per day

- Size: M. A new read-only collector with its own state, one link per author per day, but needs channel rules from Zaal first.

- Exists: `scripts/zol-zabal-watch.js` polls a channel through Neynar and tracks seen authors and per-day counts; `loops/zabal-channel-watch-v1.manifest.json` and `loops/zabal-submissions-watch-v1.manifest.json` wrap it.
- Smallest change: a new script, not yet written, that records one link per author per day from the chosen channel into its own state file. It borrows the watcher's polling pattern only.
- Safety boundary: `scripts/zol-zabal-watch.js` can post replies (it needs `ZABAL_WATCHER_LIVE=1`, and `src/zol-lib.js` also requires `ZOL_POSTING_ENABLED=true`), so this collection does not extend, run or call it, and never sets either flag. The collector does not load `src/zol-lib.js` (which holds the write functions), has no cast or reply call, and has no live mode. A test must fail if any of that changes.
- Inputs: channel name from Zaal; a Neynar read key, supplied from outside the repo and never committed.
- Done when: a week of dry-run state shows one link per member per day and a count of members seen. The one-week window is a proposed limit, not from any source; Zaal sets the real one with the channel rules.
- Risk: highest. Needs channel rules from Zaal, and members may not want links collected. The collector must not reply or cast.

## 3. Music NFT metadata to weekly playlist cast

- Order: after idea 1. It feeds the same weekly loop, so it needs that loop working on real data first.
- Size: L. A new read-only chain adapter, an open chain and contract choice, an unverified key need, and wiring into the curator.

- Exists: `capsules/zol-music-curator-v1.json`, `loops/music-scout.manifest.json`, `loops/release-research.manifest.json`, `loops/curator-brief.manifest.json`. The weekly loop is the draft path once idea 1 is done. No chain reader exists in `src` or `src/adapters`.
- Smallest change: one read-only adapter in `src/adapters/` that fetches token metadata (title, artist, audio URL) for a fixed list of ZAO contracts on ONE chain. Feed the results into the weekly curator as a candidate list, drafted as one playlist cast.
- Inputs: chain choice (Base or Zora), contract list from Zaal, a public RPC or indexer. Whether a key is needed: UNVERIFIED.
- Done when: a dry run drafts a playlist cast of up to 5 tracks from real metadata, with source links. The five-track cap is a proposed limit, not from any source, picked to keep one cast short; Zaal can change it.
- Risk: medium. Metadata formats vary; the capsule blocks `wallet.sign`, which must stay blocked (read-only).
