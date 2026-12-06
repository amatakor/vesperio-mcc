# SWEEP_MEMORY.md — lessons the sweep agent has learned

Append-only log of durable lessons from sweep runs. Read at the start of
every run. Keep entries short and dated. Delete nothing; supersede with
a newer entry if a lesson changes.

## Seed lessons (2026-07-05, pre-launch)

- 2026-07-05-A: Batch discipline. Registrar/domain-style batch lookups
  and multi-source fetches degrade silently in large batches. Work
  sources in small groups and confirm each fetch returned real content
  before parsing.
- 2026-07-05-B: Tier-2 tracing. SpaceNews and Payload frequently cite
  "sources familiar with"; those items HOLD until an actor speaks on the
  record. Do not treat outlet quality as a substitute for a primary source.
- 2026-07-05-C: Chinese sources (jl1.cn, spacechina.com) are
  intermittently unreachable from CI runners. Two failures in a row is
  normal; only flip to dead after the third, and note Xinhua EN as the
  fallback lead source.
- 2026-07-05-D: Launch Library free tier is rate-limited. One upcoming
  + one previous call per sweep is enough; never poll per-entity.
- 2026-07-05-E: The WebFetch-style tool renders spacex.com/updates as a
  blank JS shell (no article content) and rocketlabcorp.com/updates
  returns HTTP 403 both times, no exception seen yet. Plain `curl` with a
  descriptive User-Agent works fine for SEC EDGAR (which 403s without
  one) and for Launch Library 2's raw JSON API; worth trying curl before
  writing SpaceX/Rocket Lab off as dead.
- 2026-07-05-F: First-ever sweep (state.lastSweep was null) surfaced
  press releases and filings up to a month old. Treated anything older
  than ~7 days from `now` as stale rather than backfilling it as
  "today's news"; only items inside that window became candidates. Seems
  like the right call given the twice-daily cadence, but flag if a human
  wanted the backlog captured instead.
- 2026-07-05-G: rocketlabcorp.com/updates/ is now reachable with curl and
  a descriptive User-Agent (200, real headlines+dates in the listing),
  reversing the earlier 403. But individual article pages under
  /updates/<slug>/ are gated by a Cloudflare "Just a moment..." JS
  challenge (403 via both WebFetch and curl) even when the listing page
  itself loads fine. A listing headline is not a substitute for the
  article text: the July 3, 2026 Rocket Lab headline "Rocket Lab to
  Acquire Iridium in Historic Deal" could not be verified beyond its
  headline+date and was held rather than published. Re-check the article
  URL next sweep before treating Rocket Lab as fully readable.
- 2026-07-05-H: When a company's own newsroom page is Cloudflare-gated,
  check its SEC 8-K feed before holding a story on headline alone --
  Item 1.01 (material definitive agreement) filings often attach the
  exact press release as an EX-99.1 exhibit, which is a clean, primary,
  fully-readable HTML document straight from EDGAR. That is exactly how
  the Rocket Lab/Iridium acquisition (held 2026-07-05 for lack of
  article text) got confirmed and published this run: RKLB's 8-K filed
  2026-06-29 carried the full joint press release as EX-99.1. SEC EDGAR
  filing-index pages and exhibit documents fetch fine with curl plus a
  descriptive User-Agent (no special headers needed beyond that).
- 2026-07-05-I: SpaceX's spacex.com/updates/ has now failed 3 consecutive
  times across two sweeps (always an unrendered Angular shell, both via
  WebFetch and curl with a descriptive User-Agent) and was flipped to
  status "dead" this run. Don't keep re-fetching it every sweep; revisit
  only if a differently-shaped URL (e.g. an RSS/JSON endpoint) turns up.
- 2026-07-05-J: One-off 30-day backfill run (Florian-approved, source list
  restricted to Planet Labs/ICEYE/Rocket Lab/European Spaceflight/
  SpaceNews/Launch Library/six SEC 8-K feeds). Lessons:
  - When a run is restricted to a named source list, treat any company
    or agency whose own site/filing isn't on that list as unreachable
    this run, even if it's the true primary source. SpaceNews and
    European Spaceflight items were correctly capped at `reported`
    (not upgraded to `confirmed`) for exactly this reason -- e.g. NASA's
    lunar lander awards, the FCC vote, and Amazon/ULA's Atlas V flight
    all have primary sources (nasa.gov, fcc.gov, ULA/Amazon newsroom)
    that simply weren't in this run's allowed list.
  - Launch Library 2 is usable as a *confirmed*-tier primary source for
    launch occurrence facts (CLAUDE.md's source ladder item 5), including
    government/defense missions like Rocket Lab's VICTUS HAZE -- the
    `mission.description` field on the per-launch endpoint is often
    detailed enough to write a full item without needing the launch
    provider's own (Cloudflare-gated) site.
  - Backfill discipline: an event whose only public disclosure predates
    the backfill window doesn't qualify even if a later article
    *describing* that disclosure falls inside the window. Excluded a
    Rocket Factory Augsburg product-roadmap item this run for exactly
    this reason (underlying reveal was OHB's May 18 Capital Markets
    Update, outside the 30-day cutoff; only OHB's own June 22 capital
    raise announcement, a separate event, qualified).
  - Scope judgment call: treated EchoStar's DISH DBS + DISH Wireless
    Chapter 11 filing as out of scope. DISH DBS is legacy satellite TV
    and DISH Wireless is entirely terrestrial 5G; neither is "new-space
    relevant" per CLAUDE.md's GEO-operator carve-out. Flag for Florian
    if that read is wrong.
  - Process bug (self-caught, not a source issue): the first draft's
    newItems array silently dropped one fully-verified item (Blue
    Origin's New Glenn pad-CONOPS story) that the same draft's own
    summary text described. finalize-sweep has no cross-check between
    a draft's prose summary and its actual newItems array, so this kind
    of slip isn't mechanically caught -- double-count newItems against
    the summary's claimed count before running finalize-sweep next time.

## Narrow re-check, ~5.3h gap, unfiltered full source list (2026-11-06)

- 2026-11-06-F: A WebSearch-only discovery pass surfaced six seemingly-fresh candidates (NASA Ka-band
  relay awards to Viasat/SES/Astranis, Northwood Space's $375M Series C, a Satellogic/HEO non-Earth-
  imaging extension, the FCC/Amazon-Globalstar transfer approval, an FCC spectrum-sharing Federal
  Register update, and a general Europe-launch roundup) that all turned out to be already published in
  prior sweeps (2026-11-02 through 2026-11-04) once checked against `items.json` by headline keyword --
  a reminder that generic "<topic> November 2026" discovery queries mostly re-surface the same week's
  news the queue/signals legs already caught, so always dedup-check before drafting even when a story
  reads as brand new.
- 2026-11-06-G: An ISRO Chairman "first rocket from Kulasekarapattinam in March/April 2027" quote,
  carried by a cluster of Indian outlets (DT Next, Deccan Chronicle, etvbharat) dated around Nov 2,
  traced via WebSearch to the *same* March/April 2027 timeline The Week had already reported the ISRO
  chief stating back in March 2025 -- left undrafted as a recurring stock quote rather than new news,
  extending the 2026-11-04-J (Telesat/Goldberg) and 2026-11-04-O (SyLEx) stale-quote precedents to
  periodic government-official restatements, not just social-media resurfacing.
- 2026-11-06-H: A SemiAnalysis report on SpaceX's AI/data-center buildout pace (13GW in 18 months vs
  Google's 27-year footprint) picked up by a dozen finance outlets was judged out of scope entirely,
  not merely low-priority: it is about SpaceX's terrestrial compute business, not any EO/connectivity/
  launch/human-spaceflight activity, so CLAUDE.md's "financial events of tracked companies" scope
  clause does not reach it the way it would an actual launch, satellite, or spectrum story.
- 2026-11-06-I: NASASpaceflight's "final iROSA installed on ISS" spacewalk piece was left undrafted as
  routine NASA/ISS maintenance with no stated commercial contract, award, or capability-for-sale angle,
  distinguishing it from the human-spaceflight scope clause's "contracts and outcomes affect commercial
  providers" test; a future iROSA-adjacent item should still check whether the source names Boeing/
  Redwire's contract role before defaulting to out-of-scope.
- 2026-11-06-J: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (a new Deutsche Telekom
  CEO commentary item, sharing company SpaceX and category `product` with the existing Oct 30 Starlink
  pricing-change item inside 7 days, hit the same-company-plus-category dedup false positive seen
  repeatedly this week); merged cleanly on the second attempt with a `dedup_distinct` attestation
  ("merged 1 new, 1 updated, 0 held"), 1163 items up from 1162. The update (Ars Technica's cost/
  manufacturing figures added to the Blue Origin GS3/Northstar item) left the item's SNR at its existing
  non-first-party ceiling of 4 since the modifiers were already maxed, confirming attaching a 4th
  corroboration source purely for reader value (new verbatim figures) is still worth a copy-changing
  `updates[]` entry even when the score itself cannot move. Confirmed via a direct `jq` read of the new
  item's `snr`/`snr_trace`/`category`/`impact` fields and the updated item's grown `sources` (4, up from
  3) and `updates` array. A `jq empty` parse check passed on all six touched data files (items, held,
  state, source_ledger, sources, candidates). `bun run build` was not attempted, per the 2026-09-09
  CLAUDE.md procedure update.

## Narrow re-check, ~9h gap, unfiltered full source list (2026-11-06, second)

- 2026-11-06-K: `https://www.iceye.com/press` has now 404'd for at least five consecutive sweeps
  (four Nov 5 notes plus this run), well past the three-failure threshold, but `fail_count` in
  sources.json had stayed at 0/status `unverified` the whole time -- prior sweeps were logging
  dated failure notes without actually flipping status via `sourceHealth`. This run reported
  `status: "dead"` explicitly and it stuck. The newsroom content itself is still live at
  `https://www.iceye.com/newsroom/press-releases` (the actual press-release path; `/press` appears
  to be a stale redirect target); worth a reviewed PR to fix the configured URL rather than relying
  on agents to rediscover the working path every run.
- 2026-11-06-L: A Payload op-ed by a named non-whitelisted individual (Shield Space's CTO, writing a
  guest column on Russia's Cosmos 2612/ICEYE-X36 approach) qualifies as commentary under the
  "named outlet/author" clause even though the author isn't in signals.json; classed the source as
  `trade` (Payload is the outlet of record) rather than `informal`, scoring the attribution at the
  outlet's tier. `crawl: "found_none"` cost it one level since no second write-up of his specific
  argument existed; still publishable per the standing weak-sourcing-is-not-a-hold rule.
- 2026-11-06-M: Chased a Nov 6 European Spaceflight piece ("Avio Scales Back Demonstrator
  Programme") to its real event date: the article recaps Avio's September 10, 2026 half-year
  financial report rather than reporting new news today. Drafted dated 2026-09-10 per the
  predates-window convention, with `dedup_distinct` against both existing same-day Avio items
  (FD1 integration-complete, CEO SpaceX-capacity commentary) since all three are different facts
  from the same company's busy day. Andrew Parsonson's own same-day bluesky post repeating the
  story doesn't count as independent corroboration (he is European Spaceflight), so the item
  landed a `crawl: "found_none"` SNR 2.
- 2026-11-06-N: A near-total-junk 109-candidate queue (SpaceX/Tesla midterm-election stock churn,
  dozens of Google News financial-reaction pickups, routine Federal Register airworthiness
  directives, BBC non-space stories) still yielded genuine finds only by chasing items past the
  queue: the AST SpaceMobile/Firefly $1.3B Blacklift rocket deal was in the queue only as
  secondary Bloomberg/Barron's Google News redirects (which render as a bare "Google News" shell on
  direct WebFetch and need either the publisher URL or the `r.jina.ai` proxy to read), while
  Firefly's own first-party press release with the full financial/engine breakdown had to be found
  via WebSearch, not the queue. A CGTN "China launches new remote sensing satellites" queue entry
  and a discovery-pass China query both resolved to the already-published Nov 5 Yaogan-51 07-09
  item; a SpaceX/Coforge "Grok AI partner network" story was judged out of scope as SpaceX's
  terrestrial AI/compute business per the 2026-11-06-H precedent, not a satellite/launch event.
- 2026-11-06-O: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the Russian
  Security Council/Starlink-OneWeb item tripped the same-company-plus-category dedup heuristic
  against two unrelated existing geopolitical items sharing company SpaceX within 7 days: Mittal's
  sovereign-network commentary and the Ukraine Starshield contract-expiry item); merged cleanly on
  the second attempt with two `dedup_distinct` entries ("merged 5 new, 0 updated, 0 held"), 1168
  items up from 1163. Confirmed via a direct `jq` read of all five new items'
  `snr`/`category`/`impact` fields and the sweep log's `signals`/`discovery` blocks. A `jq empty`
  parse check passed on all seven touched data files (items, held, state, source_ledger, sources,
  candidates, registry-candidates); no registry-candidates entries were added since none of the
  five items' crossfeed blocks carried a fact. `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~2.4h gap, unfiltered full source list (2026-11-06, third)

- 2026-11-06-P: Vivienne Machi's Nov. 6 Aviation Week piece on AFRL's Oracle-P cislunar-tracking
  prototype ("due to launch in mid-'27... following a swap in launch providers") read as a fresh
  schedule update but traced, via a SpaceNews/Potomac Officers Club search, to the same "2027
  launch" target the program has carried since at least a September 2023 SpaceNews piece on an
  earlier slip (2025 to 2027); no commercial contractor was named in any directly-fetched source
  and the "provider swap" detail added nothing dateable beyond the recurring target. Left
  undrafted as a thin, long-slipping institutional R&D program update, extending the standing
  stale-recirculation pattern to a years-long (not just weeks- or months-old) recurring delay.
- 2026-11-06-Q: A Daily Beast piece on the same-day SpaceX/White House Starlink billing item
  (Washington Post-led, single-sourced at `crawl: found_none`) had its own byline and added a
  genuinely new fact the original draft didn't carry (Democracy Defenders Fund, not the
  government, first identified three of the four contracts; a DOGE-installation security-concerns
  detail; chief counsel Virginia Canter's on-record "pay-to-play access" quote) rather than
  reading as a bare WaPo rewrite; treated as independent `mainstream` corroboration
  (`corroboration_2plus`, SNR 2 to 3) per the standing distinct-byline-plus-added-fact test, not
  the credits-the-original-outlet non-independence rule.
- 2026-11-06-R: `bun scripts/finalize-sweep.ts` merged cleanly on the first attempt ("merged 0
  new, 1 updated, 0 held"), 1168 items unchanged. Confirmed via a direct `jq` read of the updated
  item's `snr`/`snr_trace` (2 to 3, `corroboration_2plus` applied cleanly alongside the existing
  `corroboration_none` modifier) and `sources` (2, up from 1) fields, and the sweep log's
  `signals`/`discovery` blocks (17-channel signals pass, 4 X handles, 8-query discovery matrix).
  `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~6h gap, unfiltered full source list (2026-11-07)

- 2026-11-07-A: `signalsPass.checked` must list a fetchable channel's canonical `url` from
  signals-context, not its `rss` field: listing European Spaceflight's substack as
  `.../feed` (the `rss` value) got the whole draft rejected ("not a fetchable whitelisted signal
  channel"); the fix was the bare `https://europeanspaceflight.substack.com` URL instead.
- 2026-11-07-B: The same-company-plus-category dedup false positive fired again for a plain
  national-security Falcon 9 launch (USSF-432) against the unrelated Oct-31 "700th Falcon 9
  launch" milestone item, six days earlier, on shared company + category + window alone, extending
  the standing pattern (first logged 2026-10-07 for Hanwha, SpaceX/NASA/Blue-Origin/etc. before
  that) to the single most generic possible pairing: two ordinary Falcon 9 launches a week apart.
  One `dedup_distinct` cleared it.
- 2026-11-07-C: A days-old wire story (Reuters, Nov 5, on Russian satellites Cosmos 2611/2613
  approaching a second ICEYE satellite, X37) was a genuinely new item, not an update to the
  Oct-17 Cosmos 2612/X36 item: 19 days past that item's last `updates[]` entry and well outside
  both the 7-day same-event window and the 30-day SNR-1-2 reinforcement window (the Oct 17 item is
  SNR 4). Cross-linked the Oct-17 item's lead source in `secondary_urls` per the "anything else"
  branch of the dedup rule rather than stretching the living-document pattern past its stated
  windows. Needed a `dedup_distinct` against a same-week ICEYE/`incident`-category commentary item
  (Molland/Shield Space jamming op-ed) on event-kind-differs grounds (op-ed speculation vs a new
  Reuters-sourced satellite-approach report), per the 2026-10-07-I precedent.
- 2026-11-07-D: For "attack rehearsal"-type quotes recurring identically across several
  independently-WebFetched outlets (Insider Paper, United24 Media) quoting the same analyst, the
  repetition across multiple separate direct fetches is reasonable confirmation it's a real
  verbatim quote in those pages, not a WebSearch-synthesis artifact; treated as citable with
  outlet attribution rather than discarded on direct-fetch-only purism, since the underlying
  analyst's own site (fetched separately) used more hedged language dated weeks earlier and was
  cited separately for that hedged framing instead.
- 2026-11-07-E: `bun scripts/finalize-sweep.ts` merged cleanly on the fourth attempt after fixing
  the signals-channel URL, adding one `dedup_distinct`, and trimming two taglines over the
  140-char cap ("merged 3 new, 1 updated, 0 held"), 1174 items up from 1171. Confirmed via a direct
  `jq` read of all three new items' `snr`/`impact`/`category` fields and the AST SpaceMobile
  update's `sources` count (3 to 4) and the sweep log's two automatic persistence `snr_movements`.

## Narrow re-check, ~8h gap, unfiltered full source list (2026-11-07, second)

- 2026-11-07-F: A UK MOD `gov.uk` press release (Titania/ISTARI satellite reaching orbit) failed
  the `official_record` anti-spoof host check the same way as the 2026-10-15-E `.gov.uk` ClearSpace
  case; reclassified to `trade` per that same precedent rather than resubmitting. A company's own
  official X post (@Starlink confirming Router 4 shipping) hit the same wall as 2026-10-29-E
  (hostname x.com never matches a registry `website` field of spacex.com): reclassified `informal`.
  Both precedents held up unchanged three weeks later; worth trusting on sight rather than
  re-deriving from the raw error message each time.
- 2026-11-07-G: A Bytes Europe/Ynetnews piece on Israel's "Access to Space" program ("will help 15
  companies... over the next three years", 60M NIS / $19M, 35% subsidy) traced via JNS/JPost to the
  program's original December 2025 launch announcement, which stated the identical "minimum 15
  payloads within three years" target and funding figure; left undrafted as stale recirculation of
  an 11-month-old announcement rather than a genuine new selection-of-15-companies milestone, since
  no source actually named the selected companies or confirmed the selection had concluded.
- 2026-11-07-H: SpaceX board member Donald Harrison's resignation (Nov 4, Musk citing "too many
  conflicts of interest involving Alphabet", filing states no disagreement over operations/policy)
  was judged routine board-composition governance below the inclusion bar, same tier as the
  standing routine-executive-hire exclusion, despite a Bloomberg headline framing it as happening
  "amid Tesla merger discussions" — the actual filing ties the departure to Alphabet's shareholder
  conflict, not the merger evaluation, and the merger-consideration story itself is already tracked
  via the 2026-10-20 committees item plus a string of analyst-commentary items.
- 2026-11-07-I: Galactic Energy's Ceres-2 Y3 (Nov 7, Jiuquan) was the medium-lift vehicle's first
  successful flight, ten months after a January 17 nozzle-liner failure on its maiden launch;
  scored `notable` rather than `seismic` since CLAUDE.md reserves "first flight of a new vehicle"
  for maiden flights, and this is a return-to-flight recovery, not a debut. `china-in-space.com`
  (Andrew Jones) gave the most complete verbatim figures of any outlet checked (flight count
  context, exact payload names, nozzle-liner failure detail) and is worth treating as a go-to trade
  lead for Chinese commercial launch stories alongside CGTN for mainstream pickup.
- 2026-11-07-J: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on three grounds at
  once (the `gov.uk` and `x.com` anti-spoof host failures above, plus a same-company-plus-category
  dedup false positive pairing the new Starlink router-shipping item against both the Oct-30
  residential-pricing item and the Nov-5 Deutsche Telekom CEO commentary item on shared
  company+category alone); merged cleanly on the second attempt after the two reclassifications and
  one `dedup_distinct` entry covering both prior items ("merged 3 new, 0 updated, 0 held"), 1177
  items up from 1174. Confirmed via a direct `jq` read of all three new items' `snr`/`impact`/
  `category` fields and the sweep log's `signals`/`discovery` blocks (17-channel signals pass, 4 X
  handles, 8-query discovery matrix). A `jq empty` parse check passed on all seven touched data
  files (items, held, state, source_ledger, sources, candidates, registry-candidates); no
  registry-candidates entries were added since none of the three items' crossfeed blocks carried a
  fact. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~5h gap, unfiltered full source list (2026-11-07, third)

- 2026-11-07-K: A near-total-junk 40-candidate queue (SpaceX/Tesla post-midterm stock-reaction
  spam, a Starship IFT-15 Nov. 13 preview, Pakistani-astronaut-on-Shenzhou-24 wire pickups with no
  commercial prime) still yielded two genuine commentary finds once chased past the headline:
  Musk's own Nov. 6 Baron Investment Conference remark that SpaceX could "just acquire that legacy
  telco" and use its spectrum "ten times more effectively" (24/7 Wall St. lead, TeslaNorth's full
  interview writeup as independent corroboration), and a Nov. 3 Morgan Stanley note (Adam Jonas,
  "SPCX Getting Even Cheaper") picked up by TheStreet Nov. 7 that SpaceX now trades cheaper than the
  S&P 500 on 2028 earnings. TheStreet itself 403'd; `louisvelazquez.com`'s republication explicitly
  credited TheStreet by name (classed `trade` per the standing republication-attribution pattern),
  with `finance.biggo.com`'s independently-headlined writeup as genuine corroboration. 24/7 Wall
  St. had no prior classification precedent in this file; treated as `trade` (same tier as
  Benzinga/TheStreet/Motley Fool) rather than `informal`.
- 2026-11-07-L: Both new items shared company SpaceX + category `financial` with a crowded field of
  12 existing items from the prior two weeks (Q3 earnings, the Tesla-SpaceX merger committee event,
  and seven distinct analyst/named-voice commentary items); pre-empting all 12 `dedup_distinct`
  entries on EACH new item (plus cross-referencing each other) got a clean first-attempt merge with
  zero rejections, confirming the 2026-10-15-J "default to pre-empting whenever a new item shares
  SpaceX + a common category with any existing item from the last 7 days" practice scales even when
  the colliding set is this large.
  Also folded in a no-bump enrichment on the Oct. 6 GPU-financing item: Goldman/Apollo began
  shopping the $40B deal to outside investors in up-to-$500M slices ahead of formal syndication
  (24/7 Wall St., corroborated by a Bloomberg pickup on theedgemalaysia.com), with the package now
  described as ~$47.3B including an $8.3B senior secured loan and a $7B lease prepayment.
  `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 2 new, 1 updated, 0
  held"), 1179 items up from 1177. Confirmed via a direct `jq` read of both new items'
  `snr`/`category`/`impact`/`kind` fields (both SNR 4: trade base 3 plus `corroboration_2plus`) and
  the GPU-financing item's grown `sources` (9, up from 7) and `updates` (6, up from 5) arrays. A
  `jq empty` parse check passed on all six touched data files (items, state, held, source_ledger,
  sources, candidates). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure
  update.

## Narrow re-check, ~6.75h gap, unfiltered full source list (2026-11-08)

- 2026-11-08-A: `nasa.gov/news-release/...` is a usable `official_record` lead (base tier 5,
  matching the precedent already set for `science.nasa.gov`): NASA's own Nov. 7 Moon Base press
  release gave exact dollar figures (a Blue Origin PROMISE rover contract at $94M base + $140M
  option, $1.3B combined VADR launch task orders to three providers, and the CLPS 2 $10B/10-year
  vendor-pool ceiling) that trade and mainstream rewrites (NASASpaceflight, Fox Business) only
  partially carried. One NASA press event with three genuinely distinct stated-value facts split
  into three items (same pattern as the 2026-11-06 Avio same-day-different-facts precedent);
  each needed mutual `dedup_distinct` against each other AND against two unrelated pre-existing
  NASA/SpaceX procurement items from the same week (`2026-11-04-nasa-viasat-ses-astranis-kaband-relay`,
  `2026-11-06-spacex-white-house-starlink-donation-contracts`) purely on shared company + category
  "procurement" within 7 days.
- 2026-11-08-B: WebFetch renders Bluesky profile pages (`bsky.app/profile/...`) as a blank JS
  shell with no post content, confirming the 2026-11-05-H precedent; the public
  `https://public.api.bsky.app/xrpc/app.bsky.feed.getAuthorFeed?actor=<handle>&limit=10` endpoint
  returns real post text and `createdAt` timestamps and is the reliable way to run the signals
  pass's fetchable Bluesky channels, not WebFetch on the profile URL itself (which still belongs
  in `signalsPass.checked` per the 2026-11-07-A canonical-URL rule).
- 2026-11-08-C: Two "known to MCC" matches landed outside the literal 7-day window from the
  item's original `date` but inside 7 days of that item's most recent `updates[]` entry: a new
  Blumenthal Starlink/Starshield statement (24 days after the Oct-14 Ukraine speed-restriction
  item's first publish, but only 3 days after its Nov-5 update) and a new Hinojosa Boca-Chica
  land-talks-pause story (16 days after the Oct-20 park-sale-denial item's publish, but 5 days
  after its Oct-31 update). Both merged cleanly as `updates[]` attaches; confirms the dedup
  window should be read against the living item's last touch, not its original publish date, for
  these open-ended saga items.
- 2026-11-08-D: A BASENOR Nov. 8 "SpaceX Booster 1067 Hits 37 Flights" piece recirculated the
  identical 37-flight figure already published Aug. 25 (`2026-08-25-spacex-b1067-37th-flight-final-florida-starlink`);
  left undrafted as stale recirculation, not a new reuse record.
- 2026-11-08-E: Several low-tier SEO/aggregator sites (gsmgotech.com, rsinc.com,
  shuttlepresskit.com) covering "Starlink surge pricing" conflated two different, unrelated
  Starlink programs: the long-running one-time "demand surcharge" sign-up fee in high-congestion
  areas (unchanged since 2025, per notebookcheck.net) and the newer monthly "dynamic pricing"
  pilot already covered in `2026-10-30-starlink-dynamic-residential-pricing-maritime-hike`
  (Missouri/Kansas, per How-To Geek). The figures across these sites were mutually inconsistent
  and no credible outlet confirmed a genuine nationwide expansion beyond the existing pilot;
  left undrafted rather than guessing which program a given number belonged to.
- 2026-11-08-F: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the three NASA
  Moon Base items each tripped the same-company-plus-category dedup heuristic against two
  unrelated existing NASA/SpaceX procurement items from the same week); merged cleanly on the
  second attempt after adding the cross-item `dedup_distinct` entries above ("merged 3 new, 2
  updated, 0 held"). Confirmed via a direct read of all three new items' `snr`/`category`/
  `impact` fields (procurement/major, procurement/major, procurement/notable) and the two
  updated items' grown `sources`/`updates` arrays. `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~8.4h gap, unfiltered full source list (2026-11-08, second)

- 2026-11-08-G: A near-total-junk 40-candidate queue (Pakistani-astronaut-on-Shenzhou wire
  pickups with no commercial prime, SpaceX/Tesla stock chatter, off-topic BBC/CGTN/Futurism
  science and entertainment pieces) still yielded one genuine find by chasing a Google News
  pair past the headline: a new "Retailers" page on Starlink's own site (Nov. 6, unfetchable
  directly, standard JS-shell) invites any US store to apply to sell its kits for commission.
  TeslaNorth led (`trade`) with Notebookcheck's independently-bylined write-up (different
  detail: the $300 kit price, the endcap-display requirement) as genuine `corroboration_2plus`;
  a third queue entry (Mezha.net) 403'd on direct fetch and was left unattached rather than
  cited unseen. A Motley Fool piece pitting Morgan Stanley's $300 target against Michael
  Burry "overvalued" quotes read as fresh but the Burry quotes themselves trace to this
  summer's IPO-prospectus commentary (already stale by the time of the already-published
  July 7 price-target item); left undrafted as a recap with old quotes, not new news. A
  FourWeekMBA "$75B" Apollo chip-deals piece turned out to be the already-published $40B/
  $47.3B SpaceX GPU lease summed with an unrelated $35B Anthropic/Broadcom deal; no new
  SpaceX-specific fact, left undrafted. A KeepTrack "Starlink Mobile as a Major Carrier"
  piece and two "NASA's $10B Moon base" Google News hits were pure recaps of already-published
  facts (Qualcomm deal, Boost Mobile talks, Höttges $200B quote; the Nov. 7 CLPS 2 items),
  caught by grepping `items.json` by headline keyword before spending search budget on them.
- 2026-11-08-H: The new Starlink retailer item tripped the standing same-company-plus-category
  dedup heuristic three ways (the Oct. 30 dynamic-pricing item, the Nov. 5 Deutsche Telekom
  $200B commentary item, the Nov. 6 Router 4 shipping item, all sharing company SpaceX +
  category `product` within 7 days); three `dedup_distinct` entries cleared it on the second
  attempt, each a genuinely distinct fact (a pricing change, a named exec's cost estimate, a
  new hardware SKU shipping, vs. a new wholesale retail channel).
- 2026-11-08-I: RussianSpaceWeb's `buro1440-2026-0719.html` page (the existing Rassvet-3
  item's own lead source, re-fetched) flipped Satellite No. 23's status again: having
  "revived" and climbed per the Oct. 31 update, it is now forecast to decay within 78 hours
  of Nov. 6 08:15 UTC. Folded in as a no-bump `updates[].attach: []` + `patch: {}` copy-only
  enrichment (no new source URL, just updated content on the same already-attached page),
  matching the item's own prior pattern for this living-document saga.
- 2026-11-08-J: The 17-fetchable-channel signals pass found nothing new anywhere: every
  Bluesky/site/substack feed's newest entry predated this run's ~8.4h window (lastSweep
  2026-11-08T05:32Z), confirming that on a short gap the fetchable leg can legitimately come
  back empty across the board, not just from a few channels. `europeanspaceflight.substack.com`
  403'd (covered via the europeanspaceflight.com site URL instead, which did return content).
  The 10-query discovery matrix (launch, financial, incident, China, India, EO, FCC, Europe,
  Japan, launch-vehicle-failure) surfaced only already-published items (CesiumAstro, Xona,
  Northwood, Astranis/NASA Ka-band, Amazon-Globalstar, Meteor 2-7, OHB Sentinel-3) or stale
  recaps (Landspace megaconstellation contracts recapping Aug/Sept 2025 awards, an ASF/NASA
  SAR contract from June); one genuinely new funding round (EOS-X Space, $120M, Madrid) was
  judged out of scope as suborbital stratospheric-balloon tourism, not a first flight or
  incident.
- 2026-11-08-K: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on the three
  same-company-plus-category dedup false positives above; merged cleanly on the second attempt
  ("merged 1 new, 1 updated, 0 held"), 1183 items up from 1182. Confirmed via a direct `jq`
  read of the new item's `snr`/`snr_trace`/`category`/`impact` fields (SNR 4: trade base 3
  plus `corroboration_2plus`) and the updated Rassvet item's grown `sources` (10, unchanged)
  and `updates` (8, up from 7) arrays. A `jq empty` parse check passed on all seven touched
  data files (items, state, held, source_ledger, sources, candidates, registry-candidates);
  only five of the seven (items, state, source_ledger, sources, candidates) actually changed.
  `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~3h15m gap, unfiltered full source list (2026-11-08, third)

- 2026-11-08-L: A near-total-junk 43-candidate queue (FAA airworthiness directives, an FCC
  Odessa TX broadcast-license notice, NOAA fishery notices, a wall of Google News SpaceX/Tesla
  midterm-election stock-reaction pieces, three bot/spam Bluesky search hits, off-topic
  Futurism/Space.com/BBC filler) yielded nothing of its own; two queue entries that looked
  promising on headline alone both traced to already-published stories once checked: Bloomberg/
  Barron's "AST SpaceMobile to build its own rocket" is the same Nov. 6 Firefly Blacklift deal
  already published, and a Payload "NASA Unveils Moon Base Awards" piece recaps the same Nov. 7
  NASA press event already split into three items. A naive grep for "planet ai app" (literal
  three-word substring) missed the already-published `2026-11-05-planet-ai-app-launch` item
  because the actual headline reads "Planet launches free AI App for..." with other words
  between "Planet" and "AI App"; worth checking a topic with a jq/company-name search rather
  than a rigid literal-phrase grep before spending research budget on it. An "Eyes Only with Wes
  O'Donnell" Ukraine "$0-satellite" piece was confirmed stale recirculation of the already-
  published Himera/GomSpace Oct. 30 test-satellite item.
- 2026-11-08-M: The one genuine find came entirely from the discovery pass's required ESA/Europe
  leg: ArianeGroup's Prometheus reusable methane engine completed its first hot-fires on ESA's
  newly methane-capable P5 test bench at DLR Lampoldshausen on Oct. 29, reported via ESA's own
  article (official_record, SNR 5, the v2 scorer's found_none-doesn't-penalize-direct-sources
  rule held since nothing else covered this specific test). Drafted dated on the actual Oct. 29
  test date despite predating the sweep window, per the don't-drop-a-genuine-gap-as-stale rule,
  even at `noise` impact (a routine-shaped ground test, not the "important/seismic" case that
  rule was written for) since every on-scope fact still publishes. ESA's own page reporting on
  ArianeGroup's (not ESA's) funded-program test result classed `official_record`, extending the
  2026-11-04-B NASA-blog-on-third-party-program precedent to ESA.
- 2026-11-08-N: All 17 fetchable signals channels were checked (10 bluesky `getAuthorFeed` API
  calls, 7 direct site/substack fetches) and 4 X handles searched; everything found predated the
  ~3h15m window or was already published (Avio STS scope-back, OHB Sentinel-3, PLD Miura 5
  test, SyLEx, NASA Moon Base items). `europeanspaceflight.substack.com` 403'd again, covered via
  the `europeanspaceflight.com` site instead per the standing 2026-11-08-J workaround.
- 2026-11-08-O: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 1
  new, 0 updated, 0 held"), 1184 items up from 1183. Confirmed via a direct `jq` read of the new
  Prometheus item's `snr`/`snr_trace`/`category`/`impact` fields and a `jq empty` parse check on
  all five touched data files (items, state, source_ledger, sources, candidates); held and
  registry-candidates were untouched since this draft had no held entries or crossfeed facts.
  `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~5h gap, unfiltered full source list (2026-11-08, fourth)

- 2026-11-08-P: A near-total-junk 30-candidate queue (SpaceX/Tesla stock-reaction Google News spam,
  Pakistani-astronaut-on-Shenzhou-24 wire pickups with no commercial prime, off-topic Futurism
  AI/climate pieces, a wall of bot-shaped Bluesky posts: a launch-viewing-app promo, an FAA launch
  schedule bot, a Kalshi prediction-market bot, a Starbase local-opinion rant) yielded one genuine
  find only via the Launch Library queue entry itself: a provisional "SatNet LEO Group TBD?"
  listing resolved on direct fetch to a successful Long March 12 launch of the 29th Guowang batch
  (Nov 8, 20:24 UTC, Wenchang Commercial LC-2). A Chinese-language search surfaced CCTV News
  coverage (via a Sina portal repost) as genuine corroboration, consistent with the 2026-10-09-G
  precedent of classing CCTV-sourced Chinese portal reposts as `mainstream` tier 3, not `trade`.
  Simplywall.st's "SpaceX Lands $45B AI Deal And Moves To Merge xAI" read as new but the $45B
  figure traces to the already-published Sept 29 Anthropic compute-deal item (now at $120.5B per
  IPO filing) and the one-sentence "plans to fold xAI into SpaceX" claim carried no attribution,
  date, or source of its own; left undrafted as thin aggregator rewrite plus unsourced speculation.
  A Wccftech/TeslaNorth writeup of Musk's Nov 6 Baron-conference remark on ~100k V4 Starlink
  satellites "outcompeting undersea cables" (paired with an FT/Windward report on Iran-linked ships
  lingering over Gulf of Oman cables) was judged below the inclusion bar: Musk's own 100-laser
  figure is explicitly aspirational/unconfirmed per his own caveat, and it is pure forward tech-
  roadmap hype about hardware that does not exist yet, not a stated commercial action; left
  undrafted rather than publishing attributed commentary on an unconfirmed spec. A TechCrunch
  "Sequoia partners reportedly blindsided when Roelof Botha joined SpaceX board" item was judged
  routine board-composition news (same tier as the 2026-11-07-H Donald Harrison precedent), the
  "reportedly" hedge weakening it further.
- 2026-11-08-Q: All 17 fetchable signals channels (10 Bluesky `getAuthorFeed` calls, 7
  site/substack fetches) came back with nothing newer than lastSweep (2026-11-08T17:26Z) across
  the board on this ~5h gap, extending the 2026-11-08-J/N pattern to a third consecutive narrow
  sweep; 6 X handles searched (Peter Beck, Tory Bruno, Michael Sheetz, Joey Roulette, Sandra Erwin,
  Jared Isaacman) likewise surfaced nothing inside the window.
- 2026-11-08-R: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 1 new,
  0 updated, 0 held"), 1185 items up from 1184. Confirmed via a direct `jq` read of the new Guowang
  Group 29 item's `snr`/`category`/`impact` fields (SNR 4: aggregator base 4, `corroboration_2plus`
  offset by nothing else) and a `jq empty` parse check on all five touched data files (items, state,
  source_ledger, sources, candidates); held and registry-candidates were untouched (no held entries,
  no crossfeed facts: the item stated only a batch count, not a cumulative total, so
  `sats_launched_total` could not be crossfed). `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~18.3h gap, unfiltered full source list (2026-11-09)

- 2026-11-09-A: Confirms 2026-10-22-L: NTT's own newsroom (`group.ntt`) and Rakuten's own newsroom
  (`global.rakuten.com`) both tripped the anti-spoof gate as `first_party` ("not an official
  first_party host; reclassify") because neither company has a registry organization entry
  recording its website; reclassifying both to `trade` cleared the gate on the second attempt and
  both still reached SNR 4 on `corroboration_2plus`. Any actor without a registry profile needs a
  `trade`/`informal` fallback budgeted in from the start, not `first_party`, however clearly the
  page is the company's own announcement.
- 2026-11-09-B: A heavily SpaceX-stock-reaction/Starship-schedule-noise ~145-candidate queue still
  yielded seven genuine finds, all via the queue's own direct trade-source entries (European
  Spaceflight, Payload, Planet Labs IR) or the discovery pass, not Google News: a SaxaVord UK
  government equity stake (Companies House filing, via European Spaceflight), RFA's first public
  2027-slip confirmation, a Planet/Stoke Space Nova multi-launch deal, Canada's budget formally
  extending Launch the North to medium-lift, a Marble Imaging €6M seed extension, and two Japan
  constellation moves surfaced only via targeted discovery queries (not the queue): the NTT-led
  five-company mega-constellation MOU and the Rakuten AST joint venture's formal incorporation
  (both dated Nov 6, announced Nov 9).
- 2026-11-09-C: A "Room — The Space Journal of Asgardia" queue entry headlined "US rocket launch
  company targets Scottish spaceport" read as new but traced entirely to the already-published
  Nov 5 LEAP/Sutherland Spaceport MOU item; worth a reminder that a differently-worded headline
  from an unfamiliar outlet is not proof of a new story, check company + spaceport name against
  `items.json` before spending discovery budget on it.
- 2026-11-09-D: Andrew Parsonson's own Bluesky feed (fetchable signals channel) posted the exact
  SaxaVord and RFA stories same-day as his European Spaceflight bylines, confirming (not adding
  independent corroboration to) both drafts; his other recent posts (MDA/IRIS2, Stellar Alpina,
  Avio STS, BEST 2, PLD Miura 5, SyLEx) were all already-published stories, a clean example of a
  single author's channel and site both surfacing in-window without yielding anything extra.
- 2026-11-09-E: Eric Berger's and Tim Farrar's bluesky `getAuthorFeed` calls both returned posts no
  newer than June/July 2026 despite both accounts being active elsewhere; unclear if this is an API
  staleness issue or an actual posting lull, but worth re-checking next sweep rather than assuming
  the channels are dead.
- 2026-11-09-F: A SpaceNews piece on a "Chinese startup rais[ing] funds for a space situational
  awareness constellation" 429'd on direct fetch; secondary summaries traced the funding to
  Xingchen Daohe's ~$14.8M July 2026 round, already stale by the dedup window, bundled into a
  general SSA-sector trend piece. Left undrafted rather than dating a fact from a secondary
  summary of an article never actually read; worth a direct SpaceNews re-fetch next sweep once
  the rate limit clears.
- 2026-11-09-G: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on the NTT/Rakuten
  anti-spoof misclassification above; merged cleanly on the second attempt ("merged 7 new, 0
  updated, 0 held"), 1192 items up from 1185. Confirmed via a direct `jq` read of all seven new
  items' `snr`/`category`/`impact` fields and a `jq empty` parse check on all six touched data
  files (items, state, held, source_ledger, sources, candidates); held and registry-candidates
  were untouched (no held entries; none of the seven items' companies had registry profiles with
  a like-for-like metric to crossfeed). `bun run build` was not attempted, per the 2026-09-09
  CLAUDE.md procedure update.

## Narrow re-check, ~10-minute gap, unfiltered full source list (2026-11-09, second)

- 2026-11-09-H: A sweep launched only ~10 minutes after the prior one's merge is a legitimate
  genuine-zero case, not a signal to skip the loop: the 15-candidate queue's one substantive-
  looking lead (an Aviation Week "CesiumAstro Secures $730M..." Google News hit) traced via
  WebSearch straight to the already-published Nov. 5 Series D item, and a Morgan Stanley
  "reiterates $300 target after post-midterm sell-off" note added no new figure or argument
  beyond the Oct. 14/Nov. 3 notes already published, extending the recurring-analyst-reiteration-
  is-not-new-news pattern (ISRO chairman, Telesat/Goldberg, SyLEx) to Adam Jonas's SpaceX target.
  A Cathie Wood/ARK "sells AI stock, buys SpaceX" piece was left undrafted too: ARK discloses
  trades daily (also bought SpaceX Nov. 4, traded Broadcom/Nvidia Nov. 5), so a bare trade
  execution with no named analytical quote is routine portfolio churn, not the "take, analysis, or
  position from a named voice" the commentary kind requires (distinct from the Oct. 29 ARK merger-
  model item, which carried an actual $2.7T analytical claim).
- 2026-11-09-I: A NASA "$1 million Moon Base Student Challenge" (Isaacman announcing cash prizes
  for students at a KSC air show) was judged out of scope despite being a dateable NASA human-
  spaceflight-program announcement: it is STEM outreach with no contract, commercial provider, or
  procurement angle, unlike the CLD/Artemis/CLPS awards the human-spaceflight scope clause actually
  covers.
- 2026-11-09-J: On this short a gap, checking 13 of 17 fetchable signals channels directly (the
  other 4 covered via an already-checked equivalent surface for the same person, e.g. Parsonson's
  bluesky standing in for his substack) and running the full 8-query discovery matrix still found
  nothing: everything traced to stories already published in the immediately preceding sweep
  (SaxaVord UK stake, RFA 2027 slip, the Guowang 29th batch under CGTN's Beijing-time framing of
  the same Nov. 8 20:24 UTC launch). `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST
  attempt ("merged 0 new, 0 updated, 0 held"), 1192 items unchanged. Confirmed via a direct `jq`
  read of the sweep log's `signals`/`discovery` blocks in `state.json`. `bun run build` was not
  attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~8h25m gap, unfiltered full source list (2026-11-10)

- 2026-11-10-A: All 7 YouTube signals channels (Berger, Zak, Parsonson, Manley, Dodd, House,
  Schlang) again 404'd at the harvester level, extending the 2026-10-13-A pattern; still not
  reachable by anything the drafting agent can fetch directly, so just noted rather than chased.
  A ~83-candidate queue was almost entirely SpaceX stock-reaction spam around the newly-surfaced
  Starbase $24B gas-power-plant/super-compute-facility plan (SpaceX's own AI/xAI compute buildout,
  left out of scope per the standing 2026-11-06-H terrestrial-compute-business exclusion even
  though the land sits at Starbase) and Tesla-SpaceX-merger speculation; genuine finds came
  entirely from the fetchable-signals leg (Vivienne Machi's Aviation Week author page) and chasing
  one queue-adjacent Google News AST SpaceMobile hit to its SEC filing, not the queue's own
  content.
- 2026-11-10-B: Rocket Lab's Q3 2026 earnings exhibit (SEC Ex. 99.1, official_record) and a
  separate same-day GlobeNewswire release specifically about $515M in new Neutron launch
  contracts are two distinct company releases; the earnings exhibit alone didn't name the
  Neutron customers, but a StockTitan mirror of the dedicated Neutron release did (ICEYE x3, Muon
  Space x2, Starcloud, Kepler Communications, US Space Force SB-AMTI x1, base price up to $70M
  from $55M). Worth checking for a company's second, narrower same-day release when the primary
  earnings exhibit is thinner on a specific sub-story than secondary coverage suggests it should
  be, rather than assuming one document is the whole story.
- 2026-11-10-C: `dedup_distinct` must sit at the drafted item's top level, not nested inside its
  `scoring` block; placing it under `scoring.dedup_distinct` silently didn't register and the
  gate rejected three same-company-plus-category collisions (AST SpaceMobile vs. the Nov. 2
  Adderton pivot-commentary item; a T-Mobile/SpaceX commentary item vs. three unrelated Nov.
  5-6 SpaceX `product` items) that dedup_distinct entries should have cleared on the first
  attempt. Moving the array up to the item's own level fixed it; the worked example in
  prompts/update-items.md shows it correctly at the top level already, so this was a drafting
  slip, not an ambiguous spec.
- 2026-11-10-D: Two named T-Mobile executives (COO Jon Freier, CCO Andre Almeida) dismissing
  Starlink Mobile as a low-density-only niche at a company event (T-Mix) is a distinct commentary
  item from the standing string of T-Mobile CEO Gopalan quotes on the same theme (Oct. 28 MVNO
  rejection, a separate Oct./Nov. "exaggerated" framing): different named speakers, different
  venue, substantive enough technical claims to clear the commentary bar on their own, single-
  sourced to Fierce Network at an honest `crawl: "found_none"` SNR 2.
- 2026-11-10-E: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on three
  same-company-plus-category dedup collisions caused by the `scoring.dedup_distinct` placement
  bug above; merged cleanly on the second attempt after moving the arrays to the item level
  ("merged 3 new, 0 updated, 0 held"). Confirmed via a direct `jq` read of all three new items'
  `snr`/`impact`/`category` fields (1195 items, up from 1192: Rocket Lab Neutron backlog SNR 5
  major financial; AST SpaceMobile Q3 results SNR 5 notable financial; T-Mobile Starlink-dismissal
  commentary SNR 2 notable product) and a `jq empty` parse check across all six touched data files
  (items, state, source_ledger, sources, candidates, held). `bun run build` was not attempted, per

## Narrow re-check, ~3h18m gap, unfiltered full source list (2026-11-10, second)

- 2026-11-10-F: A near-total-junk 17-candidate queue (SpaceX $24B Starbase gas-power/
  supercompute buildout, the standing terrestrial-compute exclusion per 2026-11-06-H/
  2026-11-10-A; SpaceX/Tesla stock reaction; scheduled-not-yet-flown Starship IFT-15/
  Vandenberg previews) still yielded a routine Russian GLONASS-K launch (Nov 7, Plesetsk)
  via RussianSpaceWeb once Zak's own `glonass-k-2026-2.html` page was found (search-only,
  not a guessed URL pattern; `glonass-k-20.html` 404'd). The Russian MoD itself never names
  the payload type (standard classified-launch language); Zak's own page hedges the
  identification as "presumed" GLONASS-K1, so the item's headline/copy kept that hedge
  rather than asserting the satellite type as confirmed fact.
- 2026-11-10-G: An FT headline in the queue ("BT cools on Starlink satellite tie-up after
  Elon Musk Ukraine controversy," 16 minutes old at fetch time) could not be drafted: ft.com
  is on the standing unfetchable list, and WebSearch's index had nothing yet, not even a
  crediting mirror, this fresh into the story. Left undrafted per the never-cite-an-unfetched-
  page rule rather than reconstruct it from the headline alone; worth a same-topic re-check
  next sweep once a mirror exists.
- 2026-11-10-H: A Dealroom-only "Transcom Instruments buys satellite-nav tester for $133M"
  queue headline (Chinese Transcom Instruments acquiring GNSS-test-equipment firm Weiyu
  Tiandao) resolved via WebSearch synthesis but the Dealroom source itself 403'd on every
  fetch attempt; left undrafted both for the unverified-primary-source reason and a genuine
  scope judgment call (a domestic Chinese M&A between two test-equipment makers, neither a
  constellation operator, launch provider, nor ground-segment company serving the space
  industry specifically, reads as outside CLAUDE.md's ecosystem carve-outs even though one
  product line touches satellite-navigation simulation).
- 2026-11-10-I: Vivienne Machi's Aviation Week author page surfaced three same-day (Nov 9)
  bylines; two (Rocket Lab's $515M Neutron backlog, Planet/Stoke Space Nova deal) traced to
  already-published items from the immediately preceding sweep, but the third (ICEYE US CEO
  Ann Stevens telling Aviation Week the company wants to become a SAR payload provider to
  prime contractors) was genuinely new and undrafted; worth continuing to check all bylines
  on this page individually rather than assuming one hit means the others are covered too.
- 2026-11-10-J: Jeff Foust's bluesky feed listed a "NASA proceeds with plans to convert Mars
  rover engineering model into a lunar rover" headline that read as a fresh Nov 8 story but
  traced, once the actual cited SpacePolicyOnline source was fetched, to a June 30, 2026
  announcement; the genuinely new angle (RTG recycled from Cassini, <$400M total delivery
  cost including the lander, 1m drill, VIPER instrument copies) came instead from a Nov 9
  Register piece on the same program, found only via a targeted search once the June-dated
  source ruled out the WebSearch synthesis's implied freshness. The same SpacePolicyOnline
  Nov 7-8 Moon Base recap also carried a genuine, separate enrichment (Griffin/Endurance/
  Trinity CLPS missions all slipping into 2027; NASA's "10 CLPS landings a year" cadence
  target now starting 2028, not 2027) folded into two different existing items rather than
  one, since each fact fit a different item's own topic more precisely than a single
  catch-all patch would have.
- 2026-11-10-K: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged
  3 new, 3 updated, 0 held"), 1198 items up from 1195. Confirmed via a direct `jq` read of
  all three new items' `snr`/`impact`/`category` fields (GLONASS-K launch SNR 4 noise launch;
  ICEYE SAR-payload-provider SNR 2 noise product; Barclays/T-Mobile commentary SNR 2 notable
  financial, 11 `dedup_distinct` entries pre-empted in one pass against the crowded SpaceX
  financial/commentary field) and all three updated items' grown `sources`/`updates` arrays
  (HPE/Griffin: 4 sources, 1 update; CLPS 2: 5 sources, 1 update; PROMISE rover: 5 sources, 1
  update, both held at their official_record ceiling of 5). `bun run build` was not attempted,
  per
  the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~9.7h gap, unfiltered full source list (2026-11-10, third)

- 2026-11-10-L: A company's own IR/newsroom page can pass the `first_party` anti-spoof host
  check via subdomain match even when its registry `website` field points elsewhere: BlackSky's
  `ir.blacksky.com` matched registry host `blacksky.com` (subdomain of the registered apex) and
  Firefly's own `fireflyspace.com` press release matched its registry host exactly, both scoring
  SNR 5 as single-source first-party leads with `crawl: "found_none"` costing nothing (direct
  sources take no corroboration penalty). By contrast Redwire's `ir.rdw.com` and Airbus's
  `airbus.com` newsroom do NOT match their registry hosts (`redwirespace.com` and
  `space-solutions.airbus.com` respectively) and were reclassified to `wire_pr` rather than
  resubmitted as `first_party`, extending the ispace-inc.com/boe.es/.gov.uk reclassify-don't-
  resubmit pattern to same-company domain mismatches, not just missing registry entities.
- 2026-11-10-M: Kratos and Seagate Space's "Mobile Offshore Launch Capabilities for National
  Security Missions" partnership (a modular offshore launch platform for Kratos's hypersonic/
  ballistic-missile-target test vehicles) was judged out of scope despite reading like a launch-
  infrastructure story: the vehicles described are suborbital missile-defense test articles, not
  orbital payloads, extending the HyImpulse SR75/Avio FD1/Pluto Aerospace orbital-only exclusion
  and the Minotaur-ICBM-reentry-test precedent (2026-10-12-G) to a dedicated offshore pad story.
  A Payload exclusive on stealth startup Lyra Systems (AI-enabled mission-integration software,
  a five-year AFRL CRADA, no stated dollar value or named customer beyond the Pentagon agreement)
  was left undrafted as a vague company-profile piece rather than a dateable transaction with
  market terms; flag for reconsideration if a future piece names a specific contract value.
- 2026-11-10-N: France's DGA awarding Airbus/Thales Alenia Space a >€1.5bn IRIS spy-satellite
  contract (notified Nov. 5, reported Nov. 9-10) was chased as a genuine predates-window major
  gap: `defense.gouv.fr` fails the `official_record` host check (not on the fixed list, no
  `.gov` suffix) same as `boe.es`/`.gov.uk`, reclassified to `trade`. The item still reached
  SNR 4 on `corroboration_2plus` from Defense News, AeroTime, and the DGA's own page alongside
  the Airbus `wire_pr` lead.
- 2026-11-10-O: Both Starlink/Ukraine saga updates patched the item's top-level `explainer` to
  the latest development (BT delaying its own commercial Starlink launch over Ukraine optics;
  EU space commissioner Kubilius's on-record "could lose trust" warning) rather than appending to
  the old text, confirming the living-document convention: `updates[].note` is the point-in-time
  reader-facing log line, but `explainer` always reflects the single most current state of the
  story. The EU Commission item's 4th distinct source correctly triggered `corroboration_4plus`
  in the draft but the final score held at 4, confirming the non-first-party ceiling caps the
  modifier rather than erroring when the sum would exceed it.
- 2026-11-10-P: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 6
  new, 2 updated, 0 held"), 1204 items up from 1198. Confirmed via a direct `jq` read of all six
  new items' `snr`/`category`/`impact` fields and both updated items' grown `sources` (Starlink/
  Ukraine: 91 sources, 40 updates; EU Commission: 4 sources, 2 updates, SNR held at 4) and a
  `jq empty` parse check on all seven touched data files (items, held, state, source_ledger,
  sources, candidates, registry-candidates). `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~1h45m gap, unfiltered full source list (2026-11-10, fourth)

- 2026-11-10-Q: A `funding_latest` crossfeed attestation on a government conditional LOAN
  (Rocket Lab's $150M Pentagon/OSC commitment for Neutron production) against a registry
  field whose stored value was an unrelated equity ATM RAISE ($1.944B for the Iridium deal)
  triggered a same-metric dispute downgrade (SNR 4 to 3) on the first finalize attempt. A debt
  instrument and an equity raise are different metrics even though both could narratively be
  called "funding"; `funding_latest` crossfeed facts need the same like-for-like scrutiny as
  any other field, not just automatic same_metric:true because both are "financing news."
  Fixed via the `dispute_resolved: true` + `rescore` update path in a second finalize pass
  (SNR corrected back to 4, `disputed` cleared, history entry logged); the erroneous
  registry-candidates.json entry itself (`action: "downgrade_incoming"`, status "pending")
  was left untouched since that file is machine-owned and only the weekly maintain-registry
  run or Florian should resolve it, not a hand-edit from this sweep.
- 2026-11-10-R: Two genuinely new items came from Sandra Erwin's SpaceNews byline (found via
  a plain WebSearch for her name + date, not her X feed, which the public bluesky/X search
  tools couldn't surface directly): Anduril unveiling in-orbit test results from all three
  Anduril-26 payloads (an update to the Aug. 14 first-satellite-on-orbit item, not a new
  item), and Rocket Lab's $150M conditional OSC loan (distinct from the same-week $515M
  Neutron customer-backlog item on `dedup_distinct`). A single-source Ars Technica piece
  (unfetchable directly, but readable via the `r.jina.ai/<url>` readability-proxy technique)
  on an Axiom Space v. Vast Space False Claims Act lawsuit over a NASA mission-planning
  document had no second outlet on an exact-headline-quote search; published anyway at a
  single-source `mainstream` tier (Ars Technica has no settled class precedent in this file
  beyond "often unfetchable directly") per the standing weak-sourcing-is-not-a-hold rule,
  dated on the Nov. 4 unsealing (the dateable fact) rather than the Nov. 10 discovery date.
  A Caltech/DARPA ASTRA robot autonomously assembling a 1.4m antenna truss bay in orbit
  (NOM4D program) was drafted despite having no tracked commercial company attached: Caltech's
  own site is not a registry-matched first_party domain (same non-registered-actor precedent
  as NTT/Rakuten, 2026-11-09-A), so classed `trade`, with Space.com/Phys.org as independent
  `mainstream` corroboration.
- 2026-11-10-S: `bun scripts/finalize-sweep.ts` merged cleanly on the second attempt after
  four taglines needed trimming under the 140-char cap ("merged 3 new, 1 updated, 0 held"),
  1204 items up to 1207. A follow-up correction-only draft (0 new, 1 updated) fixed the
  funding_latest dispute above; both merges required the full signalsPass/discoveryPass
  blocks even though the second draft touched no new candidates, confirming those blocks are
  unconditional on every finalize call, not just ones with new items. Confirmed via a direct
  `jq` read of all three new items' and the corrected item's `snr`/`category`/`impact` fields,
  the Anduril update's grown `sources` (3, up from 2) and `updates` (1, up from 0), and a
  `jq empty` parse check on all seven touched data files (items, held, state, source_ledger,
  sources, candidates, registry-candidates). `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~6h13m gap, unfiltered full source list (2026-11-10, fifth)

- 2026-11-10-T: `x.com`/`twitter.com` status URLs, even an actor's own verified brand account
  (`@Starlink`), fail the gate's `first_party` anti-spoof host check (only the registry-recorded
  website domain passes); reclassifying to `informal` cleared it on the second attempt, extending
  the standing x.com/elonmusk precedent (2026-10-08 Grain item) from a founder's personal account
  to a product's own brand account. The public syndication endpoint
  (`cdn.syndication.twimg.com/tweet-result?id=...&token=a`) worked cleanly here to retrieve the
  exact Starlink Mini 2 launch-post text once the status ID was found via a WebSearch for the
  quoted product tagline, not by guessing the ID.
- 2026-11-10-U: A thin, no-byline, single-page e-commerce-blog (BASENOR, a "Tesla Accessories"
  retailer with a news section) story claiming "FCC Accepts SpaceX Bid for 800 MHz Spectrum" could
  not be corroborated: no trade outlet (SpaceNews, Via Satellite, Light Reading, FierceNetwork)
  carried it, no docket/file number appeared anywhere in the piece, and an extensive FCC-filings
  search surfaced only an unrelated October WT Docket 26-187 Tristar order plus the original
  Oct. 8 SpaceX/Grain application narrative (not an acceptance notice). Left undrafted as an
  update to the existing `2026-10-08-spacex-grain-800mhz-spectrum` item rather than patch its
  copy from a single unverifiable content-mill claim; worth a direct re-check once real coverage
  or the FCC's own ECFS docket for the NewLevel IV/Starlink Spectrum Holdings transfer turns up.
- 2026-11-10-V: Four distinct same-day SpaceX "product"-category items (Starlink Mini 2 launch,
  the Nov. 5 Deutsche Telekom $200B commentary, the Nov. 6 Router 4 Wi-Fi 7 shipping start, the
  Nov. 6 US retail program) all collided on the company+category dedup heuristic despite being
  four unrelated events; `dedup_distinct` at the item's top level (not nested under `scoring`,
  per the 2026-11-10-C/E lesson) cleared all four in one pass.
- 2026-11-10-W: Earnings-release items for companies with no registry organization profile
  (Satellogic: only a constellation profile exists, no organization entity) or with a profile
  whose crossfeed-eligible fields don't cover revenue/EBITDA (Spire Global) both need an explicit
  `crossfeed: { facts: [], note: "..." }` block all the same; the gate does not exempt financial
  items just because the metric reported isn't crossfeed-eligible.
- 2026-11-10-X: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on the `x.com`
  first_party misclassification and a missing `dedup_distinct` block (both above); merged cleanly
  on the third attempt after a tagline trim ("merged 4 new, 0 updated, 0 held"), 1211 items up
  from 1207. Confirmed via a direct `jq` read of all four new items' `snr`/`category`/`impact`
  fields and a `jq empty` parse check on all five touched data files (items, state, source_ledger,
  sources, candidates); held and registry-candidates were untouched (no held entries, no crossfeed
  facts). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~5h18m gap, unfiltered full source list (2026-11-11)

- 2026-11-11-A: A near-total-junk 47-candidate queue (SpaceX/Tesla stock-reaction spam, the
  Starbase $24B gas-plant/data-center buildout already excluded per 2026-11-06-H, Starlink Mini 2
  review pieces recapping the already-published Nov. 10 launch item, dozens of bot-shaped "Starship
  Flight 15 squeeze test" Bluesky reposts) still yielded one genuine queue find (Cosmoserve's Base
  1 facility, via a Google News redirect to Electronics For You) plus a continuation of the
  standing Terafab records-lawsuit saga (KBTX's own follow-up, chased past the headline to confirm
  SpaceX's amended petition now also targets KBTX's own records request, not just the residents'
  and citizens-group's requests already in the item). A Ninth Circuit arbitration ruling on SpaceX
  harassment claims and an India-France "Strategic Space Dialogue" (vague "reviewed progress,
  discussed avenues" diplomatic language, no named program or figure) were both left undrafted,
  the former as routine personnel-legal news, the latter as a vague-institutional-MOU non-event.
- 2026-11-11-B: An Isaacman NSF "Flame Trench" interview on standardizing SLS, the Centaur V
  switch, and cancelling Mobile Launcher 2 (`nasaspaceflight.com`) 403'd on every direct WebFetch
  attempt, and no alternate directly-fetchable mirror with verbatim quotes ever turned up despite
  two dedicated searches; the genuinely new thread in it (industry RFI responses on future
  commercial lunar transportation pointing to the 2030s, not an earlier end-to-end replacement)
  was left undrafted entirely rather than sourced from WebSearch-synthesis paraphrase, per the
  standing never-cite-an-unfetched-page rule. Worth a same-topic re-check if a mirror surfaces.
- 2026-11-11-C: The signals pass's X-search leg (not the queue or the 8-query discovery matrix)
  surfaced the sweep's highest-impact item: a Sandra Erwin SpaceNews byline search turned up AST
  SpaceMobile's $100M Space Force SB-AMTI sensing-contract disclosure from its own Nov. 10 Q3
  earnings exhibit. The company's own SEC 8-K Ex. 99.1 frames the award as flowing directly to AST
  SpaceMobile, while SpaceNews's reporting on the same disclosure describes AST as a subcontractor
  to prime contractor Systems & Technology Research (STR); copy used the official_record lead's
  figures but noted SpaceNews's subcontractor framing rather than picking one reading as fact.
  Needed three `dedup_distinct` entries against a crowded same-week AST SpaceMobile field (Firefly
  Blacklift rocket deal, Q3 results, Rakuten JV) despite differing categories, consistent with the
  standing practice of pre-empting the heuristic whenever a prolific actor has multiple items in
  the trailing 7 days.
- 2026-11-11-D: An AFP wire story on Isar Aerospace CEO Daniel Metzler's "could overtake SpaceX in
  18 years" remarks was carried near-verbatim by Brussels Times, France24, TheLocal.de and others
  with DIFFERENT headlines each (no SimHash title-collapse triggered); rather than stack several
  wire-identical mirrors as false corroboration, attached only the single clearest mirror
  (Brussels Times) and attested `crawl: "found_none"`, consistent with the standing
  many-copies-of-one-wire-source-is-not-corroboration practice (2026-10-25-K and peers) even when
  the gate's own title-collapse wouldn't have caught it. A WebFetch of a second mirror (France24)
  mis-dated the event "October 11" where the URL's own date segment (`20261110`) and a separate
  mirror's byline both confirmed Nov. 10; trusted the hard URL/byline evidence over the fetch tool's
  own date interpretation.
- 2026-11-11-E: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 4 new,
  1 updated, 0 held"), 1215 items up from 1211. Confirmed via a direct `jq` read of all four new
  items' `snr`/`category`/`impact`/`kind` fields and the updated Terafab item's grown `sources` (6,
  up from 5) and `updates` (2, up from 1) arrays, plus a `jq empty` parse check on all seven touched
  data files (items, state, held, source_ledger, sources, candidates, registry-candidates); held
  and registry-candidates were untouched (no held entries; none of the four items' companies had a
  registry profile with a like-for-like crossfeed metric). `bun run build` was not attempted, per

## Narrow re-check, ~9.5h gap, unfiltered full source list (2026-11-11, second)

- 2026-11-11-F: Reading an FCC PDF public notice directly via the Read tool (after WebFetch returned
  only garbled binary text) recovered the exact docket/date/figures cleanly; worth defaulting straight
  to that path for any `docs.fcc.gov/public/attachments/*.pdf` link rather than retrying WebFetch
  variations, since the PDF renders as unreadable binary through WebFetch every time.
- 2026-11-11-G: Two Senate Commerce Committee press releases on the same bill passage (the Democratic
  whip's "Cantwell Leads..." release and the bipartisan committee's "Senate Unanimously Approves..."
  release, both on commerce.senate.gov) collapsed into one corroboration unit at finalize
  (`same_domain` rule) despite covering the same vote from two press offices; treat same-domain
  institutional press releases about one action as one source going in, not two, since the gate
  will collapse them anyway.
- 2026-11-11-H: `bsky.app/profile/<handle>` profile pages render as an empty JS shell through
  WebFetch (handle only, zero posts), confirming the pattern already seen for spacex.com/updates;
  `https://public.api.bsky.app/xrpc/app.bsky.feed.getAuthorFeed?actor=<handle>&limit=15` reliably
  returns real post text and timestamps for the same accounts and should be the default fetch for
  every bluesky signals-pass channel, not the profile URL itself.
- 2026-11-11-I: A near-total-junk queue (SpaceX/Tesla stock reaction, Starship Flight 15 preview
  spam, dozens of Starlink Mini 2 review pieces) again yielded real stories almost entirely from the
  discovery pass and signals pass rather than the queue itself: a SpaceX SDA $9.9M Plaser
  laser-comms risk-reduction study (found via an "FCC satellite license order" discovery query,
  not the queue's own SpaceNews entry, which undersold the story without the dollar figure), the
  UAE's Arab Satellite 813 clearing its post-launch review, and the Senate's unanimous Weather Act
  passage codifying NOAA's commercial weather-data program (surfaced via Marcia Smith's bluesky
  feed, not the queue). Several queue leads traced to already-published stories on sight: an
  "Israel Defense" France-EO-satellite headline was the already-published Nov. 5 DGA/Airbus-Thales
  IRIS contract; "OHB stock gets EUR 554 million ESA contract for Sentinel-3" was the already-
  published Nov. 4 item; "Pentagon Backs Rocket Lab With $150M Loan" was the already-published
  Nov. 10 OSC loan item; an "Airbus awarded contract for two additional Galileo satellites" piece
  (evertiq.com, dated Nov. 2) traced to the same underlying Oct. 26 Airbus order already folded into
  the published "four more Galileo Second Generation satellites" item, just reported from the
  Airbus side with a different satellite count framing.
- 2026-11-11-J: An IHI/Nikkei Asia "to mass-produce dual-use satellites in Japan" piece was left
  undrafted: the only fetchable content was a single paywall-truncated paragraph with no figures,
  dates, or satellite counts, and the fuller picture found via search traced to IHI's own July 22
  press release (an already-stale ICEYE assembly-training milestone), not new reporting. A
  PierSight Varuna 2.0 SAR-AIS vibration-test pass was judged below the inclusion bar as a routine
  qualification-test milestone, consistent with the standing ISRO-engine-test-fire precedent.
  EOS-X Space's $120M raise (stratospheric balloon flights, diversifying into a dual-use-satellite
  division) and Firehawk Aerospace's $150M raise (tactical rocket/artillery motors, not orbital
  launch vehicles) were both judged out of scope as non-orbital, extending the standing
  balloon/missile-motor exclusion precedents to two funding-round candidates specifically.
- 2026-11-11-K: `bun scripts/finalize-sweep.ts` rejected the first attempt (`coverage` must be
  drawn from the Category enum, not freeform strings like "non-US") and the second attempt (a
  `dedup_distinct` gap: the new SpaceX SDA contract item collided with two same-week SpaceX
  `contract`-category items, the Singulus solar-cell order AND the Nov. 2 STIF valve order, and
  only the first was attested); merged cleanly on the third attempt ("merged 3 new, 1 updated, 0
  held"), 1218 items up from 1215. Confirmed via a direct `jq` read of all three new items'
  `snr`/`category`/`impact` fields and the Grain-spectrum item's grown `sources` (9, up from 7) and
  `updates` (4, up from 3) arrays, the sweep log's `corroboration_collapses` entry confirming the
  two Senate press releases collapsed to one source, and a `jq empty` parse check on all six
  touched data files (items, state, held, source_ledger, sources, candidates). `bun run build` was
  not attempted, per the 2026-09-09 CLAUDE.md procedure update.
  the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~2.3h gap, unfiltered full source list (2026-11-11, third)

- 2026-11-11-L: A WebSearch synthesis for "ISS Progress maneuver debris avoidance November 11
  2026" confidently returned a same-day-shaped NASA/Roscosmos debris-avoidance maneuver, but
  direct fetches of both cited articles (Aviation Week, Space.com) showed the actual event was
  from November 19, 2024, two years stale; the synthesis had silently re-dated an old story to
  match the query's requested date. Extends the standing WebSearch-fabricates-and-conflates-dates
  pattern specifically to a recurring headline shape (ISS debris-avoidance maneuvers happen
  periodically, so a vague-dated hit is easy to mistake for today's news); always direct-fetch and
  check the byline date before drafting this shape of story.
  A Bloomberg/GovExec/Forbes thread on Democrats-controlled Congress scrutinizing SpaceX's Golden
  Dome contracts (post-midterm) was investigated but left undrafted: every directly-fetched piece
  hedged ("could," "likely," "going to have a closer eye") with no stated investigation, vote, or
  contract action yet, the same forward-looking-political-speculation shape as the 2026-11-03-I/
  2026-11-04-I precedents. A GF Securities/SemiAnalysis-sourced "SpaceX designs Kessel rack for
  orbital data centers" rumor (Tom's Hardware, FourWeekMBA, et al.) was left undrafted as an
  unconfirmed hardware leak ("report claims," unnamed sourcing, ambiguous terrestrial-vs-orbital
  scope) with no SpaceX confirmation.
- 2026-11-11-M: `bun scripts/finalize-sweep.ts` merged cleanly on the first attempt ("merged 2
  new, 0 updated, 0 held"), 1220 items up from 1218. Confirmed via a direct `jq` read of both new
  items' `snr`/`category`/`impact`/`sources` fields (NASA ESCAPADE powered Earth flyby: SNR 5,
  official_record base, science/notable; Sierra Space Dream Chaser FAA reentry license: SNR 4,
  trade base plus `corroboration_2plus`, regulatory/notable) and a `jq empty` parse check on all
  five touched data files (items, state, source_ledger, sources, candidates); held was untouched
  (no held entries, no crossfeed facts).

## Narrow re-check, ~7.5h gap, unfiltered full source list (2026-11-12)

- 2026-11-12-A: A near-total-junk 95-candidate queue (SpaceX/Tesla stock-reaction spam, Starship
  Flight 15 preview pieces, the already-excluded Starbase data-center saga) again yielded real
  stories mostly outside the queue: a "SpaceX, Rocket Lab blast higher as NASA hands out $10
  billion in moon base awards" headline traced entirely to the already-published Nov 7 CLPS-2/
  VADR/PROMISE items (stock-reaction piece on stale news, not a new event); the four genuine finds
  (MDA/Globalstar on-orbit testing, Skylo/KT SAT, Gilat guidance cut, Kratos/Thaicom-10) all came
  from Via Satellite/satellitetoday.com trade coverage reachable only via the discovery pass's own
  WebSearch chase, not the queue entries themselves (satellitetoday pieces don't appear to be
  harvested into the queue at all; worth checking whether it needs an RSS feed added to
  sources.json).
- 2026-11-12-B: For both the MDA/Globalstar and Kratos/Thaicom-10 trade-press finds, chasing the
  company's own newsroom past the trade writeup upgraded the lead source class: MDA Space's own
  mda.space/article/... press release (first_party, verified against its registry profile domain)
  and Kratos' own kratosdefense.com press release both existed and stated the same facts with a
  named quote, confirming the standing practice of checking for a first-party original behind
  every trade-press rewrite before accepting trade as the lead. Kratos' own press release still
  classed `trade`, not `first_party`, because Kratos has no registry organization profile for the
  anti-spoof domain check to verify against (same non-registered-actor precedent as Caltech/NTT,
  2026-11-10-R/2026-11-09-A) -- a first-party-shaped page from an unregistered actor is not a
  first-party source until that actor gets a profile.
- 2026-11-12-C: Gilat's own SEC Form 6-K (filed same day as the Via Satellite writeup) stated the
  new 2026 guidance figures directly and classed `official_record` at base tier 5; the prior
  ($500-520M) guidance figure needed for the "cut" framing came only from the trade writeup, not
  the filing itself, confirming a single item can mix an official-record lead for the headline fact
  with a trade source for necessary comparison context, each fact attributed to the source that
  actually stated it.
- 2026-11-12-D: Skylo's South Korea/KT SAT distribution deal collided on the company+category
  dedup heuristic with the unrelated Nov 4 KT SAT/ST Engineering iDirect maritime satcom item
  (both `partnership`, both touching KT SAT); `dedup_distinct` at the item's top level cleared it,
  consistent with the standing prolific-actor pre-emption practice (2026-11-10-V, 2026-11-11-C).
- 2026-11-12-E: An Ars Technica piece on Anduril's night-vision satellite sensor (fetched via the
  `r.jina.ai/<url>` proxy, since arstechnica.com itself remains unfetchable directly) added a named,
  on-record quote from VP/GM Adam Thurn describing the exact eclipse-tracking gap the LWIR sensor
  closes, genuinely new attributable content beyond the Nov 10 "calibrated imagery from all three
  sensors" update already on the Aug 14 Anduril item; patched into `why_it_matters` as the living-
  document convention requires (2026-11-10-O) rather than appended as stale duplicate text.
- 2026-11-12-F: A Pakistani-astronaut-to-fly-on-Shenzhou-24 story (CMSA announcement via Xinhua/AP,
  Nov 7, first foreign national to visit China's Tiangong station) was held, not drafted or
  discarded: it is government-to-government human-spaceflight diplomacy with no stated contract or
  outcome touching a commercial provider, reseller, or prime, so it doesn't fit CLAUDE.md's
  commercial-angle-gated human-spaceflight scope, and isn't a sovereign EO/connectivity
  constellation program either (the exception that would otherwise let a sovereign program in). A
  genuine scope question for Florian, same shape as the Serbia/Artemis Accords and Singapore space
  agency precedents, not a sourcing-quality hold.
- 2026-11-12-G: A CalPERS/Bloomberg story confirming its $500M+ Grain Management investment "nearly
  doubled" following the SpaceX 800MHz spectrum deal (an update angle on the existing Oct 8 Grain
  item) was left undrafted: Bloomberg and Benzinga both 403'd on direct WebFetch, and the only
  reachable mirror (a biztoc snippet) couldn't confirm a precise multiple or dollar distribution
  beyond "$500M" and "nearly doubled," too thin to add confidently as a sourced update fact. A
  SpaceX/AST SpaceMobile FCC unlicensed-D2D-band comment filing (Broadband Breakfast, named
  spokespeople quoted) was also left undrafted: filed comments on an August 2026 NPRM with no
  vote or decision are procedural, below the inclusion bar's "a director acts or briefs today" test
  even at `noise` tier, distinct from an actual grant/denial.
- 2026-11-12-H: `bun scripts/finalize-sweep.ts` rejected the first attempt (invalid JSON from a
  stray brace in the `held[]` entry, and a missing `dedup_distinct` on the Skylo/KT SAT item) and
  the Kratos source's `first_party` misclassification (above); merged cleanly on the second attempt
  ("merged 4 new, 1 updated, 1 held"), 1224 items up from 1220. Confirmed via a direct `jq` read of
  all four new items' `snr`/`category`/`impact` fields (MDA/Globalstar: SNR 5 official-equivalent
  first-party base; Skylo/KT SAT: SNR 4; Gilat: SNR 5 official_record base; Kratos: SNR 4), the
  Anduril item's grown `sources` (4, up from 3) and `updates` (2, up from 1) arrays, the held
  queue's growth to 19 entries, and a `jq empty` parse check on all seven touched data files
  (items, held, state, source_ledger, sources, candidates, registry-candidates). `bun run build`
  was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~4h gap, unfiltered full source list (2026-11-12, second)

- 2026-11-12-I: A TechTimes piece claiming a Nov. 9 SDA Transport Layer launch reached "105 of 126
  (83%)" did not survive verification: nextspaceflight independently placed the only Nov. 9 Vandenberg
  Falcon 9 slot as USSF-627 (delayed to Nov. 11, then actually flown Nov. 12), the article itself
  could not name which contractor built the 21 satellites despite claiming to, and no other outlet
  (SpaceNews, Defense Daily, Breaking Defense, SDA.mil's own news page) carried a 5th Tranche 1
  Transport Layer mission; left undrafted as unverifiable/likely-conflated rather than amplify a
  single uncorroborated outlet's numbers, extending the standing WebSearch-synthesis-conflates-
  stories caution (2026-11-11-L) to a case caught only by cross-checking a competing confirmed
  launch's own timeline.
- 2026-11-12-J: Google News redirect URLs again failed to resolve via WebFetch (bare header, no
  content); re-finding the publisher's own URL via a second, more specific WebSearch (the exact
  headline plus outlet name) recovered a clean direct-fetchable URL every time this run, for both
  the Anadolu Agency USSF-627 piece and the Greek-language ICEYE/HIIF coverage.
- 2026-11-12-K: An ESA EOGS architecture-study contract to ICEYE and Leonardo read as a fresh
  Nov. 2026 story via a media-advisory URL, but the underlying contracts were signed Sept. 17, 2026
  with no stated dollar value; left undrafted per the standing chase-it-only-for-notable/seismic-gaps
  rule (early-stage study contract, not a production award).
- 2026-11-12-L: A govinfo.gov Federal Register PDF (FAA's Nov. 10 Starbase PEIS scoping-meeting
  update, same docket FAA-2026-12808 as the existing Oct. 13 item) read cleanly via the Read tool
  after WebFetch returned only raw PDF structure, continuing the 2026-11-11-F pattern; the matching
  federalregister.gov HTML deep link (not the govinfo PDF) was used as the cited source, and that
  HTML host scored `official_record` without an anti-spoof rejection, same as the Oct. 13 item's
  existing federalregister.gov source.
- 2026-11-12-M: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 2 new,
  1 updated, 0 held"), 1226 items up from 1224. Confirmed via a direct `jq` read of both new items'
  `snr`/`category`/`impact` fields (USSF-627: SNR 4 noise launch; ICEYE/Greece HIIF investment: SNR 4
  major financial, 4 sources) and the FAA Starbase item's grown `sources` (4, up from 3) and
  `updates` (1) arrays; a requested `corroboration_4plus` bump on the FAA update had no visible
  effect on the trace (already at its non-first-party ceiling of 4 via `corroboration_2plus`),
  consistent with the 2026-11-10-O capped-modifier precedent. A `jq empty` parse check passed on all
  seven touched data files (items, held, state, source_ledger, sources, candidates,
  registry-candidates). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure
  update.

## Narrow re-check, ~10.1h gap, unfiltered full source list (2026-11-12, third)

- 2026-11-12-N: An "FCC approves SpaceX's move on Grain's spectrum" (Advanced Television) and
  several mirror headlines overstated the action: the FCC's own Nov. 10 notice only accepted the
  transfer application for filing and opened a public comment period (petitions to deny due Dec. 1,
  oppositions due Dec. 8), confirmed by Total Telecom's more careful framing; patched the existing
  Grain item's copy to say "accepted for filing," not "approved," rather than repeat the outlet's
  overclaim.
- 2026-11-12-O: `payloadspace.com` direct-URL queue entries (Spaceium's $1 OpenPort refueling
  license, NeuralSat's €2.9M pre-seed, OwlO Cloud's stealth launch) and a European Spaceflight
  direct entry (MaiaSpace's still-unsigned ESA Launcher Challenge contract, three weeks past ESA's
  "question of days" promise) were the queue's only non-Google-News, non-Bluesky items in a
  near-total SpaceX/Tesla-stock-reaction and Starship-preview-spam ~129-candidate queue; all four
  were genuinely new and none needed a Google News redirect workaround.
- 2026-11-12-P: `blueorigin.com/news/gs1-3-hotfire-updates` 429'd on every direct fetch attempt
  (three tries), and no independent trade outlet had written up that specific Nov. 10
  valve-qualification-complete update (only WebSearch's own synthesis of the unfetched page);
  left undrafted per the never-cite-an-unfetched-page rule despite it being a genuinely new,
  dateable fact about the New Glenn/Vulcan BE-4 valve fix. Worth a direct re-fetch next sweep once
  the rate limit clears.
- 2026-11-12-Q: A second Zelenskyy Starshield-restriction claim (speed capped to 161 kph again,
  timed with the Kushner/Witkoff Moscow-Putin talks, "helps Russians kill more Ukrainians") landed
  on the same living-document item that already carried 91 sources and 40 updates; patched the
  top-level explainer to the new claim per the standing living-document convention (2026-11-10-O)
  rather than just logging an `attach`, since the quote was substantially more pointed than the
  prior BT-delay update it was superseding at the top of the explainer.
- 2026-11-12-R: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 7 new,
  2 updated, 0 held"), 1233 items up from 1226. Confirmed via a direct `jq` read of all seven new
  items' `snr`/`category`/`impact` fields and both updated items' grown `sources` (Grain: 11, up
  from 9; Starshield: 92, up from 91) and `updates` (Grain: 5, up from 4; Starshield: 41, up from
  40) arrays, and a `jq empty` parse check on all five touched data files (items, state,
  source_ledger, sources, candidates); held and registry-candidates were untouched (no held
  entries; none of the seven new items' companies had a registry profile with a like-for-like
  crossfeed metric). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure
  update.

## Narrow re-check, ~1h23m gap, unfiltered full source list (2026-11-12, fourth)

- 2026-11-12-S: A same-day NASA Moon Base release (the Nov. 7 bundle already feeding three
  existing items: VADR task orders, CLPS 2, and the PROMISE rover) also named a fourth, distinct
  task order to SpaceX only, the Cislunar Communications Deployment Demonstration (Starship
  launching Starlink-based comms satellites to cislunar space in 2028, no stated dollar value),
  surfaced only via an open-web discovery query five days after the fact; needed `dedup_distinct`
  against FOUR existing items at once (VADR, CLPS 2, PROMISE rover, plus an unrelated Nov. 4
  NASA/Viasat/SES/Astranis Ka-band relay item and an unrelated Nov. 6 White House/SpaceX Starlink-
  donation item, both sharing company+category "procurement" only) before it merged clean.
  Aviation Week's own coverage of the same NASA release added a genuinely new fact (the satellites
  are Starlink-based) that NASA's own release never specified, confirming a trade write-up of a
  primary release can still carry an independent, citable detail worth attaching as corroboration
  even when the primary source is already at its official_record ceiling.
- 2026-11-12-T: A Star Vision/Oman Lens $200M+, 20-satellite China-Oman deal (per SCMP, itself
  unfetchable, picked up only by content-mill mirrors crediting SCMP by name) looked like a
  genuine new gap but could not be confidently separated from the already-published Nov. 2
  StarVision Aerospace/Adasat Oman item: both trace to the same Beijing state-visit week, share a
  near-identical Chinese company name, and one source describes "Oman Lens" as itself an
  "affiliated entity of STAR.VISION" rather than an arms-length third party. Left undrafted rather
  than risk either double-counting one deal under two company-name spellings or citing an
  unfetchable paywalled source's dollar figure through an unverified mirror; worth a dedicated
  re-check with a working SpaceNews or SCMP fetch (both 429'd/403'd this run) before concluding
  either way.
- 2026-11-12-U: A U-Space "€24 million Series A" funding-round hit read as a fresh Nov. 12
  announcement but several independent mirrors (satellitetoday.com, fundz.net, globalautomobility.com)
  carry the identical figure with an explicit `2025-11-12` or `2025-11-13` date in their own URLs/
  bylines, a year-stale story; left undrafted. A second, unrelated U-Space/Tenchijin EO partnership
  item was already published 2026-09-10, confirming the funding hit was the stale story, not a
  missed dedup.
- 2026-11-12-V: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on three
  unattested same-company-plus-category dedup collisions on the Cislunar-comms item (see -S
  above); merged cleanly on the second attempt ("merged 3 new, 1 updated, 0 held"), 1236 items up
  from 1233. Confirmed via a direct `jq` read of all three new items' `snr`/`category`/`impact`
  fields and the AST SpaceMobile Blacklift item's grown `sources` (5, up from 4) and `updates` (2,
  up from 1) arrays, plus a `jq empty` parse check on all seven touched data files (items, held,
  state, source_ledger, sources, candidates, registry-candidates); held and registry-candidates
  were untouched (no held entries; none of the three new items' companies had a registry profile
  with a like-for-like crossfeed metric). `bun run build` was not attempted, per the 2026-09-09
  CLAUDE.md procedure update.

## Narrow re-check, ~6.5h gap, unfiltered full source list (2026-11-13)

- 2026-11-13-A: A SpaceNews "UARX Space Marks a Milestone..." piece dated Nov. 12 read as a fresh
  OSSIE-D maiden-flight event but, once chased, turned out to narrate a subsystem performing well
  on a flight that actually launched Oct. 1 aboard Transporter-18 (and had a since-resolved
  ground-station comms anomaly, per a separate SpaceNews piece found only by searching the
  company name plus "anomal"). A company-milestone feature with a present-tense "achieves" framing
  is not proof the underlying flight is new; search for the actual launch/event date before
  drafting any "marks a milestone" or vendor-performance-recap shaped piece as today's news.
- 2026-11-13-B: The near-total-junk queue this run (SpaceX/Tesla merger speculation wire pickups,
  Starship Flight 15 preview spam, dozens of identical "SpaceX $74B Texas/Arizona AI campus"
  rewrites already excluded per 2026-11-06-H) again yielded its only genuine finds from direct
  trade-source queue entries (Via Satellite: Revolv Space Series A, Gatehouse Satcom/Satlab
  acquisition, the Ukraine Starshield EPC Summit update) rather than Google News or Bluesky.
  Merger-speculation pieces ("could announce as soon as December," "sources say") with no
  confirming action from either company were left undrafted as unconfirmed rumor, same treatment
  as the standing forward-looking-political-speculation precedent.
- 2026-11-13-C: A discovery-pass India-Brazil Skyroot/Concert Technologies micro-launcher MoU
  (signed at IAC 2026 in Antalya in early October, reported fresh via ANI on Nov. 12) was left
  undrafted despite being a genuine non-US launch-vehicle development: financing, production, and
  final vehicle design were all still explicitly undecided per the source, making it too thin a
  non-binding MoU to chase a month-plus stale under the notable/seismic-only chase-it exception.
- 2026-11-13-D: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 2 new,
  3 updated, 0 held"). Confirmed via a direct `jq` read of both new items' `snr`/`category`/
  `impact` fields (Revolv Space Series A, Gatehouse Satcom/Satlab acquisition, both SNR 4 on
  `corroboration_2plus` from two distinct trade sources) and all three updated items' grown
  `sources`/`updates` arrays (Starlink/Ukraine: 94 sources, 42 updates; EU Commission GOVSATCOM:
  6 sources, 3 updates; AST SpaceMobile Blacklift: 6 sources, 3 updates, held at its first-party
  ceiling of 5), plus a `jq empty` parse check on all seven touched data files (items, held, state,
  source_ledger, sources, candidates, registry-candidates); held and registry-candidates were
  untouched (no held entries; neither new item's companies had a registry profile with a
  like-for-like crossfeed metric). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md
  procedure update.

## Narrow re-check, ~5h gap, unfiltered full source list (2026-11-13, second)

- 2026-11-13-E: ISRO's own first-party page naming a PSLV ground test "following anomalies in
  the third stage during the PSLV-C61/EOS-09 and PSLV-C62/EOS-N1 missions" is itself the dateable
  event even though this platform never drafted either of those two underlying failures (both
  predate this site's 2026-07 launch); published as a standalone item off the fix-test fact alone,
  not held for lacking prior context, since the test (and its anomaly-history framing) is fully
  attested by ISRO's own release. Tripped the standing same-company-plus-category dedup heuristic
  against the Nov. 10 GSLV-F19 cryogenic-engine item purely on shared company ISRO + category
  `launch`; one `dedup_distinct` cleared it (different vehicle, different underlying fact: a GSLV
  upper-stage flight acceptance test for a named upcoming mission vs. a PSLV third-stage redesign
  test addressing two unrelated past failures).
- 2026-11-13-F: A SpaceNews "AST SpaceMobile presses case for developing own launch vehicle" piece,
  read in full, turned out to be a routine extension of the already-published Nov. 6 Blacklift
  unveiling, EXCEPT for one new, independently-checkable fact buried in it: the Virginia Spaceport
  Authority's on-record contradiction of CEO Avellan's claim that Blacklift will launch from
  Wallops Island ("early, preliminary conversations" only). Worth continuing to read a seemingly-
  redundant follow-up piece on an open story in full rather than skipping it on headline-shape
  alone, since the genuinely new fact can be a single contradicting quote, not a new figure.
  `bun scripts/finalize-sweep.ts` rejected the first draft attempt on the ISRO dedup collision
  above; merged cleanly on the second attempt ("merged 1 new, 3 updated, 0 held"), 1239 items up
  from 1238. Confirmed via a direct `jq` read of the new PSLV item's `snr`/`category`/`impact`
  fields (SNR 5, first_party base, launch/notable) and all three updated items' grown `sources`/
  `updates` arrays (Blacklift: 7 sources, 4 updates; Boca Chica: 6 sources, 3 updates; Starlink/
  Ukraine: 96 sources, 43 updates). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md
  procedure update.

## Narrow re-check, ~9.5h gap, unfiltered full source list (2026-11-13, third)

- 2026-11-13-G: Four of the YouTube signals channels flagged 404 at the harvester level since
  2026-10-13-A (Scott Manley, Tim Dodd, Marcus House, Felix Schlang) came back with real entries
  this run per `candidates-context`'s health block, while Eric Berger's and Andrew Parsonson's
  stayed stale (newest entries 2024 and May 2026 respectively). Worth treating the harvester-level
  404 as per-channel and possibly transient rather than a blanket "YouTube is unreachable" status;
  check each channel's own `newest_entry` in the health block before writing one off.
- 2026-11-13-H: Both ULA's Vulcan/Amazon Leo return-to-flight and SpaceX's Starship Flight 15
  double-catch attempt dominated the queue (dozens of Google News/Bluesky hits) but neither had
  actually flown as of this sweep's `now` (Vulcan NET Nov. 14 17:32 UTC, Starship NET Nov. 13
  22:45 UTC, confirmed via a direct Launch Library query); left both undrafted per the standing
  no-preview-coverage rule despite the volume, including a "Rocket Lab Marks 100th Electron
  Launch" headline that likewise previewed an unflown Nov. 14 iQPS mission, not a completed one.
- 2026-11-13-I: A same-day TravelPulse "Southwest Airlines Achieves New Milestone in Starlink
  Wi-Fi Rollout" piece (403'd directly) traced via search to the same 47-aircraft figure Southwest
  itself gave AirlineGeeks on Oct. 17, repackaged around a Nov. 12 in-flight gaming charter stunt
  with no updated fleet count; left undrafted as a thin marketing recap rather than a genuine
  rollout milestone, the same shape as the standing thin-marketing-stunt exclusion.
- 2026-11-13-J: A Mynaric EIN Presswire release ("CONDOR optical terminal achieves bidirectional
  space-to-ground data transfer," Nov. 11) and a W.Media piece on a Japanese "mega-constellation"
  consortium both turned out to be vendor/outlet restatements of facts already fully published:
  the Mynaric terminal is the same K2 Gravitas/Cailabs demo SES announced Nov. 4
  (`2026-11-04-ses-optical-comms-demo-k2-gravitas`), and the W.Media consortium is the same
  five-company NTT/Mitsubishi Electric/MUFG/DBJ MOU already published Nov. 9. Worth the reminder
  that a company's own wire release restating a customer's earlier announcement, or a second
  outlet's recap of an already-fully-detailed MOU, needs a company/program grep against
  `items.json` before drafting, not just a fresh-looking dateline.
- 2026-11-13-K: A Kyiv Post/United24 Media pair on Ukraine's HUR disclosing none of Russia's 30
  launched Rassvet-3 satellites reached their planned 800km orbit (26 stuck at 500-520km, two
  deorbited) folded cleanly into the 10-day-old Rassvet-4 ITU-filing item via `attach`+`patch`+
  `bump: "reinforcement"`, moving it 2→3; both outlets were independently bylined, not a wire pair,
  despite covering the same HUR report.
- 2026-11-13-L: A WebSearch-surfaced "ICEYE US raises $536 million" claim (Nov. 12) traced only to
  low-quality funding-tracker aggregator snippets (fundz.net-style sites); no outlet's own page
  could be found stating the figure directly, and SpaceNews's piece on ICEYE US's manufacturing
  expansion was paywalled beyond a lede that never mentioned a dollar amount. Left undrafted per
  the standing never-cite-an-unfetched-page rule rather than trust an aggregator's own number.
- 2026-11-13-M: A Daily Upside "Blue Origin Grounds Commercial Space Station Plans" piece that
  read as same-day corroboration for SpaceNews's real Nov. 13 "Blue Origin bows out of NASA
  commercial space station competition" scoop was actually a recirculated October 2023 Reuters
  story (Blue Origin reassigning most of the Orbital Reef team), caught only by checking the
  article's own stated byline date; Digg's own write-up (dated correctly, with its own "betting
  the Moon beats LEO real estate" framing) was used as the genuine second source instead. A sharp
  reminder that a same-topic, similarly-titled piece can still be stale-shaped resurfacing even
  when the real underlying story broke that same day elsewhere.
- 2026-11-13-N: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on one tagline at
  149 chars (max 140); merged cleanly on the second attempt ("merged 6 new, 1 updated, 0 held"),
  1245 items up from 1239. Confirmed via a direct `jq` read of all six new items'
  `snr`/`category`/`impact` fields and the Rassvet-4 item's grown `sources` (3, up from 1) and
  `updates` (1) arrays, plus a `jq empty` parse check on all seven touched data files (items, held,
  state, source_ledger, sources, candidates, registry-candidates). `bun run build` was not
  attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~2h gap, unfiltered full source list (2026-11-13, fourth)

- 2026-11-13-O: A near-total-junk 68-candidate queue (Starship Flight 15 preview coverage, dozens of
  SpaceX/Tesla merger-speculation wire pickups, stock-analyst-call pieces, and Starlink/Ukraine saga
  rehash) traced every apparently-new lead to something already published: the Boca Chica "1,200
  acres, not the beach" clarification and the Zelenskyy mid-talks restriction claim were both already
  folded into their respective living-document items by an earlier sweep that same day. The only
  genuinely new, fetchable fact came from the mandatory signals-pass leg, not the queue: SpacePolicyOnline's
  bluesky account (Marcia Smith, verbatim via `getAuthorFeed`) gave the exact cause of ULA's Vulcan
  scrub to Nov. 14 ("power interruption in the Air Liquide gaseous nitrogen (GN2) plant causing a loss
  of their high-pressure pumps"), a detail a half-dozen WebSearch queries for the same fact only ever
  returned as unattributed synthesis, never from a page that would directly confirm it on fetch. Worth
  remembering that a signals-pass whitelisted bluesky account can out-source the open web on a fast-
  moving technical detail like a launch scrub cause.
- 2026-11-13-P: `bsky.app/profile/<handle>` post URLs needed for an `attach` citation aren't visible
  from the `getAuthorFeed` JSON reply by default; asking the fetch tool explicitly for the post's `uri`
  (`at://did/app.bsky.feed.post/rkey`) and reconstructing `bsky.app/profile/<handle>/post/<rkey>` from
  it worked cleanly, extending the 2026-11-11-H lesson on using the API endpoint over the profile page.
- 2026-11-13-Q: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new, 1
  updated, 0 held"). Confirmed via a direct `jq` read of the ULA Vulcan item's grown `sources` (4, up
  from 3) and `updates` (1) arrays and the sweep log's `signals`/`discovery` blocks (17 channels
  checked, 8 discovery queries, 0 new candidates). A zero-new-item sweep with a single routine update
  is an honest result for a ~2-hour gap dominated by unflown-launch preview spam, not a sign something
  was missed.

## Narrow re-check, ~6.5h gap, unfiltered full source list (2026-11-13, fifth)

- 2026-11-13-R: Starship Flight 15 lifted off at 22:47 UTC and deployed its 26 Starlink V3 satellites
  cleanly, but SpaceX aborted the Super Heavy booster's tower-catch attempt (cause unclear) and
  diverted it to a Gulf of Mexico splashdown; the ship's own catch attempt remains pending ~22 hours
  out, well past this sweep's window, so `flights_successful` was deliberately left unattested on the
  vehicle crossfeed fact (only the monotonic `flights_total: 15` was attested) rather than guess at a
  final mission outcome that will only be known on a later sweep. The Launch Library entry itself
  (not just press coverage) already carried the abort/splashdown narrative text, confirming it is
  usable as an aggregator-tier LEAD for an in-progress multi-stage mission's partial outcome, not just
  the generic pre-launch mission description.
- 2026-11-13-S: A same-day satellitetoday.com "Office of Space Commerce Picks 4 Companies for
  Regulatory Pilot" piece read as fresh (dateline Nov. 13) but was a one-day-later trade rewrite of
  the already-published Nov. 12 item (`2026-11-12-osc-space-commerce-certification-pilot-cohort`,
  already at its official_record SNR 5 ceiling) with identical companies (Cowboy Space, Portal Space
  Systems, Redwire/SpaceMD, Starcloud) and the same Taylor Jordan quote; caught only by an
  items.json grep on the shared company (Redwire) before drafting, not by the headline looking novel.
  Worth the reminder that a trade outlet's own write-up of an official release can still lag the
  release itself by a full day and read as "today's news" in the queue.
- 2026-11-13-T: Andrew Jones's Bluesky post on CNSA's Tianwen-4 international payload call (Callisto
  lander added, Uranus flyby probe dropped) needed the `getAuthorFeed` verbatim-text re-fetch
  discipline (2026-11-13-P) to get the exact post text rather than a WebFetch paraphrase; the post's
  own linked `cnsa.gov.cn` URL itself `ECONNRESET`'d on every direct-fetch attempt (consistent with
  the standing pattern of Chinese government sites being intermittently unreachable), but an
  independent Italian outlet (hwupgrade.it, dated the same day, citing the same CNSA notice with
  additional instrument detail) gave real corroboration without needing the primary page. Classed
  Jones `whitelist`/`observer` (he is reporting CNSA's own action, not speaking for CNSA itself) and
  hwupgrade.it `informal` (no established-outlet precedent in this file). Also confirmed a
  WebSearch-synthesis claim about an FCC "36 next-gen Starlink gateways" grant (PCMag, 403'd on
  direct fetch) could not be distinguished from the already-known Jan. 2026 gigabit approval via any
  fetchable source; left undrafted per the never-cite-an-unfetched-page rule. A WSJ-sourced "Democrats
  order Musk to preserve Starshield records" piece recirculating via Google News traced entirely to
  the already-published Nov. 4-5 CNN/WSJ scoop (Blumenthal/Whitehouse/Shaheen/Coons letter already on
  the living-document item); left undrafted as a stale resurfacing, not a new Nov. 13 development.
- 2026-11-13-U: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on a same-company
  (SpaceX) + category (`launch`) dedup collision against `2026-11-06-spacex-ussf-432-vandenberg` (a
  second, older Falcon 9 Space Force launch in the trailing 7 days beyond the one already attested
  against `2026-11-12-spacex-ussf-627-vandenberg`); merged cleanly on the second attempt after adding
  both `dedup_distinct` entries ("merged 3 new, 0 updated, 0 held"), 1248 items up from 1245.
  Confirmed via a direct `jq` read of all three new items' `snr`/`category`/`impact`/`kind` fields
  (Starship Flight 15: SNR 4, aggregator base plus `corroboration_2plus`; Space42: SNR 4, trade base
  plus corroboration; Tianwen-4: SNR 4, whitelist/observer floor) and a `jq empty` parse check on all
  seven touched data files (items, held, state, source_ledger, sources, candidates,
  registry-candidates); held and registry-candidates were untouched (no held entries; none of the
  three new items' companies had a registry profile with a like-for-like crossfeed metric beyond the
  Starship `flights_total` monotonic-counter fact). `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~5h08m gap, unfiltered full source list (2026-11-14)

- 2026-11-14-A: A WebSearch synthesis flatly claimed "Vulcan Centaur VC6L launched carrying 40
  LeoSat satellites for Amazon Leo" on Nov. 13, directly contradicting a same-query result two
  lines below it ("ULA scrubs Vulcan's Amazon Leo launch hours before liftoff, retries Saturday")
  and a direct Launch Library fetch (status "Go for Launch", NET Nov. 14 17:32:30 UTC, unchanged
  from the 2026-11-13-Q scrub already published). Trusted the direct Launch Library fetch and a
  second WebSearch pass over the synthesis's own contradiction rather than draft a launch that
  hadn't happened; extends the standing WebSearch-fabricates/conflates-dates caution to a case
  where the tool's own two result snippets disagreed with each other in the same response.
- 2026-11-14-B: A single WebFetch pass on a TASS article about the Soyuz-2.1b/KOEN/Kinosputnik
  launch rendered the date as "November 14, 2024" even though the launch, confirmed independently
  via Interfax (04:16 Moscow Time) and RussianSpaceWeb's own 2026 launch table, was same-day
  2026-11-14; treated as a WebFetch rendering artifact rather than a real two-year discrepancy and
  dated the item on the corroborated 2026-11-14 date. Worth the reminder that a single fetch's
  own stated date can be wrong even when every other fact it reports checks out.
- 2026-11-14-C: `spacenews.com` 429'd on three separate direct WebFetch attempts spread across the
  run (not just back-to-back retries) for a single story (Trusted Space/Falcon ExoDynamics), long
  enough that a genuinely distinct SpaceNews headline on the same deal was visible in search
  results but never readable; published off the PR Newswire wire release alone at an honest
  `crawl: "found_none"` (SNR 3) rather than cite the unread SpaceNews page. Worth a same-topic
  re-check next sweep once the rate limit clears, since SpaceNews very likely has independent
  reporting beyond the wire text here.
- 2026-11-14-D: The signals pass's RussianSpaceWeb/bluesky leg (Anatoly Zak) again out-sourced the
  queue and discovery pass for a same-day Russian launch: his bluesky post linked a truncated
  russianspaceweb.com URL that 404'd verbatim, but his site's own main 2026 launch table (not the
  dead link) gave the exact vehicle, payload names, and site; Roscosmos's own "first time private
  spacecraft were the main payload" framing and a subsidy quote from director Dmitry Bakanov came
  only from TASS/Interfax, not from Zak's page. Confirms a whitelisted tracker's post is often the
  trigger to go looking, not the full story itself.
- 2026-11-14-E: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 2 new,
  1 updated, 0 held"), 1250 items up from 1248. Confirmed via a direct `jq` read of both new items'
  `snr`/`snr_trace`/`category`/`impact` fields (Roscosmos/KOEN/Kinosputnik: SNR 4, mainstream base
  plus `corroboration_2plus`; Trusted Space/Falcon ExoDynamics: SNR 3, wire_pr base minus
  `corroboration_none`) and the Starship Flight 15 item's grown `sources` (7, up from 3) confirming
  the booster-explosion and Hawaii-ground-stop patch. A `dedup_distinct` against the same-company
  (Roscosmos) + category (`launch`) Nov. 7 GLONASS-K/Plesetsk item was attested up front and cleared
  on the first submit. A `jq empty` parse check passed on all six touched data files (items, state,
  held, source_ledger, sources, candidates); registry-candidates was untouched (no crossfeed facts).

## Narrow re-check, ~8h17m gap, unfiltered full source list (2026-11-14, second)

- 2026-11-14-F: A 93-candidate queue was almost entirely Starship Flight 15 aftermath (dozens of
  Google News/Bluesky rewrites of the booster-explosion/Gulf-splashdown story, already fully
  reflected on the existing item) and junk (stock-prediction listicles, a BBC sky-watching piece, a
  GTA6/ISRO-budget comparison, routine Federal Register airworthiness/fisheries notices, a Blue
  Vigil LLC tethered-drone FAA petition). A Xinhua "China-Thailand space cooperation turns tangible
  projects" roundup traced its only concrete claim (the GISTDA CubeSat-1/GalaxySpace launch) to an
  August 25, 2026 event; left undrafted as an evergreen retrospective with no new dateable fact,
  same treatment as the standing science-evergreen exclusion extended to geopolitical-cooperation
  recaps.
- 2026-11-14-G: The only genuine new find was European Spaceflight's own Avio/Vega C/IRIDE launch-
  slip piece (Ranzo's Nov. 11 earnings-call quote, picked up by the harvester's direct feed fetch of
  europeanspaceflight.com, not the signals leg). A second apparent corroborating hit (archyde.com)
  403'd on direct fetch, so the crawl landed `found_none`; Andrew Parsonson's own same-day bluesky
  post about his own article was correctly NOT counted as independent corroboration or a whitelist
  source, extending the 2026-11-06-M precedent for the exact same author/outlet pair. `next_flight_date`
  crossfeed was left empty rather than invent a precise date from Ranzo's "very close to Christmas
  Day" phrasing.
- 2026-11-14-H: Confirmed the signals-pass budget-rotation logic from first principles rather than
  from a prior entry: when a signals.json person's `fetchable` channel is the exact same domain as a
  regular sources.json feed the harvester already fetched this run (europeanspaceflight.com for
  Parsonson, spacepolicyonline.com for Marcia Smith), it's legitimate to drop that one duplicate leg
  from the 15-fetch budget and rely on the harvester's own fetch of the identical URL, rotating the
  saved budget onto channels with no such overlap (here, nothing extra was found either way).
  Fetched all 15 remaining channels via the `getAuthorFeed` API / site pages; nothing else was new
  beyond stories already published in prior sweeps (CNSA Tianwen-4 Callisto call, Blue Origin CLD
  exit, ULA Vulcan scrub cause, MaiaSpace delay, OHB Sentinel-3 NGT, Mynaric/SES optical demo,
  USSF EW orchestration vendors). A held.json entry from 2026-07-16 on Ma Xingrui (CNSA/CASC,
  scope question re: commercial-space angle) still has no Florian ruling; a Nov. 5 escalation to a
  formal bribery indictment (via Andrew Jones's bluesky, itself untouched this far from the window)
  doesn't change the underlying scope question, so no new held entry or action was taken.
- 2026-11-14-I: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on `coverage: ["launch",
  "eo"]` ("eo" is a tag, not a category); merged cleanly on the second attempt after trimming coverage
  to `["launch"]` ("merged 1 new, 0 updated, 0 held"), 1251 items up from 1250. Confirmed via a direct
  `jq` read of the new item's `snr`/`snr_trace`/`category`/`impact` fields (SNR 2, trade base minus
  `corroboration_none`, launch/noise) and a `jq empty` parse check on all seven touched data files
  (items, held, state, source_ledger, sources, candidates, registry-candidates); registry-candidates
  was untouched (crossfeed facts list was empty, honestly noted rather than inventing a precise
  `next_flight_date`). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~3h18m gap, unfiltered full source list (2026-11-14, third)

- 2026-11-14-J: A near-total-junk 58-candidate queue (Starship Flight 15 aftermath rehash, Starlink/
  Ukraine saga rehash, off-topic Tesla/SpaceX-merger-speculation chatter and stock-analyst pieces,
  spam-shaped Bluesky reaction posts) yielded zero new items but five genuine update-worthy facts, all
  found by chasing queue headlines past their first line rather than from the signals or discovery
  passes: SpaceX disclosed the Flight 15 booster-catch abort cause (an automated GNC trigger, not a
  hardware fault, per Dan Huot via Spaceflight Now) distinct from the "not disclosed" framing already
  published; ULA's Vulcan slipped a third time (network communication issue, now NET Nov. 15), confirmed
  independently by Marcia Smith's bluesky verbatim before any trade outlet's own write-up; Zelenskyy's
  Nov. 14 Reuters remarks added a sharper political-recognition framing ("already partially recognising
  the temporarily occupied territories as not ours") beyond the already-published technical/air-defense
  framing; a discovery-pass Equatys/D2D query surfaced Space42's own Q3 earnings release upgrading the
  Sept. 16 "commit up to $1 billion" MOU-shaped item to a signed "binding agreement," found via two
  wire-style republications (Sharjah24, Defense Arabia) rather than Space42's own newsroom (no registry
  org profile exists for Space42, so even a first-party-shaped page would cap at informal per the
  standing no-registry-host workaround); and a Kyiv Post direct fetch surfaced a named Ukrainian Air
  Assault Forces commander's on-record, if thin, Rassvet timeline assessment. Astrome's Rs 64.05 crore
  AI-ELINT grant (Adda247 queue entry) and the India ELINT headline were both confirmed stale resurfacings
  of the already-published Nov. 12 item on an items.json grep. A Peter Thiel/Founders Fund 13F disclosure
  ($17B of SpaceX stock reduced across Q3, confirmed via Yahoo Finance/24/7 Wall St.) was left undrafted:
  it's a secondary-market investor's portfolio filing, not a transaction by the tracked company itself,
  the filing states no reason, and it fails the "director acts on this" test, same treatment as the
  2026-11-12-G CalPERS/Grain precedent for investor-position stories.
- 2026-11-14-K: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new, 5
  updated, 0 held"), 1251 items unchanged (update-only sweep). Confirmed via a direct `jq` read of all
  five updated items' grown `sources`/`updates` arrays (Vulcan: 7 sources/2 updates; Starship Flight 15:
  9 sources/2 updates; Starlink/Ukraine: 97 sources/44 updates; Equatys: 5 sources/1 update; Rassvet-4: 3
  sources/2 updates) and the sweep log's `signals`/`discovery` blocks (17 channels checked, 3 X handles
  attempted, 8 discovery queries, 0 new candidates). A `jq empty` parse check passed on all six touched
  data files (items, held, state, source_ledger, sources, candidates); registry-candidates was untouched
  (no crossfeed facts on any of the five update-only items). `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.
  `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~5h21m gap, unfiltered full source list (2026-11-14, fourth)

- 2026-11-14-L: `finalize-sweep.ts` rejected a first draft attempt for quoting SpaceX's own X post
  verbatim ("Mechazilla catches Starship!") inside `what_happened`: the exclamation-mark gate applies
  even to a direct, attributed first-party quote, not just to agent-authored hype. Paraphrasing the
  quote ("confirmed the catch...writing that its tower...had caught Starship") cleared it on the next
  attempt. Worth defaulting to paraphrase-with-attribution rather than verbatim-quote whenever a
  source's own exclamatory language is the only way to state a fact.
- 2026-11-14-M: A same-day queue/discovery/signals triage (86-candidate queue, almost entirely Google
  News/Bluesky rewrites of the Starship Flight 15 ship-catch story) correctly separated the mission's
  two distinct facts: the booster catch failure (already published 2026-11-13) and the ship's own
  tower catch, the first-ever recovery of an orbital-class rocket's upper stage, confirmed directly via
  SpacePolicyOnline's own queue-harvested piece (raw_excerpt alone gave the full story: Ship 42, 14
  orbits, ~22.5 hours, Mechazilla) plus direct fetches of Teslarati and a second, distinct CNBC article.
  Patched the existing item's headline/impact (notable to major) rather than draft a new one, since it
  is the same Flight 15 event. Separately, a UPI/LBC "Zelensky accuses SpaceX of lying" pair that read
  as a fresh escalation in the Starlink/Ukraine saga turned out to be a word-for-word match for facts
  an earlier same-day sweep had already folded into the item's top-level `what_happened` ("they say it
  is some kind of technical issue...SpaceX has denied introducing new restrictions"); always diff a
  seemingly-new saga quote against the item's current full copy, not just its `updates[]` log, before
  drafting. A discovery-pass "Amazon Leo Vulcan launch" hit (UPI photo captioned with today's date,
  several outlets describing it in past tense) was confirmed unflown via a direct Launch Library check
  (still "Go for Launch", NET the next day) before being left undrafted, extending the standing
  WebSearch-conflates-unflown-launches-with-completed-ones caution to wire-photo-caption artifacts
  specifically.
- 2026-11-14-N: Rocket Lab's 100th Electron launch (iQPS's 11th satellite, "The Mountain God Rises")
  cleared as a new `notable`-impact item once Launch Library's own launch record confirmed mission
  success (space.com/starlust syntheses alone didn't state it); `rocketlabcorp.com/updates/` still
  403's directly, so the lead stayed the Launch Library record with space.com (mainstream) and
  Starlust (informal, per standing precedent) as corroboration. `bun scripts/finalize-sweep.ts`
  rejected the first draft attempt on the exclamation-mark quote above; merged cleanly on the second
  attempt ("merged 1 new, 1 updated, 0 held"), 1252 items up from 1251. Confirmed via a direct `jq`
  read of both items' `snr`/`category`/`impact` fields and the Starship item's grown `sources` (12, up
  from 9) and `updates` (3, up from 2) arrays, the registry-candidates file's new Electron
  `flights_total: 100` monotonic-refresh proposal, and a `jq empty` parse check on all seven touched
  data files (items, held, state, source_ledger, sources, candidates, registry-candidates); held was
  untouched (no held entries). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md
  procedure update.

## Narrow re-check, ~6h20m gap, unfiltered full source list (2026-11-15)

- 2026-11-15-A: A 73-candidate queue was almost entirely Starship Flight 15 ship-catch rehash
  (already published 2026-11-14) and the 100th Electron/iQPS launch (already published 2026-11-14,
  confirmed by matching the Launch Library mission title "The Mountain God Rises" to the existing
  item despite the queue calling it "iQPS Launch 10" vs. the item's "10th dedicated Electron mission
  for iQPS" framing); a Falcon 9 NROL-136 Launch Library entry was still NET Nov. 21, not yet flown.
  Bluesky's "satellite constellation" search leg surfaced an AFU-commander Rassvet quote that an
  items.json grep confirmed was already folded into the 2026-11-03 Rassvet-4 item's latest update
  verbatim. A Yahoo Finance "Simply Wall St." AI-written piece flatly claimed SpaceX had "signaled
  plans to retire Falcon 9," but a direct fetch found zero named source or SpaceX statement behind
  it (just unattributed analyst synthesis); left undrafted per the never-state-an-unattributable-claim
  rule rather than treat an AI-generated finance-site summary as reporting.
- 2026-11-15-B: All 3 HTML-only sources (Planet Labs Pulse, BlackSky News, EUSPA procurement) and 14
  of the 17 signals-pass fetchable channels (dropping Marcia Smith's spacepolicyonline.com site leg
  and Andrew Parsonson's europeanspaceflight.com site leg as duplicates of this run's own harvested
  feeds of the same two domains, both 304-unmodified, extending 2026-11-14-H) returned nothing newer
  than the window start; RussianSpaceWeb's own page rendered a "November 24, 2026" dateline on a
  Progress MS-36 preview despite the site's own "last updated November 13" stamp, a future-dated
  rendering artifact in the same family as 2026-11-14-B, not evidence of real content from the future.
- 2026-11-15-C: The 8-query discovery pass (full matrix) surfaced six stories that all traced to
  items already published in prior sweeps (CesiumAstro Series D, Northwood Series C, Revolv Space
  Series A, the France/Airbus-Thales IRIS contract, OHB's Sentinel-3 award, China's 29th Guowang
  batch) plus one genuine new development: Bloomberg's Nov. 12 and Nov. 14 reporting (read via
  Investing.com's Reuters pickup and a Yahoo Finance republish carrying the original Bloomberg
  byline, Bloomberg's own domain 403'd on direct fetch both times) that SpaceX-Tesla merger talks
  have advanced from the Oct. 20 "special committees formed" stage to negotiating price and control,
  with a deal possibly announced as early as December to coincide with Tesla's Dec. 3 annual meeting.
  Treated this as an attach-only update to the standing `2026-10-20-spacex-tesla-merger-committees`
  living-document item (same ongoing merger-talks story, same pattern as the Starlink/Ukraine and
  Rassvet sagas) rather than a new item, even though the gap since that item's last update is well
  past 7 days: the dedup rule's day windows are for distinguishing discrete events, not for capping
  how long a single continuing negotiation can keep accreting updates.
- 2026-11-15-D: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new, 1
  updated, 0 held"), 1252 items unchanged (update-only sweep). Confirmed via a direct `jq` read of
  the merger-committees item's grown `sources` (11, up from 8) and `updates` (5, up from 4) arrays
  with `snr`/`impact` correctly unchanged at 4/major (an attach-only patch, no score-moving fields
  touched), and a `jq empty` parse check on all six touched data files (items, held, state,
  source_ledger, sources, candidates); registry-candidates was untouched (no crossfeed block on an
  update). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~9h gap, unfiltered full source list (2026-11-15, second)

- 2026-11-15-E: A near-total-junk ~90-candidate queue (almost entirely Starship Flight 15 ship-catch
  rehash, already published 2026-11-13/14, plus off-topic CGTN general-China and Futurism filler, zero
  entries from any direct trade/IR/regulatory feed despite the harvester fetching all of them) confirms
  2026-11-13-O's pattern once more: even a near-total-junk queue needs full per-candidate triage, but
  this time it genuinely yielded nothing beyond one signals-pass find.
- 2026-11-15-F: Re-checked the Star Vision/Oman Lens 20-satellite, $200M+ AI-constellation story flagged
  in 2026-11-12-T for a dedicated re-check: SCMP still 403's on every direct fetch, but a targeted search
  established "Oman Lens" is a distinct, pre-existing Omani startup (operates satellite OL-1, launched
  2024 from China) from "Adasat Oman" (the signer on the already-published Nov. 2 StarVision/Space Silk
  Road item). That distinction alone doesn't resolve whether the SCMP-reported 20-satellite/$200M+ deal
  IS the same Nov. 2 Beijing state-visit agreement (same companies, same program name, same scholarship/
  training numbers) reported from Oman Lens's angle, or a second, separate StarVision deal; left
  undrafted again rather than risk either double-counting one deal or citing an unfetched SCMP figure
  through content-mill mirrors. Worth a direct SpaceNews or SCMP fetch, or an Oman-side primary source,
  before ruling either way.
- 2026-11-15-G: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new, 1
  updated, 0 held"), 1252 items unchanged (update-only sweep). Confirmed via a direct `jq` read of the
  Cosmos 2612/ICEYE-X36 item's grown `sources` (19, up from 18) and `updates` (11, up from 10) arrays
  with `snr` correctly unchanged at 4 (already at its non-first-party ceiling, no bump requested), and a
  `jq empty` parse check on all six touched data files (items, state, source_ledger, sources,
  candidates); held was untouched (no held entries; the update carried no crossfeed-eligible fact).
  `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Deep sweep (triggered by two prior zero-new sweeps), ~2h50m gap (2026-11-15, third)

- 2026-11-15-H: A 957-candidate deep-mode queue (dominated by hundreds of Starship Flight 15
  ship-catch and Vulcan/Amazon Leo return-to-flight rehash) still rewarded full per-candidate
  triage: an IHI press release (ihi.co.jp, Nov. 12) disclosed a new SAR-satellite demonstration
  lab in Tokyo and domestic assembly/testing of 2 of 4 ICEYE-procured satellites toward a
  contract that could grow to 24, while Nikkei separately reported (not confirmed by IHI's own
  page) a much larger 100-satellite/2030 dual-use ambition; led with IHI's own release and
  attributed the bigger, unconfirmed figure to Nikkei by name rather than merging the two into
  one stated fact, the same "first-party doesn't confirm the bigger number" caution as the
  2026-10-16-M RATLOG case, just inverted (here the SECONDARY source has the bigger number).
- 2026-11-15-I: Classed IHI's own ihi.co.jp press release `trade` rather than `first_party`,
  pre-empting the anti-spoof domain check rather than spending a submit-reject cycle on it: IHI
  has no `src/data/registry` organization entity, so there is no registry-recorded website for
  the gate to match against, the same no-registry-host workaround as the 2026-10-22-L National
  Academies case. Worth checking for a registry entity BEFORE attempting `first_party` on any
  company's own domain, not just after a rejection.
  Separately, a Payload-exclusive-shaped Canadian lunar-rover redesign story (CSA pivoting from
  a 4-ton/2034 to a 2-ton/earlier design) had two apparent corroborating hits
  (newspaceeconomy.ca, econotimes.com) that both explicitly stated "Payload reported" as their
  own source; correctly treated as non-independent and scored `crawl: "found_none"` (honest SNR
  2) rather than credited as `corroboration_2plus`, extending the wire-rewrite-collapse logic to
  a case where the rewrite says so in its own text rather than needing title-similarity
  detection.
- 2026-11-15-J: A dozen-plus discovery-pass leads that read as fresh on first WebSearch snippet
  (Pakistan's first foreign astronaut on Shenzhou-24, a Bridgit Mendler/Northwood profile piece,
  Isaacman's MAX POWER remarks, a Lynk/Omnispace merger, Amazon's Globalstar acquisition, a
  Globalstar-Rocket Lab FCC petition, France's IRIS contract, ESA/MaiaSpace's launcher-challenge
  delay, AST SpaceMobile's Q3 "45 satellites by mid-2027" figure, Anduril's eclipse-tracking
  demo) all traced via `items.json` id greps to stories already published across the past two
  weeks; a bare WebSearch snippet reading "new" is not evidence against a prior sweep having
  already caught it, especially during a Starship-Flight-15-saturated news cycle where
  secondary/rewrite outlets keep re-dating old facts. The Pakistan/Shenzhou-24 "first foreign
  astronaut on China's space station" story was left out of scope on a judgment call: a
  government-to-government diplomatic/training cooperation with no stated commercial contract,
  procurement, or market-access angle, distinct from the human-spaceflight carve-out's
  commercial-primes test (Commercial Crew, CLD, Artemis awards) and the geopolitical category's
  documented-commercial-angle requirement; flag for Florian if China/foreign-astronaut stories
  like this should instead publish under the general "equal weight to Chinese activity" clause.
- 2026-11-15-K: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 2
  new, 0 updated, 0 held"), 1254 items up from 1252. Confirmed via a direct `jq` read of both new
  items' `snr`/`category`/`impact` fields (CSA lunar rover: SNR 2, trade base minus
  `corroboration_none`, human-spaceflight/notable; IHI/ICEYE: SNR 4, trade base plus
  `corroboration_2plus`, constellation/notable) and the sweep log's `signals`/`discovery` blocks
  (15 channels checked, 12 discovery queries, mode "deep"). `bun run build` was not attempted,
  per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~5h41m gap, unfiltered full source list (2026-11-15, fourth)

- 2026-11-15-L: ULA's Vulcan suffered the company's first outright launch failure since its 2006
  founding on its Nov. 15 return-to-flight attempt, destroying all 40 Amazon Leo satellites aboard
  about 10 minutes into flight (Centaur upper stage anomaly). Treated as an `update` to the
  standing `2026-10-28-ula-vulcan-return-to-flight-nov13` item (same tracked launch event, now
  resolved) rather than a new item, patching headline/explainer/impact from `notable` to `seismic`:
  a flagship national-security launch vehicle's first-ever failure, grounding it again nine months
  after its last anomaly and destroying a major customer's satellites, clears the same bar as "first
  flight of a new orbital vehicle" (inverted) rather than a routine launch outcome. Led the patch on
  Spaceflight Now's own direct-fetched article (trade) with Launch Library's independently-confirmed
  "Launch Failure" status (aggregator/computed) as corroboration, plus SpacePolicyOnline (whitelist,
  her own site) and CBS News (mainstream, direct fetch, carried Amazon's own on-record quote: "there
  is risk with any launch... we believe they'll learn from this mission"); did not attest a
  `flights_total` registry crossfeed fact since crossfeed blocks apply only to `newItems`, not
  `updates`, per the draft schema.
- 2026-11-15-M: Confirms 2026-11-14-H's signals-pass budget-rotation logic a second time: with
  Marcia Smith's site and Andrew Parsonson's site each duplicating a domain the harvester already
  fetched this run, dropping those two legs from the 17 fetchable channels left exactly 15 to fetch
  within budget. Marco Langbroek's bluesky surfaced a Kosmos 2612/ICEYE-X36 maneuver detail that
  read as fresh but an `items.json` grep of the open incident item's own `updates[]` confirmed it was
  the identical fact an earlier same-day sweep had already attached; always diff a signals-pass find
  against the target item's existing `updates[]` text, not just assume a new-sounding post is new.
- 2026-11-15-N: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new, 2
  updated, 0 held"), 1254 items unchanged (update-only sweep). Confirmed via a direct `jq` read of
  the Vulcan item's patched `headline`/`impact` (seismic, up from notable) and grown `sources` (11,
  up from 7) and `updates` (3, up from 2) arrays, and the Starlink/Ukraine item's grown `sources` (98,
  up from 97) and `updates` (45, up from 44) arrays, plus a `jq empty` parse check on all six touched
  data files (items, held, state, source_ledger, sources, candidates); registry-candidates was
  untouched (no crossfeed block on either update). `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~6h gap, unfiltered full source list (2026-11-16)

- 2026-11-16-A: A 61-candidate queue was almost entirely Starship Flight 15 ship-catch and Vulcan
  failure rehash (both already published 2026-11-14/15), SpaceX/Tesla stock-reaction spam, and
  bot-shaped Bluesky posts with no space content; the only genuine queue find was a Jio Platforms
  launch-partner-talks story (ISRO, Skyroot Aerospace, and separately SpaceX) for its 1,600-satellite
  broadband constellation, a concrete development on the standing June 19/July 17 Jio items (evaluation
  stage, then technical clearance) now five months old, drafted as a new item rather than an update
  since it was well outside both the 7-day and 30-day-reinforcement windows. The Mint-originated report
  ("three people familiar with the matter") was treated as ordinary trade/mainstream reporting with
  anonymous tipsters, not an unattributable rumour: Communications Today's own CT-bylined piece (no
  Mint credit visible) led as `trade`, with Business Today's explicitly Mint-citing piece as independent
  `mainstream` corroboration, landing a clean SNR 4.
- 2026-11-16-B: A Starlust CEO interview (Meridian Space's Massimiliano Ladovaz, on the launch-capacity
  crunch and a 2029 timeline prediction, with specific BryceTech figures) cleared the commentary bar on
  substance despite being single-sourced (`crawl: "found_none"` after a genuine search); landed an
  honest SNR 1 off Starlust's standing `informal` classification. Worth remembering a commentary item's
  SNR can legitimately land at the floor (1) when the lead is informal and no corroboration exists; the
  gate accepted it without complaint.
- 2026-11-16-C: Re-read `scripts/finalize-sweep.ts` directly rather than relying on this file's dedup
  precedents: the same-event dedup gate is category-agnostic only as a FALLBACK (shared source URL or
  near-identical headline across categories); an exact-category match is still required for the
  baseline same-company-plus-category trigger. Both new items' companies (SpaceX, ISRO) shared with
  several same-window items only by DIFFERENT categories (product, financial, contract, launch vs. this
  draft's constellation/launch), so no `dedup_distinct` was needed for the Jio item at all, and only two
  entries (both same-category SpaceX+launch items) were needed for the Meridian commentary item. Worth
  checking the actual category overlap before assuming a prolific-actor item needs a dozen preemptive
  `dedup_distinct` entries; the crowded-field precedents in this file were all genuine same-category
  collisions, not evidence the gate fires on company alone.
- 2026-11-16-D: Confirmed the signals-pass budget-rotation logic (2026-11-14-H/2026-11-15-B) a third
  time: Marcia Smith's spacepolicyonline.com and Andrew Parsonson's europeanspaceflight.com were both
  already in this run's harvester health block (200 and 304-not-modified respectively), so their direct
  site fetches were dropped from the 17-channel budget, leaving 15 fetched individually; nothing new
  surfaced beyond a Langbroek Cosmos 2612 maneuver note already folded into the existing item by the
  prior sweep.
- 2026-11-16-E: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 2 new, 0
  updated, 0 held"), 1256 items up from 1254. Confirmed via a direct `jq` read of both new items'
  `snr`/`snr_trace`/`category`/`impact`/`kind` fields (Jio: SNR 4, trade base plus `corroboration_2plus`;
  Meridian: SNR 1, informal base, commentary) and the sweep log's two unrelated persistence-bump
  `snr_movements` entries (Boost Mobile/EchoStar talks 2→3, STIF valve order 3→4). `bun run build` was
  not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~43m gap, unfiltered full source list (2026-11-16, second)

- 2026-11-16-F: A near-total-rehash 30-candidate queue (Starship Flight 15 ship-catch, the Vulcan
  failure, the SpaceX/Tesla merger talks, the Starlink/Ukraine saga, and a stale 11-day-old Nov. 5
  France/Airbus-Thales IRIS contract resurfacing via two new outlets with no new figure) yielded
  nothing from the queue itself, but Marcia Smith's bluesky (the signals pass, posted minutes before
  this run's `now`) surfaced a genuinely fresh fact on the open Vulcan item: the FAA is requiring ULA
  to conduct a mishap investigation and activated two Debris Response Areas after debris fell outside
  the closed hazard zones. Her post linked a `faa.gov/newsroom/statements/general-statements` URL that
  403'd on direct fetch (standing .gov block); a WebSearch corroboration crawl found only a
  self-contradicting synthesis (one line claiming the FAA said it had no jurisdiction since this was a
  "government mission," which is wrong for a commercial Amazon Leo payload and reads like conflation
  with an unrelated earlier NSSL mishap-authority question) and no direct mainstream confirmation yet;
  trusted Marcia Smith's own post over the WebSearch synthesis per the standing never-trust-a-
  self-contradicting-synthesis-over-a-direct-source rule, folded in via `attach`+`patch` at her
  standing `whitelist`/`observer` class, no `bump` (item capped at SNR 3 by a standing same-metric
  dispute that survives rescores).
- 2026-11-16-G: An 8-query discovery pass (full matrix) surfaced one genuine miss from an earlier
  sweep: Reflect Orbital's Nov. 10 $73.5 million raise (total funding now over $100M), reported by
  SpaceNews, the company's own site, and PV Tech, confirmed independently via the company's own X post
  through the syndication endpoint. Classed the company's own `reflectorbital.com` press release
  `trade` rather than `first_party` up front (no registry org profile exists for Reflect Orbital, so
  there is no registry-recorded website for the anti-spoof gate to match against), extending the
  2026-11-15-I/2026-10-22-L no-registry-host workaround. Drafted dated on the actual Nov. 10 event per
  the standing predates-window chase-it exception rather than as a stale miss.
- 2026-11-16-H: `bun scripts/finalize-sweep.ts` rejected the first draft attempt for listing
  `europeanspaceflight.substack.com/feed` (the channel's `rss` value) in `signalsPass.checked`; the
  gate matches against the channel's `url` field from `signals-context` (`europeanspaceflight.substack.com`,
  no `/feed`), not the RSS endpoint actually fetched. Swapping to the bare `url` cleared it on the second
  attempt ("merged 1 new, 1 updated, 0 held"), 1258 items up from 1257. Confirmed via a direct `jq` read
  of the new Reflect Orbital item's `snr`/`snr_trace`/`category`/`impact` fields (SNR 4, trade base plus
  `corroboration_2plus`, financial/notable) and the Vulcan item's grown `sources` (12, up from 11) and
  `updates` (4, up from 3) arrays with `snr` correctly unchanged at 3 (dispute cap survives rescore), and
  a direct `jq empty` parse check on all six touched data files (items, held, state, source_ledger,
  sources, candidates); registry-candidates was untouched (no registry entity for Reflect Orbital, no
  crossfeed block on the Vulcan update). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md
  procedure update.

## Narrow re-check, ~8.5h gap, unfiltered full source list (2026-11-17)

- 2026-11-17-A: A 100-candidate queue was almost entirely Starship Flight 15 catch and Vulcan-failure
  stock/political rehash (SpaceX data centers, Tesla-merger chatter, FAA Starbase comment-period
  updates already folded into the standing EIS item, an xAI/SpaceXAI Mississippi turbine permit ruling
  that is data-center, not space), but five Via Satellite/SpaceNews/wire-service stories the harvester
  queued without obvious rehash markers (ICEYE Gen5, Umbra's next 7 launches, LeoLabs/FishEye, Meridian
  Space's antenna validation, SpaceNukes' Los Alamos facility) plus a TransAstra capture-bag press
  release from the incidents+regulation feed all turned out to be genuine, un-published same-day news:
  full per-candidate triage stayed worth it even when the top of the queue reads as 95% rehash.
- 2026-11-17-B: The Bluesky `bsky.app/profile/<handle>` pages WebFetch renders are an empty JS shell
  (confirmed across 6+ distinct signals-pass channels this run, not a one-off); the AT Protocol public
  API endpoint `https://public.api.bsky.app/xrpc/app.bsky.feed.getAuthorFeed?actor=<handle>&limit=10`
  returns real post text, timestamps, and (on request) the post's `uri` (`at://did:.../app.bsky.feed.post/<rkey>`)
  from which the citable `https://bsky.app/profile/<handle>/post/<rkey>` permalink is constructed. Use
  this API for every signals-pass Bluesky channel instead of fetching the profile page directly; it is
  how this run surfaced Andrew Jones's (whitelisted, observer-floor) Galactic Energy Huoniao-6 post.
- 2026-11-17-C: ICEYE's Gen5 SAR satellite announcement (a new product generation with new specs) and
  the standing `2026-11-12-ihi-domestic-sar-satellite-assembly` item (IHI assembling existing-generation
  ICEYE-designed satellites toward an older supply contract) share company+category+a sub-7-day gap but
  are genuinely distinct events; `dedup_distinct` with a one-line reason cleared the gate on the first
  retry. The `explainer.tagline` 140-char cap bit six of nine drafted items this run (all written to
  ~150-185 chars before trimming); write taglines tighter the first time, closer to ~120 chars, to avoid
  the multi-round trim-and-retry cycle.
- 2026-11-17-D: `bun scripts/finalize-sweep.ts` merged cleanly on the fourth attempt (three prior
  rejections: one dedup match, five consecutive tagline-length rejections resolved one item at a time
  since the gate reports only the first violation per run) with "merged 9 new, 0 updated, 0 held", 1267
  items up from 1258. Confirmed via a direct `jq` read of all nine new items' `snr`/`category`/`impact`
  fields (ICEYE Gen5: SNR 5 first-party ceiling; Umbra, LeoLabs/FishEye, TransAstra, Galactic Energy: SNR
  4; Meridian, SpaceNukes, UK MOD Starshield, Ramaphosa/BEE: SNR 2 off a `found_none` corroboration
  penalty), and a direct `jq empty` parse check on all six touched data files (items, held, state,
  source_ledger, sources, candidates); held and registry-candidates were untouched (no held entries, no
  registry entities for any of the nine companies to crossfeed against). `bun run build` was not
  attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~11h gap, unfiltered full source list (2026-11-17, second)

- 2026-11-17-E: Thales Alenia Space's own press release for "Space Cargo Unlimited and Thales Alenia
  Space unveil details of their alliance" (thalesaleniaspace.com, registry-domain-matched first_party)
  turned out to be dated December 2, 2022, the original contract-signing announcement, with a different
  timeline (2-3 month missions, late-2025 target) than today's actual Space Tech Expo Bremen unveiling
  (1,200L/2.5kW/six-month-mission REV1 specs, 2028-2030 target). A first-party page surfaced by searching
  the exact company+product name can be the WRONG, years-stale document even when its domain passes
  every anti-spoof check; led with Payload's and Aviation Week's direct, same-day trade coverage instead
  and left the 2022 release unused. Worth checking a first-party press release's own dateline against the
  event being drafted, not just its domain, before trusting it as today's source.
- 2026-11-17-F: NATO's own nato.int article was pre-emptively classed `trade`, not `official_record` or
  `first_party`, since NATO (like ESA-less institutions UK MOD, France's DGA, and EU bodies in prior
  entries) has no `src/data/registry` entity for the anti-spoof host check to match against; a second,
  independently-written trade outlet (defence-industry.eu) gave `corroboration_2plus` cleanly. Worth
  extending the standing no-registry-host workaround to NATO specifically.
- 2026-11-17-G: A near-total-junk ~124-candidate queue (SpaceX stock-reaction/13F-filing spam, Starship
  Flight 15 and Vulcan-failure rehash, dozens of off-topic CGTN/Futurism/Federal-Register entries) still
  buried a seismic find in a single queue headline: ICEYE's own 2.05 billion euro public tender offer for
  Avio, found via the queue's lone europeanspaceflight.com entry and independently confirmed by Il Sole 24
  Ore, Bloomberg (403'd, used only via search snippets), and Rafal Modrzewski's own X post. ICEYE's own
  `iceye.com` press release (found via a targeted WebSearch, not the queue) gave the full first-party
  figures and reached the direct-source SNR 5 ceiling despite being an unsolicited, unaccepted bid still
  needing five countries' regulatory clearance.
- 2026-11-17-H: Seven further genuinely new, same-day items (REV1, Ramon.Space Series B, Firefly/QASCOM,
  SEOPS/Stoke Nova, Asynchronics seed, Cosmo Bee/D-Orbit, the $985M NSSL Lane 2 contract mod, and a Delta
  CEO Bastian Starlink-dismissal commentary piece) all came from direct Payload/SpaceNews/trade queue
  entries or a Google-News redirect chased to its originating outlet (ClearanceJobs, Defense Daily for the
  NSSL item; Yahoo Finance/View from the Wing for the Bastian commentary), not the discovery or signals
  passes. The NSSL item's own ClearanceJobs/Defense Daily leads stated no per-company dollar breakdown and
  no funds obligated; left that split out entirely rather than infer one from a WebSearch synthesis that
  cited unconfirmed per-company figures.
- 2026-11-17-I: The same-company-plus-category dedup heuristic fired five separate ways across this
  draft's ten items (ICEYE/financial vs. the Nov 11 Greece/HIIF item; Thales Alenia/product vs. the Nov 12
  OwlO Cloud item; Firefly/contract vs. the Nov 10 Synspective deal; D-Orbit/product vs. the Nov 16
  SpaceComputer demo; SpaceX/contract vs. the Nov 10 Singulus order; and three separate SpaceX/product
  collisions on the Bastian commentary alone). Pre-empting all of them from a `jq` scan of the full Nov
  10-17 window by category, rather than drafting first and reacting to rejections, got a clean first-attempt
  merge ("merged 10 new, 0 updated, 0 held", 1278 items up from 1268).

## Narrow re-check, ~29min gap, unfiltered full source list (2026-11-17, third)

- 2026-11-17-J: `candidates-context`'s `window_start` can sit well before `sweep-context`'s `lastSweep`
  (here, two full days earlier) even in `mode: "normal"`; the candidates queue is a global, independently-
  windowed cursor, not keyed to this run's own gap, so a short-gap sweep can still see a wide queue window.
  Worked from the queue's own output as instructed regardless of the mismatch.
- 2026-11-17-K: A 17-candidate queue, 29 minutes after a 10-item merge, was entirely rehash/noise: unflown
  USSF-317 preview spam (Bluesky FAA bot, Google News, Launch Library), stale Starship-catch rehash, two
  separate investor-13F-disclosure stock pieces (Tepper's $518M SpaceX bet, Berkshire/Nvidia stake moves,
  both the standing investor-position-not-a-company-transaction exclusion), and a Musk "SpaceX assumes
  zero sales to OpenAI" remark (SpaceX's terrestrial AI/compute business, out of scope per the standing
  2026-11-06-H exclusion). A Havana Times "Cuban police prepare block-by-block Starlink offensive" piece
  was judged out of scope on a fresh instance of the pattern: it is Cuba's domestic crackdown on citizens'
  unauthorized Starlink antennas (censorship/contraband enforcement), with explicitly "no official
  confirmation" of a nationwide operation, not an operator or government statement about commercial
  service policy; flag for Florian if cross-border Starlink-access-crackdown stories like this should
  publish anyway under the geopolitical category.
- 2026-11-17-L: All three mandatory HTML sources (Planet Labs, BlackSky, EUSPA procurement) and 14 of 17
  fetchable signals channels (dropping Parsonson's site+substack and Marcia Smith's site legs as
  harvester-duplicate domains, both 304-not-modified) traced entirely to already-published items;
  confirmed via direct `items.json` greps rather than assumption (Parsonson's ICEYE/Avio bid and Avio/
  Vega-C Christmas-Day items, Andrew Jones' Galactic Energy Huoniao-6 post, and SpacePolicyOnline's FAA/
  Vulcan mishap-investigation note were all already in the feed verbatim). A SpacePolicyOnline post merely
  linking the Senate Appropriations Committee's just-unveiled FY2027 defense bill, with no space-specific
  figure in the post itself, led to a WebSearch rabbit hole (Golden Dome cut to $9.4B) that never produced
  a directly-fetched source with a Space Force/NSSL-specific breakdown; left undrafted as a
  still-unveiled, not-yet-passed appropriations bill with no independently confirmed space line item,
  not a missed story.
- 2026-11-17-M: The 8-query discovery pass's lone genuine find (Freezz Italia's ESA IRIS2 Low-LEO VLEO
  direct-to-device Consolidation Phase contract, via a Google-indexed IRW-Press/ACCESS Newswire release)
  had a dozen-plus mirrors (German, Spanish, Italian, English) but all traced to the same one wire
  release; no SpaceNews/Payload/European Spaceflight pickup existed on a dedicated second search, landing
  an honest `crawl: "found_none"` wire_pr-base SNR 3. The new item's only shared element with two
  unrelated same-week ESA items (MaiaSpace launcher-challenge delay, Thales Alenia/TeQuantS quantum
  contract) was company "ESA" + category `contract`; two `dedup_distinct` entries cleared the standing
  heuristic on the second attempt. `bun scripts/finalize-sweep.ts` merged cleanly on the second attempt
  ("merged 1 new, 0 updated, 0 held"), 1279 items up from 1278. `bun run build` was not attempted, per
  the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~8h gap, unfiltered full source list (2026-11-18)

- 2026-11-18-A: Cameron County commissioners voting 3-2 against a public hearing on SpaceX's tax
  abatement request for its $24 billion Starbase data center/gas-plant plant was left entirely out of
  scope, extending the 2026-11-06-H/2026-11-10-A terrestrial-AI/compute-business exclusion from the
  compute-deal financial stories themselves to a LOCAL TAX dispute whose subject is squarely that same
  excluded data center (no launch, satellite, or EO/connectivity angle at all); a same-day Politico piece
  on the data center's Texas air permit was excluded on the identical reasoning. Worth remembering the
  exclusion travels with the data-center subject matter, not just with "financial event" framing.
- 2026-11-18-B: A third ESA+`contract` same-company-plus-category dedup collision this week (against the
  Nov. 12 MaiaSpace launcher-challenge delay, the Nov. 16 Thales Alenia/TeQuantS quantum contract, and
  the Nov. 17 Freezz Italia IRIS2 item, all three at once) confirms ESA's prolific contract cadence now
  needs the same pre-emptive multi-entry `dedup_distinct` treatment as SpaceX; a brand-new OHB/ClearSpace-1
  debris-removal contract needed three entries in one draft to clear on the second attempt.
- 2026-11-18-C: ULA's CEO is now Mark Peller, not Tory Bruno (who resigned per earlier entries); Aviation
  Week's Nov. 17 Vivienne Machi byline quoting him on the Vulcan anomaly investigation ("centers around
  core stage booster... powered by a pair of BE-4 engines") reads as pointing toward the engines, while
  the same day's Ars Technica piece (citing ULA's own statement) says the early data "may not be due to
  BE-4 engines" and instead describes low booster performance causing early stage separation; folded both
  readings into the item's `what_happened`/`why_it_matters` attributed to their outlets rather than picking
  one, per the standing metric-mismatch-is-annotated-not-punished rule. The item's SNR correctly held at 3
  (the standing same-metric dispute cap survives the rescore).
- 2026-11-18-D: Texas's frozen $109M Starlink BEAD award (standing Aug. 12 item) got a genuine escalation
  via Fortune: Gina Hinojosa, who sued Abbott for his Musk emails and unseated him in the Nov. 3 election
  to become Texas's first Latina governor, and incoming AG Nathan Johnson have both pledged to investigate
  the broadband office's shift from calling satellite "non-reliable" to funding Starlink as possible
  favoritism. Worth watching next sweep for Hinojosa's own campaign-trail "data center freeze" pledge
  (per the same Fortune piece's sourcing) materializing as an actual state action against the Cameron
  County-adjacent Terafab/Starbase buildout, which would be a genuinely new, in-scope regulatory fact
  distinct from the out-of-scope tax-abatement vote itself.
- 2026-11-18-E: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on the triple ESA+contract
  dedup collision above; merged cleanly on the second attempt ("merged 5 new, 4 updated, 0 held"), 1284
  items up from 1279. Confirmed via a direct `jq` read of all five new items' `snr`/`impact`/`category`
  fields and all four updated items' grown `sources`/`updates` arrays (Vulcan: 15 sources/5 updates, SNR
  held at 3; Texas BEAD: 2 sources/1 update, SNR 3 to 4; AST SpaceMobile/Firefly: 8 sources/5 updates, SNR
  held at 5; SpaceX/Apollo financing: 10 sources/7 updates, SNR held at 4), the sweep log's three unrelated
  persistence-bump `snr_movements` entries, and a `jq empty` parse check on all six touched data files
  (items, held, state, source_ledger, sources, candidates). `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~3h42m gap, unfiltered full source list (2026-11-18, second)

- 2026-11-18-F: `scoring.whitelist: "observer"` on a commentary item needs an actual source entry
  classed `whitelist` under a verified-active signals.json channel in that item's `scoring.sources`;
  attesting the floor off a trade outlet's report of a whitelisted analyst's (Tim Farrar) X quote,
  with no fetchable copy of his own channel confirming it, gets rejected ("the floor is earned by
  membership, not attested"). Setting `whitelist: null` and letting the plain trade-base-plus-
  corroboration math run (Light Reading lead, a Stocktwits/Yahoo Finance mirror as the second
  distinct source) still landed a clean SNR 4; worth remembering the floor requires citing the
  person's own channel, not just a report of what they said elsewhere, even when they are genuinely
  signals.json-whitelisted and the quote is corroborated across multiple direct fetches.
- 2026-11-18-G: A near-total-junk 28-candidate queue (SpaceX/Tesla stock and merger-speculation
  chatter, Starship-catch and Vulcan-failure rehash already published 2026-11-14/15/18) still
  yielded one genuine commentary gap via the open-web discovery pass, not the queue: analyst Tim
  Farrar's X post (quoted identically across three independently-fetched trade outlets) urging Musk
  to guarantee 50+ Falcon 9 flights/year to third parties after Vulcan's failure. Also confirmed a
  WebSearch-synthesis fabrication the standing pattern predicts: a search result flatly claimed "the
  Space Force suspended Vulcan launches for NSSL" following the failure, but a direct CNBC fetch
  showed the real fact is a pre-existing Pentagon certification hold pending that mission's outcome,
  not a new suspension triggered by the failure. All three mandatory HTML-only sources (Planet Labs
  Pulse, BlackSky News, EUSPA procurement) traced to already-published or already-judged-too-thin
  ground (BlackSky's Nov. 10 MoD contract, the EUSPA Space Traffic Coordination Platform listing
  flagged thin on 2026-10-24-H).
- 2026-11-18-H: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on the whitelist-
  floor misuse above; merged cleanly on the second attempt ("merged 1 new, 3 updated, 0 held"), 1285
  items up from 1284. Confirmed via a direct `jq` read of the new Farrar item's `snr`/`snr_trace`/
  `category`/`impact`/`kind` fields and all three updated items' grown `sources`/`updates` arrays
  (FAA Starbase EIS: 5 sources, 2 updates; Starlink/Ukraine: 99 sources, 46 updates; Starship Flight
  15: 14 sources, 4 updates). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md
  procedure update.

## Narrow re-check, ~10.5h gap, unfiltered full source list (2026-11-18, third)

- 2026-11-18-I: A signals-pass X search for Vast CEO Max Haot (not on any fetchable channel type,
  only `x`) surfaced a real, substantive update to the open Nov. 4 Axiom/Vast lawsuit item sitting
  at a single-sourced SNR 2: Haot's own X post explaining the disputed mission-planning document
  came from a subcontractor shared with Axiom and that Vast had already corrected and resubmitted
  it to NASA, plus an on-record denial ("Vast did not take anything from Axiom, and any suggestion
  otherwise is false."). `x.com` itself now 402s on direct WebFetch (a new failure mode, previously
  just login-walled); the public syndication endpoint
  (`cdn.syndication.twimg.com/tweet-result?id=<status_id>&token=a`) still returned the verbatim
  (truncated) text and was enough to cite. Classing the post `whitelist`/`self` (Max Haot's org
  "Vast" matches the item's own `companies` array; he is the concerned party speaking about its own
  conduct) plus a genuine third source (Starlust) moved the item via `rescore` from SNR 2 to 5 in
  one pass (`corroboration_2plus` +1, `whitelist_floor` self +1, both applied on top of the
  unchanged mainstream base 3). Worth remembering the self/observer whitelist floor applies to a
  company's own denial/defense statement just as readily as to a plain factual claim; the SNR
  scores the attribution, not which side of a dispute turns out to be right.
- 2026-11-18-J: A near-total-junk 123-candidate queue (SpaceX/Tesla-merger and Anthropic-IPO-vs-
  SpaceX comparison spam dominating Google News: launch, Starship/Vulcan rehash, a wall of CGTN
  filler and Federal Register routine notices) still yielded six genuinely new, same-day items once
  chased past the headline, all via Payload/European Spaceflight/ESA/Xinhua rather than the queue
  itself: a Dcubed funding round, PLD Space's first commercial Miura 5 launch contract (Mitsubishi
  Electric), CUBECOM's Netherlands office, Inflection Space Systems' first booked mission, ESA's
  Sentinel-3C SLSTR first-light images, and a Chinese Academy of Sciences Q/V-band satellite-
  internet speed-record claim (scored `trade`, "per Xinhua, unverified," per the state-media edge
  case rule, since the entire story is a performance claim). Two apparent discovery-pass finds
  (an Isar Aerospace/Maritime Launch Services Nova Scotia spaceport deal, an ESA Sentinel-1 NGT
  contract to Thales Alenia Space) both turned out to be stale articles from July and June 2026
  respectively resurfacing in a plain WebSearch with no date filter; always check a search hit's
  own byline/publish date before treating it as today's news, even when the query specified
  "November 2026." A Nigeria NASRDA six-satellite, $2 billion sovereign procurement program ("95%
  complete," IAI/Thales Alenia Space/China Great Wall Industry Corp as expected partners) traced to
  an Oct. 2 original statement with contracts still unsigned, due at the Nov. 24-27 ASEICC
  conference in Abuja; left undrafted as a pre-signing "coming soon" restatement, worth checking
  again after ASEICC for the actual signed contracts.
- 2026-11-18-K: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 6 new,
  1 updated, 0 held"), 1291 items up from 1285. Confirmed via a direct `jq` read of all six new
  items' `snr`/`category`/`impact` fields (Dcubed and PLD Space/Mitsubishi both SNR 4 off
  `corroboration_2plus`; ESA Sentinel-3C SNR 5 first-party ceiling; CUBECOM, Inflection Space, and
  the China Q/V-band item all SNR 2 off `corroboration_none`) and the Axiom/Vast item's rescore
  (SNR 2 to 5, 3 sources, 1 update), plus a `jq empty` parse check on all seven touched data files
  (items, held, state, source_ledger, sources, candidates, registry-candidates); held was untouched
  (no held entries; none of the six new items' companies had a registry profile with a like-for-like
  crossfeed metric). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure
  update.

## Narrow re-check, ~1h gap, unfiltered full source list (2026-11-18, fourth)

- 2026-11-18-L: ULA's own blog (blog.ulalaunch.com, registry-domain-matched first_party) narrowed
  the open Vulcan failure's cause from the vaguer "low booster performance" framing already in the
  item to a specific finding: inadequate fuel supply from the vehicle to the BE-4 engines, not the
  engines' own performance. Marcia Smith's bluesky independently carried the identical quote minutes
  later, giving a clean second-source confirmation. The item's `explainer.what_happened` text was
  still the ORIGINAL Oct. 28/Nov. 15 draft wording, missing both the Nov. 16 FAA mishap-investigation
  fact and a Nov. 17 Peller/BE-4 quote that a prior sweep had apparently patched onto a stray
  top-level `what_happened` key instead of nesting it under `explainer` (the site only ever renders
  `item.explainer.what_happened`, per `src/pages.tsx`, so that Nov. 17 patch never actually displayed).
  Rewrote `explainer.what_happened` from scratch with the full current narrative (failure, FAA
  investigation, today's fuel-supply finding) rather than just appending today's delta, to resync the
  rendered copy; worth checking a long-running saga item's actual `explainer.what_happened` against
  its own `updates[]` log before assuming prior copy patches landed where the site reads them.
- 2026-11-18-M: A "New details emerge in SpaceX's $40B debt plan" queue lead traced to a single
  Bloomberg report (Bloomberg.com itself 403'd) mirrored non-independently by both briefs.co and a
  Yahoo Finance republish, both explicitly crediting Bloomberg by name; attached only one
  (briefs.co, "Bloomberg (via Briefs)", mainstream) rather than stacking the second non-independent
  mirror. Gave the first-tranche-to-market bond terms (5-year Nvidia chip lease with no
  force-majeure exit, Moody's A3/Kroll A- ratings, Goldman Sachs/Apollo underwriting an Atlas SP
  SPV) that the existing item's `explainer.what_happened` never had (it was still the Oct. 6
  "seeking to raise... expected to close in 2027" draft text, stale against the item's own
  already-updated headline/SNR); rewrote the explainer field in full for the same resync reason as
  -L above.
- 2026-11-18-N: A near-total-junk 23-candidate queue (Anthropic-IPO-vs-SpaceX stock comparisons,
  SpaceX/Tesla merger and Starship-catch rehash, a Musk/Duffy free-Starlink-for-FAA X spat) and
  three quiet mandatory HTML sources yielded nothing else: the Musk/Duffy spat was left out of
  scope on a judgment call (Musk's own X claim is unconfirmed by DOT/FAA on the specific offer,
  no stated terms/scope/date, reads as political blame-exchange rather than a procurement event a
  director would act on); flag for Florian if this read is too strict. A NASA SkyFall/DRACO "why
  are the helicopters riding a nuclear rocket" space.com piece was a background explainer/feature,
  not a dated event, left out per the evergreen-explainer exclusion. An HPQ Silicon battery-pack
  accessory for Starlink Mini (GlobeNewswire) was judged too thin/tangential (a non-tracked
  materials company's third-party accessory, "not affiliated with or endorsed by SpaceX") to clear
  the inclusion bar. An 8-query discovery pass (full matrix) and a 15-of-17-channel signals pass
  (Marcia Smith's and Andrew Parsonson's own-domain site legs dropped as harvester duplicates, both
  304/already-covered) surfaced nothing beyond items already published, mostly in this same day's
  16:16 UTC sweep (Dcubed, PLD Space/Mitsubishi, OHB ClearSpace-1, Thales Alenia/TeQuantS, Freezz
  Italia/IRIS2). `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new,
  2 updated, 0 held"), 1291 items unchanged (update-only sweep). Confirmed via a direct `jq` read of
  both updated items' `snr`/`impact` fields, correctly unchanged (Vulcan: 3/seismic, dispute cap
  survives; SpaceX financing: 4/major), their grown `sources` (Vulcan 17, up from 15; financing 11,
  up from 10) and `updates` (Vulcan 6, up from 5; financing 8, up from 7) arrays, and a `jq empty`
  parse check on all six touched data files (items, held, state, source_ledger, sources,
  candidates); held and registry-candidates were untouched (no held entries; both touched items
  were updates, which carry no crossfeed block). `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~7h17m gap, unfiltered full source list (2026-11-19)

- 2026-11-19-A: Two discovery-pass leads that read as fresh gaps (a Bloomberg-sourced "NATO turns to
  commercial rockets" piece on the Starlift initiative; a SatNews piece on the Senate Appropriations
  SpaceX sole-source-award restriction) both turned out to already be published by an earlier sweep
  the same day, caught only by a direct `items.json` grep for the distinctive terms ("Starlift",
  company "SpaceX" + category "procurement") before drafting, not by the queue or a title match
  (NATO's own item used a differently-worded headline and a `nato.int` primary source neither of my
  WebSearches had surfaced). Worth grepping `items.json` for a candidate's most distinctive proper
  noun before spending further research time on it, even when the candidate seems to come from an
  outlet/angle the existing item's sources don't show.
- 2026-11-19-B: A mainstream source (BBC, via a Yahoo News mirror) had already been attached to the
  living-document Starlink/Ukraine saga item on 2026-11-15, but its specific quotes (the 161km/h
  drone-interception mechanism, the winter-energy-infrastructure stakes, "right side of history")
  never made it into the item's `explainer.what_happened` text; a prior sweep attached the URL as
  corroboration without folding its content into the copy. Patched the explainer from the article
  content directly rather than assuming an already-attached source has nothing left to add; worth
  checking a saga item's actual prose against each attached source's content, not just assuming
  attachment implies full use, when a source's publish date suggests it might carry a distinct quote.
- 2026-11-19-C: ALATYR (French orbital-data-center startup), Flexell Space, All Points Logistics,
  Expeditors International, Star Catcher Industries and Common Space all lack `src/data/registry`
  organization profiles, so even their own-domain or own-release pages cap at `wire_pr`/`trade`
  rather than `first_party`, consistent with the standing no-registry-host precedent (2026-10-22-L
  and many peers); none of this run's crossfeed blocks needed a fact since none of the six new
  items touched a profiled entity's crossfeed-eligible fields.
- 2026-11-19-D: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 6 new, 2
  updated, 0 held"), 1297 items up from 1291. Confirmed via a direct `jq` read of all six new items'
  `snr`/`category`/`impact` fields and both updated items' grown `sources` arrays (ICEYE/Avio: 4
  sources, up from 3; Starlink/Ukraine: 99 sources, unchanged, copy-only patch) and the sweep log's
  four unrelated persistence-bump `snr_movements` entries. `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~4h gap, unfiltered full source list (2026-11-19, second)

- 2026-11-19-E: A near-total-junk 40-candidate queue (DealBook Summit Musk political/midterms chatter,
  SpaceX-Tesla-merger and Anthropic-IPO-vs-SpaceX stock comparisons, repeated Bluesky launch-alert bot
  posts) still yielded a cluster of genuinely new DealBook Summit facts once chased past the political
  headlines: Musk's on-record "he is lying" accusation against Zelenskyy over Starshield (distinguishing
  civilian Starlink's "kill decisions" framing from government-controlled Starshield), and a separate,
  more specific stance on his Tesla pay package not being triggered by a merger alone. Both folded into
  their respective living-document items (Starlink/Ukraine saga, Tesla/SpaceX merger) as attach+patch
  enrichments, no bump (both items already at modifier ceilings). The ISRO "4 Gaganyaan astronaut
  candidates revealed" queue/discovery hit (also "How did ISRO pick...") traced to Modi's February 2024
  naming ceremony, a pure recap feature with zero new dateable fact and no commercial-contractor angle;
  left undrafted per the standing stale-resurfacing and evergreen-explainer exclusions, extending the
  2026-10-25-H China-crewed-lunar precedent to Gaganyaan crew-reveal recaps specifically.
- 2026-11-19-F: HallTech (Eindhoven, €25M Series A) uses Hall-effect-thruster physics repurposed into a
  terrestrial physical-vapor-deposition tool for semiconductor fabs; it doesn't build or operate
  anything in orbit, so it's out of scope entirely despite the ESA BIC pedigree and the "satellite
  propulsion" framing in coverage. Worth the general reminder that a space-derived-IP company's own
  product category (semiconductor fab tooling here) decides scope, not its origin story.
- 2026-11-19-G: `candidates-context`'s queue surfaced a signals-pass-shaped value-add only via a direct
  X search, not the registered `fetchable` leg: ESA Director General Josef Aschbacher's own Nov. 17 X
  post welcoming the ICEYE/Avio tie-up ("a strategically significant move... a powerful end-to-end
  European player") was found by a targeted WebSearch for his handle rather than his `signals-context`
  `fetchable` bluesky/site channel. `whitelistFloorChannels` covers ALL verified-active channel types
  per person (including `x`), so citing his own x.com/status URL directly as `class: "whitelist"` on a
  plain `attach` (no bump requested) validated cleanly even though the floor machinery is normally only
  exercised via `scoring.whitelist`/`rescore.whitelist`.
- 2026-11-19-H: A second, independently-fetched source (Space.com) on the already-published Nov. 17
  Foundational.Space Retro-2 item added real new facts the single-sourced Via Satellite-led draft
  lacked (the July 2026 Transporter-17/D-Orbit ION launch vehicle, ESA's collaboration explicitly named,
  a CTO quote), earning a clean `corroboration_2plus` bump (2 to 3) on an `attach`+`bump` update with no
  `patch` needed. Worth re-checking a single-sourced recent item for a second angle before assuming
  `found_none` is final; the Payload April 2026 "Kepler opens 40-GPU cluster" piece surfaced by the same
  search was confirmed (via a direct fetch) to be a stale pre-announcement of a DIFFERENT, later Nov. 19
  Sophia Space/Kepler test-completion story, not corroboration of it.
- 2026-11-19-I: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 2 new, 4
  updated, 0 held"), 1299 items up from 1297. Confirmed via a direct `jq` read of both new items'
  `snr`/`category`/`impact` fields (Sophia Space/Kepler: SNR 2, trade base minus `corroboration_none`;
  Thales Alenia/ASI SAR-L: SNR 5, first-party ceiling) and all four updated items' grown `sources`/
  `updates` arrays (Starlink/Ukraine: 102 sources, 48 updates; Tesla merger: 13 sources, 6 updates;
  ICEYE/Avio: 5 sources, 2 updates; Foundational Retro-2: 2 sources, 1 update, SNR 2 to 3), plus a direct
  `jq empty` parse check on all seven touched data files (items, held, state, source_ledger, sources,
  candidates, registry-candidates); held and registry-candidates were untouched (no held entries;
  neither new item's companies touched a crossfeed-eligible registry field). `bun run build` was not
  attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~10.5h gap, unfiltered full source list (2026-11-19, third)

- 2026-11-19-J: A Mediaite piece surfaced by a Duffy/Starlink search read like the same FAA-outage
  explanation ("Sean Duffy Blames Faulty Test of One Router for FAA Stop") but, fetched directly,
  turned out to describe an unrelated router-installation failure, not the Starlink lab-test claim;
  used two other independently-fetched outlets (Moneywise, 24/7 Wall St.) that both carried Duffy's
  actual verbatim quote ("we sent Starlink, in one of its prior iterations, to our tech lab...")
  instead. Worth the reminder that two Duffy-and-FAA stories from the same week can cover genuinely
  different root-cause explanations; a matching headline shape is not proof of a matching claim,
  extending the standing WebSearch-conflates-distinct-facts caution to same-official multi-cause
  news cycles specifically.
- 2026-11-19-K: A drafted new item on the Senate Appropriations defense bill's SpaceX sole-source
  restriction (Section 8127, SB-AMTI/SDN, $100M cap) turned out to duplicate
  `2026-11-17-senate-appropriations-space-force-sole-source-limit`, already published by an earlier
  sweep the same day the bill was released; caught only by grepping `items.json` for recent
  SpaceX+procurement items before drafting, not by the headline (my lead source, SatNews, used
  different wording than the existing item's SpacePolicyOnline-led copy). A second, genuinely
  distinct fact from the SAME underlying bill (Aviation Week's "SAML R&D up 226% to $31.7M" in-space-
  servicing budget line, naming Astroscale/Orbit Fab/Rocket Lab/Northrop Grumman/Starfish Space/
  Momentus Space) folded in cleanly as a no-bump `updates[].attach`+`patch` enrichment instead of a
  second new item, since it is the same bill-release event just a different provision. Worth checking
  a budget-bill story against `items.json` by company+category before drafting even when the specific
  provision and lead outlet both look fresh.
- 2026-11-19-L: `bun scripts/finalize-sweep.ts` rejected five consecutive draft attempts, each on a
  single tagline over 140 chars (one item at a time, since the gate reports only the first
  violation); merged cleanly on the sixth attempt ("merged 6 new, 1 updated, 0 held"), 1305 items up
  from 1299. Confirmed via a direct `jq` read of all six new items' `snr`/`category`/`impact` fields
  and the Senate appropriations item's grown `companies` array and `updates` (1), plus a `jq empty`
  parse check on all six touched data files (items, held, state, source_ledger, sources, candidates);
  registry-candidates was untouched (no crossfeed facts: none of the six companies/entities touched a
  registry-eligible field). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure
  update.

## Narrow re-check, ~7.5h gap, unfiltered full source list (2026-11-20)

- 2026-11-20-A: A near-total-junk 101-candidate queue (Anthropic-IPO-vs-SpaceX comparison spam
  dominating Google News: launch, SpaceX Texas/Arizona data-center tax-abatement rehash already
  excluded per 2026-11-18-A, 24 Bluesky bot/joke posts on the scheduled USSF-317 launch) still
  yielded six genuinely new items, five of them via the 6 Via Satellite queue entries (one of six,
  a Space Tech Expo panel on European chipset reliance, was left out as thin multi-voice commentary
  with no dateable action) plus one each from NASASpaceflight and open-web discovery: Google/Blue
  Origin's Project Suncatcher New Glenn launch deal, a Telesat/Dominion Dynamics Canadian-military
  LEO-antenna partnership, and a Relativity Terran R second-stage hot-fire milestone.
- 2026-11-20-B: Two genuine predates-window science gaps were chased per the standing exception
  (Florian, 2026-07-08): ESA's Hera actually rendezvoused with Didymos-Dimorphos on Nov. 11 (an
  ESA article teasing a Nov. 25 image-reveal livestream read, on first fetch, like the event was
  still upcoming; a second, targeted fetch confirmed Hera "has arrived" and a dedicated WebSearch
  pinned the exact Nov. 11 date via ESA's own "rectangular orbit" article and Sky & Telescope),
  and JAXA's Hayabusa2 thruster failure/retarget was announced Nov. 17 (no JAXA English press
  release found; led with Space.com, mainstream, corroborated by phys.org's AFP wire, also
  mainstream, both capping at base tier 3 per the SNR tier table, not 4, since neither is a
  corporate wire_pr or aggregator). Both predate `lastSweep` by days, but "arrival" and "major
  anomaly/failure" are explicitly always-in-scope science event types per CLAUDE.md regardless of
  how thin the stated commercial angle is; kept `why_it_matters` to facts the sources actually
  stated rather than inventing a supply-chain read neither source gave.
- 2026-11-20-C: China's rollout of the Long March 2F/Shenzhou-24 ahead of Tiangong's first
  international (Pakistani) astronaut was judged OUT of scope despite being a genuine program
  "first": CLAUDE.md's human-spaceflight scope is explicitly limited to programs "where contracts
  and outcomes affect commercial providers" (Commercial Crew, CLD, Artemis commercial awards), and
  Shenzhou/Tiangong has no commercial-contractor angle stated anywhere. Extends the standing
  China-crewed-program exclusion precedent (2026-10-25-H) from recap/evergreen pieces to a genuine
  same-day rollout-ahead-of-launch event.
- 2026-11-20-D: An FT queue lead ("Lenders aim to bar SpaceX from launching $40bn of chips into
  orbit") could not be verified: ft.com itself is unfetchable, and four other WebSearch-surfaced
  mirrors/related pieces (Semafor, Yahoo Finance "leasing like a car," two further financing-detail
  searches) all covered the financing structure but none confirmed the specific "lenders want to
  bar orbital launch of the collateral" claim. Left the existing SpaceX $40B item unupdated rather
  than draft the FT headline's specific claim from a WebSearch synthesis alone; worth a retry next
  sweep for an accessible FT mirror.
- 2026-11-20-E: Three already-published same-day items (SpaceX rooftop microcell, Redwire/
  AscendArc, Sophia Space/Kepler) each had a second Via Satellite or TechCrunch article covering
  the same fact with genuinely new details (Direct-to-Cell V2's stated 40-fold bandwidth figure;
  AscendArc's KT SAT/Space Leasing International customer list; the exact six-processor Kepler
  distributed-compute count) not in the original single-sourced drafts; all three patched via
  `attach`+`bump` (`mainstream_pickup` once, `corroboration_2plus` twice) rather than left alone,
  confirming a single-sourced same-day item is worth a second look before assuming nothing is left
  to add.
- 2026-11-20-F: Confirmed the signals-pass budget-rotation logic once more: of 17 fetchable
  channels, `spacepolicyonline.com` and `europeanspaceflight.com` (bare sites) were dropped as
  harvester-duplicate domains (both already in this run's `candidates-context` health block),
  leaving 15 checked individually; `europeanspaceflight.substack.com` 403'd (logged as a failed
  attempt, not claimed checked). The AT Protocol `getAuthorFeed` endpoint was used for all 10
  bluesky channels per the standing `bsky.app` empty-shell workaround; nothing new surfaced beyond
  already-published facts (Vulcan failure cause, ICEYE/Avio, ClearSpace-1, Hera close-range
  imagery).
- 2026-11-20-G: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 6 new,
  3 updated, 0 held"), 1311 items up from 1305. Confirmed via a direct `jq` read of all six new
  items' `snr`/`category`/`impact` fields and all three updated items' grown `sources` (2-3) and
  `updates` (1 each) arrays with the expected SNR bumps (rooftop microcell 2→3, Redwire 3→4, Sophia
  Space 2→3), plus a `jq empty` parse check on all seven touched data files (items, held, state,
  source_ledger, sources, candidates, registry-candidates); held was untouched (no held entries;
  none of the six new items' companies had a registry profile with a like-for-like crossfeed
  metric). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~4h gap, unfiltered full source list (2026-11-20, second)

- 2026-11-20-H: JAXA's registry-recorded website is `global.jaxa.jp`, but its own Japanese-language
  press releases live on `www.jaxa.jp` (the English stub pages under `global.jaxa.jp/press/...` carry
  only a title, "Japanese Only," with no body text); the anti-spoof gate rejected `www.jaxa.jp` as
  `first_party` on the exact-hostname mismatch. Reclassified to `trade` rather than resubmit, same
  playbook as the standing same-company domain-mismatch precedents (Redwire's `ir.rdw.com`, Airbus's
  `space-solutions.airbus.com`, 2026-11-10-L); still reached SNR 4 on `corroboration_2plus` with Jiji
  Press independently confirmed (minister's name, a 5-of-7 success-rate stat, MHI's own stated
  overseas-contract ambition, none of which were in JAXA's own page). Also confirms: a WebSearch
  synthesis flatly claimed South Korea's Mir rocket flew its first full four-stage orbital test on
  Nov. 10, but a second, more specific search showed the real flight is still NET Nov. 30; left
  undrafted, extending the standing WebSearch-fabricates-completed-launches pattern to a vehicle with
  a thin English-language footprint.
- 2026-11-20-I: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on the JAXA
  `first_party` host mismatch above; merged cleanly on the second attempt ("merged 3 new, 3 updated,
  0 held"), 1314 items up from 1311. Confirmed via a direct `jq` read of all three new items'
  `snr`/`category`/`impact` fields and all three updated items' grown `sources`/`updates` arrays
  (FAA Starbase EIS: 6 sources, 3 updates; SpaceX GPU financing: 13 sources, 9 updates; United
  Starlink fleet: 3 sources, 1 update), plus a `jq empty` parse check on all six touched data files
  (items, held, state, source_ledger, sources, candidates); held was untouched (no held entries).
  Diffed a Musk/Zelensky DealBook Summit quote found via CNBC against the Starlink/Ukraine saga
  item's own current `explainer.what_happened` text before drafting an update and found it was
  already fully captured via a different CNBC URL from the same event, extending the standing
  diff-against-current-copy-not-just-updates-log practice (2026-11-14-M) to avoid a redundant attach.
  `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~10h14m gap, unfiltered full source list (2026-11-20, third)

- 2026-11-20-J: Grepping `items.json` by company before drafting caught a near-miss: the queue's
  "Japan to Transfer H3 Rocket Launch Operations to Mitsubishi" story (nippon.com, confirmed
  directly with a verbatim minister quote naming Yoshihiro Seki, plus an independent Korean
  outlet, JKN, as a second source) turned out to already be published by the immediately prior
  same-day sweep (`2026-11-20-jaxa-h3-mhi-launch-operations-transfer`); dropped entirely rather
  than drafted as a duplicate.
- 2026-11-20-K: Two Chinese-language mainstream outlets (The Paper, TVB News) independently
  reporting the same CCTV footage of LandSpace's Zhuque-3 Y2 recovered-engine reuse test (9
  engines, 185-second hot-fire) is the same shape as the standing state-media-pair precedent
  (2026-10-24-G): `corroboration_2plus` and `crawl: "found_none"` (no non-Chinese-state-adjacent
  pickup existed despite a dedicated English-language search) netted to the mainstream base of 3,
  correctly landing SNR 3 rather than 4. Worth treating two CCTV-sourced Chinese portals the same
  way as two Xinhua pieces for this purpose.
- 2026-11-20-L: A signals-pass bluesky find (Andrew Parsonson) surfaced a genuinely new, slightly
  startling item on its own merits: ATMOS Space Cargo and MBDA Deutschland's cooperation agreement
  to study a "Precision Orbital Deep Strike" capability (a conventional munition parked in orbit
  and deorbited on command onto a ground target). Judged in scope as a company
  product/capability-development announcement (ecosystem: manufacturer + defense), not conflict
  analysis or operational-use attribution, since no conflict or operational use is implicated;
  flag for Florian if an orbital-weapons-concept story like this should be scoped differently.
  Aviation Week (trade) and Tech Times, explicitly crediting Defense News as the original source,
  gave clean `corroboration_2plus` (two genuinely distinct original outlets, not one wire-rewrite).
- 2026-11-20-M: A WebSearch-sourced "India Today Digital" ISRO Gaganyaan G1 delay-to-February-2027
  story (unnamed officials, anonymous sourcing) had two mirrors (CSR Journal, NewsBytes) that both
  explicitly credit India Today Digital as their own source; treated as ONE source per the
  standing credits-the-original-outlet-by-name non-independence rule, landing an honest SNR 2
  (`crawl: "found_none"`) rather than `corroboration_2plus` padding from the mirror count.
- 2026-11-20-N: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 4 new,
  3 updated, 0 held"), 1318 items up from 1314. Confirmed via a direct `jq` read of all four new
  items' `snr`/`category`/`impact` fields and all three updated items' grown `sources`/`updates`
  arrays (FCC Upper C-band: 10 sources, 5 updates, SNR held at 5; Atomic-6: 4 sources, 2 updates,
  SNR held at 4; Telesat/Dominion: 4 sources, 1 update, SNR held at 4, a copy-only enrichment at
  the non-first-party ceiling). All three mandatory HTML sources (Planet Labs, BlackSky, EUSPA
  procurement) and 14 of 17 signals channels traced to already-published ground; 2 dropped as
  harvester-duplicate domains (spacepolicyonline.com, europeanspaceflight.com bare sites),
  `europeanspaceflight.substack.com` 403'd. `bun run build` was not attempted, per the 2026-09-09
  CLAUDE.md procedure update.

## Narrow re-check, ~1h13m gap, unfiltered full source list (2026-11-20, fourth)

- 2026-11-20-O: A thepeninsulaqatar.com mirror of Xinhua's same-day Long March 8A/SatNet Group 30
  report stated the launch date as "November 21," a full day off every Chinese-language source
  (Xinhua, The Paper, Sina, 21jingji) and Launch Library's own 11:59 UTC Nov. 20 timestamp; trusted
  the converging Chinese-language sources and LL2 over the one English mirror's date rather than
  split the difference, consistent with the standing single-outlet-conflicts-with-everything-else
  caution.
- 2026-11-20-P: Vivienne Machi's Aviation Week author page 403'd on the first fetch attempt this run
  but succeeded on a second, immediately-retried fetch with no change in approach; worth retrying
  once before logging a 403 as a failed attempt, since the page has flipped between the two outcomes
  across sweeps with no apparent pattern. Its newest byline ("Demand For Rides Ignites Rocket
  Developments," Nov. 19, on AST SpaceMobile's Blacklift rocket amid the industry launch-capacity
  crunch) was a paywalled recap of the already-published Nov. 6 Firefly/AST SpaceMobile Blacklift
  item with no new fact beyond its own teaser paragraph; left unpatched as too thin to add anything.
- 2026-11-20-Q: A discovery-pass DIA "Challenges to Security in Space" report finding ("Russia is
  developing a nuclear space weapon") was judged out of scope on the standing institutional-
  intelligence-disclosure precedent (DSP retirement, Space RCO jammers, the China DIA spaceplane
  story): the report names no specific commercial operator, contractor, or transaction, only generic
  language about satellites "operated by countries and companies around the world." A CoStar
  Group/Vexcel $730M acquisition read as a strong EO-sector M&A gap on headline alone but Vexcel
  turned out to be a manned-aircraft aerial-imagery company (UltraCam cameras on airplanes, not
  satellites); out of scope entirely despite the imagery-industry framing in coverage, same
  space-derived-but-not-actually-space-hardware judgment as 2026-11-19-F's HallTech thruster-tech
  exclusion.
- 2026-11-20-R: Andrew Parsonson's bluesky surfaced the sweep's only genuine signals-pass find: a
  europeanspaceflight.com piece on Greenland's government admitting (in a Nov. 5 parliamentary
  response, chased per the predates-window exception) it lacks the resources to meaningfully enforce
  its Starlink ban against reportedly-sneaking Danish soldiers' personal terminals. Single-sourced to
  Parsonson's own site with a genuine `crawl: "found_none"` (no other outlet had covered the Nov. 5
  government response by this run); landed SNR 4 anyway via the `whitelist`/`observer` floor, the
  same floor-survives-found_none mechanic as the 2026-10-26-E Zvezda case and 2026-10-29-N Amur-SPG
  case. A Marcos-at-APEC "Philippines in early talks with SpaceX over launch sites" story (Daily
  Tribune lead, mainstream; The Deep Dive corroboration, informal) needed three `dedup_distinct`
  entries against unrelated same-window SpaceX+launch items (Starship Flight 15, two launch-capacity
  commentary pieces) purely on company+category overlap, extending the standing prolific-actor
  pre-emption pattern to a government/company story rather than a company's own announcement.
- 2026-11-20-S: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on four
  same-company-plus-category dedup collisions at once (three on the Philippines item, one on the
  Greenland item, all against unrelated SpaceX+launch/regulatory items in the window); adding the
  `dedup_distinct` entries merged cleanly on the second attempt ("merged 3 new, 0 updated, 0 held"),
  1321 items up from 1318. Confirmed via a direct `jq` read of all three new items' `snr`/`category`/
  `impact`/`sources` fields (SatNet Group 30: SNR 4, aggregator base plus `corroboration_2plus`;
  Philippines/SpaceX: SNR 4, mainstream base plus `corroboration_2plus`; Greenland/Starlink: SNR 4,
  whitelist `observer` floor surviving `found_none`) and a `jq empty` parse check on all six touched
  data files (items, held, state, source_ledger, sources, candidates); held and registry-candidates
  were untouched (no held entries; none of the three companies/entities touched a crossfeed-eligible
  registry field). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~7h gap, unfiltered full source list (2026-11-21)

- 2026-11-21-A: A Via Satellite "SatSure Raises $21M, With Sovereign Fund Investment" piece turned out
  to be the SAME funding event as the same-day Reuters-led item already published hours earlier (`2026-
  11-20-satsure-antariksh-vc-fund-7m`), not a separate round: Reuters' $7 million figure covered only the
  Antariksh Venture Capital Fund's own tranche of a $21 million total raise that Via Satellite reported
  in full ($17.6M equity, $2.7M debt, $1.1M secondary). Patched the existing item to state the full round
  and attribute each outlet's own figure for AVCF's slice (Reuters ~$7M/600M rupees vs Via Satellite
  $6.4M) rather than force them to agree, per the standing metric-mismatch-is-annotated rule. Worth
  checking whether a "new" funding-amount headline is actually a bigger-picture restatement of a same-day
  item's own round before treating the bigger number as a distinct raise.
- 2026-11-21-B: A corroboration_2plus bump on an item that already carries a standing `corroboration_none`
  penalty from its initial scoring does NOT cancel that penalty out to the base tier; both modifiers are
  logged and net together (base 3, -1, +1 = 3 here), one level below what a corroboration_2plus-only item
  would land at (4). Worth not assuming a later-arriving second source fully erases an earlier honest
  `found_none` finding in the trace.
- 2026-11-21-C: Himes' (incoming House Intelligence chair) letter threatening to withhold SpaceX funding
  over the unexplained October Starshield/Ukraine slowdown, and Apollo/Goldman's final $44 billion pricing
  of SpaceX's Nvidia GPU financing (up from the $40B/$43B figures already in the item, with exact tranche
  yields from Apollo's own release), and SpaceX's own denial of responsibility for the Mexico Starship-
  debris complaint, all folded cleanly as `attach`+`patch` enrichments onto their respective living-document
  items with no `bump` needed (all three already sat at their indirect-sourcing ceiling of 4). cnn.com
  403'd and a direct Yahoo mirror plus the Kyiv Independent's own write-up both worked for the Himes story.
- 2026-11-21-D: A "Hunters sue SpaceX, DOTD to preserve lease access" story (thecurrentla.com, a new,
  distinct Louisiana lawsuit over duck-lease canal access, separate from the standing Vermilion Parish
  Open Meetings Law suit) 403'd on two direct fetch attempts; two older background pieces (973thedawg.com,
  louisianasportsman.com, both from August/September) fetched fine but predate this specific filing and
  couldn't confirm its facts. Left undrafted rather than publish from a WebSearch synthesis of the one
  inaccessible original report, per the standing never-draft-from-synthesis-of-an-unfetched-page rule. A
  WWLTV piece on a related Louisiana permit hurdle also failed (403, then 404 on a corrected URL).
- 2026-11-21-E: Vivienne Machi's (mandatory fetchable signals channel) Nov. 20 Aviation Week byline on
  Turion Space's GEO Space Domain Awareness "design milestone" was left undrafted: the article is paywalled
  beyond its opening sentence, and an open-web search for the underlying program traced its Critical Design
  Review to September, with no directly-fetched source confirming today's byline describes a genuinely new
  Nov. 20 development rather than a late recap.
- 2026-11-21-F: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 3 new, 4
  updated, 0 held"), 1324 items up from 1321. Confirmed via a direct `jq` read of all three new items'
  `snr`/`category`/`impact` fields (FCC ESIM order: SNR 4, major; SSC Space/NTT and Sidus Space/Argotec:
  SNR 4, noise) and all four updated items' grown `sources`/`updates` arrays (Starlink/Ukraine saga: 104
  sources, 49 updates; SpaceX GPU financing: 15 sources, 10 updates; Flight 15 Mexico debris: 4 sources, 1
  update; SatSure: 2 sources, 1 update, SNR 2 to 3), the sweep log's two `snr_movements` entries, and a `jq
  empty` parse check on all seven touched data files (items, held, state, source_ledger, sources,
  candidates, registry-candidates); held and registry-candidates were untouched (no held entries; none of
  the three new items' companies had a registry profile with a like-for-like crossfeed metric). `bun run
  build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~4h47m gap, unfiltered full source list (2026-11-21, second)

- 2026-11-21-G: A "Morgan Stanley Starlink Tesla Report: 36% by 2040" shattered.io queue lead (and its
  NAI500/investing.com/BigGo mirrors) all traced to the SAME Adam Jonas note first covered by BigGo Finance
  and Investing.com on September 21, 2026; left undrafted as a stale resurfacing, extending the standing
  page-load-date-is-not-proof-of-age pattern (2026-10-22-M, 2026-11-18-J) to analyst-note commentary
  specifically, not just press releases.
- 2026-11-21-H: A Senate NASA Authorization Act (S.933) "extends ISS to 2032" queue lead read as fresh (a
  newspaceeconomy.ca piece citing a November 9 "Senate-reported" calendar placement) but the underlying
  committee passage was SpaceNews-confirmed to March 4, 2026; the only genuinely new fact was a procedural
  calendar placement 8 months later, with no floor vote. Left undrafted as too thin/not-yet-passed, same
  judgment as the standing still-unveiled-appropriations-bill precedent (2026-11-17-L).
- 2026-11-21-I: Three Gray Television/Nexstar-network local-news mirrors of the same SpaceX Vermilion Parish
  Coastal Use Permit story (theadvocate.com, acadiananewsfirst.com, klfy.com) all carried the identical
  byline (Claire Taylor) and text; attested `crawl: "found_none"` and cited only the original (The Advocate)
  rather than stacking the same-author mirrors as independent corroboration, consistent with the standing
  same-byline-is-one-source rule extended from wire services to a shared local-TV content network. klfy.com
  itself 403'd on a direct fetch; acadiananewsfirst.com (same publisher group) worked as a readable mirror
  of the identical text for confirmation purposes only, not as a second scored source.
- 2026-11-21-J: A routine classified Falcon 9 NSSL launch (USSF-317) had zero trade/mainstream pickup beyond
  a local Santa Barbara TV affiliate (keyt.com) and a low-profile business portal (businessupturn.com, classed
  `informal`); published off Launch Library's own tracking data as the `aggregator` lead per the standing
  "every on-scope launch publishes, weak sourcing is never a hold reason" rule, needing three `dedup_distinct`
  entries against unrelated same-window SpaceX+launch commentary/talks items purely on company+category
  overlap.
- 2026-11-21-K: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on a 142-char tagline and the
  USSF-317 item's triple company+category dedup collision at once; merged cleanly on the second attempt
  ("merged 3 new, 0 updated, 0 held"), 1327 items up from 1324. Confirmed via a direct `jq` read of all three
  new items' `snr`/`snr_trace`/`category`/`impact` fields (Satellogic/Common Space: SNR 5, first-party
  ceiling; USSF-317: SNR 4, aggregator base plus mainstream/informal corroboration; Vermilion Parish CUP: SNR
  2, mainstream base minus honest `corroboration_none`) and a `jq empty` parse check on all six touched data
  files (items, held, state, source_ledger, sources, candidates); held and registry-candidates were untouched
  (no held entries; only the Satellogic item had a like-for-like crossfeed metric, `sats_launched_total`).
  `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~7.5h gap, unfiltered full source list (2026-11-21, third)

- 2026-11-21-L: A near-total-junk 77-candidate queue (SpaceX/Tesla-merger and Musk-politics spam, launch-alert
  and viewing-guide Bluesky bots that only restate already-known launches, an "@everythingspace.bsky.social"
  aggregator feed that mirrors already-known trade headlines) still yielded four open-web-discovery items:
  GomSpace's own press release never names Blue Origin as the customer for its 8 MEUR Oasis lunar contract
  ("a leading North American space company," consistent with its January first-phase release), while
  europeanspaceflight.com's own reporting makes the Blue Origin/Project Oasis identification; led with
  GomSpace's own-domain release reclassified `wire_pr` (no registry organization entity, same precedent as
  OVHcloud 2026-10-25-G) and attributed the Blue Origin tie to European Spaceflight in the copy rather than
  stating it as GomSpace's own claim.
- 2026-11-21-M: A WebSearch-surfaced europeanspaceflight.com "Isar Aerospace signs $112.5M deal for dedicated
  launch site in Canada" headline read as a fresh gap but its own byline dated it July 7, 2026; the body's
  2026-2028 milestone dates (statement of work, pad handover, first launch) made it look current on a skim.
  Worth checking a WebSearch-surfaced trade article's own byline date before treating a multi-year-milestone
  story as new, extending the standing page-load-date-is-not-proof-of-age pattern to byline dates specifically.
- 2026-11-21-N: A Seagate Space/Kratos Defense "offshore rocket launch" deal (tbbwmag.com) described a mobile
  sea platform for "missile tests," "hypersonic testing," and "ballistic-missile targets," not an orbital
  launch vehicle service; left out of scope as suborbital defense target testing rather than drafted as a
  spaceport/launch-services item, on the standing orbital-only launch-vehicle scope rule.
  Also left out: a Florian Rabitz/Xiao-Shan Yap academic journal article calling for a lunar-industrialization
  moratorium (no tracked commercial actor, an advocacy paper rather than an event or a commentary-eligible
  signals/outlet voice) and NASA's own April-2026-dated "$476M Commercial Satellite Data" resurfacing already
  flagged stale by 2026-10-22-J.
- 2026-11-21-O: The Paraguay Starlink-schools item's two independently-written, different-domain sources
  (revistaplus.com.py's Nov. 16 original with the Copaco GM's named quote; hoy.com.py's Nov. 20 follow-up with
  a department-level installation breakdown) collapsed to ONE corroboration unit at finalize under the
  `same_domain` label despite being genuinely different domains; final SNR landed at the honest mainstream
  base of 3 rather than a `corroboration_2plus` 4. Submitted both sources anyway per the standing
  don't-under-submit-a-source-list-out-of-fear-of-collapse practice (2026-10-24-C); the collapse rule's exact
  trigger here (domain vs. title-similarity) is worth double-checking in `scripts/snr/corroboration.ts` next
  time a cross-domain pair collapses unexpectedly.
- 2026-11-21-P: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on four same-company-plus-
  category dedup collisions at once (GomSpace/Blue Origin vs. both the unrelated NSSL Lane 2 contract-mod and
  the unrelated Google/New Glenn Suncatcher item, both sharing Blue Origin + category contract; BepiColombo vs.
  both the unrelated ESA Plasma Observatory selection and the unrelated JAXA Hayabusa2 retarget, both sharing
  the agency + category science; Paraguay/Starlink vs. the unrelated Senate Appropriations SpaceX sole-source
  item, sharing SpaceX + category procurement); four `dedup_distinct` entries cleared it on the second attempt
  ("merged 4 new, 1 updated, 0 held"), 1331 items up from 1327. Confirmed via a direct `jq` read of all four
  new items' `snr`/`category`/`impact` fields and the Starship Flight 15 item's grown `sources`/`updates`
  arrays (15 sources, up from 14; 5 updates, up from 4, recording Musk's Nov. 18 decision to retire Ship 42 for
  display rather than refly it), the sweep log's `corroboration_collapses` entry for the Paraguay same-domain
  case above, and a `jq empty` parse check on all seven touched data files (items, held, state, source_ledger,
  sources, candidates, registry-candidates); held and registry-candidates were untouched (no held entries;
  none of the four new items' companies had a registry profile with a like-for-like crossfeed metric). `bun
  run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~2h gap, unfiltered full source list (2026-11-21, fourth)

- 2026-11-21-Q: Five separate queue/discovery candidates in one pass all traced to stories already fully
  captured under existing items with no new facts: a Futurism "SpaceX lenders horrified" AI-chips piece and a
  Bloomberg "Credit Weekly" piece were both rewrites of the same FT/Apollo reporting already attached to the
  2026-10-06 GPU-financing item; a Yahoo Finance "Google paying SpaceX $30 billion" (Jim Cramer) piece and a
  "Musk won't take stock awards for merging with SpaceX" piece both resurfaced facts (the $920M/month Google
  compute deal, the exact DealBook Summit stock-award quote) already verbatim in existing items. Left all four
  undrafted rather than publish a duplicate card with no new information.
- 2026-11-21-R: Two further candidates were stale resurfacings disguised as fresh by today's load/post date,
  extending the standing page-load-date-is-not-proof-of-age pattern: a Satellogic "$18 million contract"
  press release (satellogic.com itself) actually dated May 26, 2026, and a "European Southern Observatory
  calls for a 100,000-satellite limit" story (via a Bluesky repost) whose original Fast Company reporting
  dated to July 3, 2026. Checking a first-party press release's own dateline, not just when a Bluesky bot
  reposted it, caught the first one; checking the original outlet's byline date (not the aggregator's) caught
  the second.
- 2026-11-21-S: A WebSearch for the Mexico/Texas Starship-debris angle surfaced an unrelated June 2025
  "Sheinbaum threatens to sue SpaceX" story from a prior, different Starbase explosion incident; confirmed via
  the article's own dateline before treating it as a new escalation on the current Nov. 17-21 Playa Bagdad
  Flight 15 debris story, which the sitting item already covers via its Nov. 21 Mexico News Daily addition.
- 2026-11-21-T: Of 17 fetchable signals channels, Bluesky profile pages fetched via `bsky.app/profile/<handle>`
  return only the bare handle with no post content (the page is JS-rendered); the public AT Protocol endpoint
  `https://public.api.bsky.app/xrpc/app.bsky.feed.getAuthorFeed?actor=<handle>&limit=10` returns the actual
  posts with `indexedAt` timestamps and works as a direct fetch. Use the API endpoint, not the bsky.app profile
  URL, for any fetchable-channel signals pass on a Bluesky handle.
- 2026-11-21-U: Only one genuine action survived this pass: Indian Masterminds and BehindTheBlack both
  independently rewrote the same India Today Digital Gaganyaan G1 delay report (2026-11-20 item), corroborating
  rather than duplicating it; attached both via `updates[].attach` with `bump: "corroboration_2plus"`, raising
  the item from SNR 2 to 3. `bun scripts/finalize-sweep.ts` merged cleanly on the first attempt ("merged 0 new,
  1 updated, 0 held"). Confirmed via a direct read of the updated item's grown `sources`/`secondary_urls` and
  `snr_trace.history` entry, the sweep log's `snr_movements` entry, and a `jq empty` parse check on all six
  touched data files (items, held, state, source_ledger, sources, candidates); held was untouched. `bun run
  build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Deep sweep, ~5.5h gap, unfiltered full source list (2026-11-22)

- 2026-11-22-A: A huge (714-candidate) deep-mode queue was almost entirely SpaceX/Tesla-merger and
  Anthropic-IPO stock chatter, Starlink/Ukraine-saga rehash, and launch-alert bots, plus five full
  Via Satellite queue entries that were all already published same-week; the genuine finds came from
  the mandatory HTML-only sources (NOAA CRSRA's Nov. 17 EU Space Act procedural update led to searching
  out the actual Nov. 19 ITRE committee vote itself, 72-1-2, which the queue never surfaced directly)
  and the discovery pass. A DeepSat/EraDrive VLEO-autonomy MoU had only one fetchable source
  (deepsat.com's own newsroom, reclassified `wire_pr` since neither company has a registry organization
  profile for the anti-spoof check); a WebSearch snippet confirmed a SpaceWatch.GLOBAL piece also
  covered it, but SpaceWatch.GLOBAL 403'd on every direct WebFetch attempt (plain http, cache, and
  retry), so it was left uncited rather than drafted from a search-snippet synthesis of an unfetched
  page; `crawl: "found_none"` was the honest attestation even though coverage demonstrably existed,
  since none of it was independently fetchable this run.
- 2026-11-22-B: A Bluesky "satellite constellation" search hit ("Dingo Sat Constellation Phase 1
  deployed 42 Ku-band satellites... Australia's sovereign broadband satellite constellation") could
  not be corroborated by any dedicated WebSearch at all, not even a single mention of a "Dingo"
  satellite program anywhere; treated as a fabricated/hallucinated bot post per the standing
  2026-10-23-C/G pattern and left entirely unchased, not even held.
- 2026-11-22-C: The AT Protocol `getAuthorFeed` endpoint, the standing workaround for blank `bsky.app`
  profile pages, returned real-looking but stale, months-old cached posts for four signals accounts
  this run (Eric Berger, Jeff Foust, Tim Farrar, Caleb Henry) while working freshly for others (Marco
  Langbroek, Josef Aschbacher, Anatoly Zak, Andrew Jones, Andrew Parsonson, SpacePolicyOnline); worth
  sanity-checking a bluesky fetch's newest post date against `lastSweep` before trusting it as current,
  since the endpoint can silently serve a cached snapshot per-account rather than erroring.
- 2026-11-22-D: A Roscosmos/Buro 1440 "Rassvet" (nicknamed "Russian Starlink") satellite-failure story
  on Anatoly Zak's own site traced, on the actual detail page, to a batch launched in July with
  predicted reentry dates of Oct. 30 and Nov. 6 and a last page update of Nov. 2; by this run's Nov. 22
  date the predicted reentries had already passed with no fresh November development stated, so it
  read as stale rather than a live incident and was left undrafted rather than republished as news.
- 2026-11-22-E: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 5 new, 2
  updated, 0 held"), 1336 items up from 1331. Confirmed via a direct `jq` read of all five new items'
  `snr`/`category`/`impact` fields (EU Space Act ITRE vote and NATO Global Data Marketplace both SNR 4
  off `corroboration_2plus`; DeepSat/EraDrive SNR 3, `wire_pr` base minus `corroboration_none`; ECOSAT-1
  SNR 4; NASA Perseverance/Odyssey SNR 5, `first_party` ceiling) and both updated items' grown
  `sources`/`updates` arrays (Artemis III/IV mission plan: 6 sources, 3 updates; Starship Flight 15
  catch: 17 sources, 6 updates), the sweep log's `mode: "deep"` entry, and a `jq empty` parse check on
  all seven touched data files (items, held, state, source_ledger, sources, candidates,
  registry-candidates); held and registry-candidates were untouched (no held entries; none of the five
  new items' companies had a registry profile with a like-for-like crossfeed metric). `bun run build`
  was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~9h15m gap, unfiltered full source list (2026-11-22, second)

- 2026-11-22-F: Of 15 fetchable-leg fetches this run (10 bluesky via the AT Protocol `getAuthorFeed`
  endpoint, 5 sites), every single one returned content that predated this run's `lastSweep`
  (2026-11-22T05:41 UTC) by hours to months, including channels not previously flagged as
  serving stale cache (Josef Aschbacher, Marco Langbroek, SpacePolicyOnline bluesky, Andrew
  Jones, Andrew Parsonson bluesky). Worth treating the bsky stale-cache issue (2026-11-22-C) as
  a general per-run risk rather than a fixed list of four accounts; sanity-check newest-post
  timestamps against `lastSweep` every time, not just for the previously-identified names.
- 2026-11-22-G: A WebSearch-surfaced NewSpace India Limited/Australia "Space MAITRI" $18M MoU
  story (newsbytesapp, pwonlyias, indiastrategic, latestly, diplomacyindia) could not be pinned
  to a fresh November 2026 signing: the underlying Launch Service Agreement traces to a June 26,
  2024 signing at India Space Congress, and no fetched source stated a distinct new November
  2026 action (ratification, amendment, or launch-date confirmation) beyond restating the
  original 2024 deal terms. Left undrafted as unconfirmed-fresh rather than guess which framing
  was correct, extending the standing page-load-date-is-not-proof-of-age pattern to a case where
  multiple outlets disagree on the underlying event's actual year.
- 2026-11-22-H: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on three
  same-company-plus-category dedup collisions at once (SpaceX + launch, against two unrelated
  commentary items and the Philippines launch-site-talks item, none caught by the initial
  single-collision check against USSF-317) and a second attempt on a 168-char tagline (a
  pre-existing item's own tagline, carried over unchanged into an enrichment patch that reused
  the full `explainer` block rather than touching only `what_happened`); three added
  `dedup_distinct` entries plus a shortened tagline merged cleanly on the third attempt ("merged
  1 new, 1 updated, 0 held"), 1337 items up from 1336. Confirmed via a direct `jq` read of the
  new item's `snr`/`snr_trace`/`category`/`impact` fields (NROL-136 Vandenberg turnaround record:
  SNR 4, trade base plus `corroboration_2plus`) and the updated GPU-financing item's grown
  `sources` (17, up from 15) and `updates` (11, up from 10) arrays, plus a `jq empty` parse check
  on all six touched data files (items, held, state, source_ledger, sources, candidates); held
  and registry-candidates were untouched (no held entries; the new item stated only a
  pad-turnaround time and a single booster's flight count, neither a like-for-like registry
  metric). Worth patching only the specific field needing new text (`what_happened`) rather than
  re-supplying an update patch's entire `explainer` block verbatim, to avoid accidentally
  re-triggering field-length gates on text that was never meant to change. `bun run build` was
  not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~2h13m gap, unfiltered full source list (2026-11-22, third)

- 2026-11-22-I: A near-total-junk 32-candidate queue was entirely NROL-136 launch rehash from a
  dozen angles (already published same-day), NSSL Lane 2/Starship Flight 15/Mexico-debris recaps,
  SpaceX/Tesla-merger and Anthropic-IPO chatter, and two off-topic Futurism lifestyle pieces; a
  routine ground test was nearly drafted as new (an Atomic-6 "tests new space Armor to protect
  astronauts" Satellite Evolution piece) before a direct read of the existing Oct. 20 Atomic-6
  item showed the identical Texas A&M hypervelocity test and CEO quote were already folded in via
  a Nov. 20 update two days earlier; grepping an existing item's own `updates[]` log, not just its
  original `what_happened`, caught the duplicate.
- 2026-11-22-J: Google News RSS redirect URLs again failed to resolve via WebFetch this entire run
  (bare "Google News" header, no content), extending the standing 2026-10-25-A/E outage pattern;
  WebSearch-plus-direct-outlet-URL was the only working path for every Google News-sourced lead.
  A Sandra Erwin (X search leg) SpaceNews piece on the Space Data Network Backbone's accelerated
  launch cadence was itself paywalled and never directly fetched; rather than cite it from a
  WebSearch synthesis, chased the same facts through Spaceflight Now's own live-coverage page
  (successfully fetched directly), which verbatim-confirmed USSF-317 was the sixth R-designated
  SDN Backbone launch (R-1 through R-6, matching the existing item's independent Tech Times count)
  and stated the accelerated regional-this-year/global-next-year schedule; folded into two
  existing items (USSF-317's payload-ID confirmation, the $2.3B SDN contract item's bump to 4) as
  attach+patch rather than drafted as a new item, since both were the same program already
  covered.
- 2026-11-22-K: Elon Musk's SpaceX-stock-to-every-child pledge (and The Hill's tax-loophole
  critique of it) was judged out of scope: it is Musk's personal estate/tax-planning vehicle using
  his own shares as the asset, not a disclosed SpaceX corporate transaction (no funding round, 8-K,
  M&A, or filing), and no commercial-market consequence is stated. A routine CRS-35 Dragon cargo
  splashdown (ISS resupply mission already published at launch) was left undrafted as the
  splashdown/return-leg analogue of a scheduled-launch-succeeding-on-schedule noise item, with no
  new company fact to add. Flag both for Florian if either read is too strict.
- 2026-11-22-L: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new,
  3 updated, 0 held"), 1337 items unchanged (update-only sweep). Confirmed via a direct `jq` read
  of all three updated items' `snr`/`sources`/`updates` fields (USSF-317: SNR unchanged at 4, 5
  sources, 2 updates; SDN contract: SNR 3 to 4 via `corroboration_2plus`, 2 sources, 1 update;
  NROL-136: SNR unchanged at 4, 3 sources, 1 update), the sweep log's `snr_movements` entry, and a
  `jq empty` parse check on all six touched data files (items, held, state, source_ledger,
  sources, candidates); held and registry-candidates were untouched (no held entries; all three
  touched items were updates, which carry no crossfeed block). `bun run build` was not attempted,
  per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~6.5h gap, unfiltered full source list (2026-11-23)

- 2026-11-23-A: Two different banks' SpaceX price targets landed on the identical $210 figure five
  months apart (UBS, July 7, 2026; Jefferies, Nov. 22, 2026, initiating fresh coverage); the
  matching number alone is not proof of a stale resurfacing, but it is worth double-checking the
  byline date on any "new" analyst note whose price target matches a figure already seen, since a
  coincidence like this is exactly the shape a stale-recirculation trap takes. Confirmed Jefferies
  was the genuinely new Nov. 22 initiation by checking both notes' own publish dates directly.
- 2026-11-23-B: AskTraders.com and TheFly (via TipRanks) both carried byte-identical analyst-note
  phrasing ("exceptional" engineering, "durable high growth," "exponential growth," the $8.4
  trillion AI figure) for the same Jefferies initiation, alongside several more mirrors (panews.io,
  phemex.com, chaincatcher.com) with the same wording; treated as one wire source
  (`crawl: "found_none"`, honest SNR 2) rather than padding `corroboration_2plus` from the mirror
  count, extending the standing many-mirrors-of-one-wire-is-not-corroboration rule to sell-side
  research-note pickups specifically. Neither AskTraders.com nor TheFly/TipRanks had prior
  classification precedent in this file; treated both as `trade` (same tier as Benzinga/TheStreet).
- 2026-11-23-C: A ColombiaOne.com queue hit (Colombia's MinTIC filing formal charges against
  Starlink and three mobile carriers over prison signal-blocking failures at four facilities) and
  an independently-fetched Colombian business outlet (Asuntos Legales, different language framing
  of the same facts, `trade`) gave clean `corroboration_2plus` off a `mainstream` lead for a
  genuinely new Latin American regulatory action; no prior item covered Starlink-in-Colombia
  prison-signal enforcement specifically, so no dedup collision beyond the standing
  same-company-plus-category heuristic (three unrelated SpaceX+regulatory items in the window,
  cleared with `dedup_distinct`).
- 2026-11-23-D: A whitelisted signal's bluesky feed (here, Andrew Jones, via a repost rather than
  his own reporting) surfaced the sweep's only genuine signals-pass find: ESA's own "ESA Operations"
  account confirming the Nov. 21 BepiColombo Mercury orbit-insertion thruster burn ran shorter than
  planned due to a software issue. Space.com's own article (already the item's attached lead) had
  already been updated in place with the same quote, so no new source URL was attached, just a
  copy-only `updates[].patch` resync, the same shape as the standing 2026-11-08-I/2026-11-18-L
  pattern of re-checking an already-cited page's current content before assuming nothing changed.
- 2026-11-23-E: A Houston Chronicle follow-up (Molly Wilhelm) on the open Starship Flight 15
  Tamaulipas debris item was paywalled directly (402 on its own `tollbit.chron.com` redirect target)
  but a Yahoo republish explicitly crediting "Houston Chronicle" by byline worked cleanly; it also
  corrected a WebSearch synthesis that had misattributed a Conibio Global conservation-group quote
  ("the evidence is in Mexico... must be treated with the seriousness it deserves") to an unnamed
  Mexican government official, confirming the standing never-trust-a-synthesis-for-attribution
  pattern extends to quote sourcing, not just figures and dates.
- 2026-11-23-F: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 2 new,
  2 updated, 0 held"), 1339 items up from 1337. Confirmed via a direct `jq` read of both new items'
  `snr`/`snr_trace`/`category`/`impact`/`kind` fields (Colombia/MinTIC: SNR 4, mainstream base plus
  `corroboration_2plus`; Jefferies: SNR 2, trade base minus `corroboration_none`) and both updated
  items' grown `sources`/`updates` arrays (BepiColombo: 2 sources unchanged, 1 update; Tamaulipas
  debris: 5 sources up from 4, 2 updates up from 1), the sweep log's one unrelated persistence-bump
  `snr_movement` (Marble Imaging 2 to 3), and a `jq empty` parse check on all six touched data files
  (items, state, held, source_ledger, sources, candidates). `bun run build` was not attempted, per
  the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~5h13m gap, unfiltered full source list (2026-11-23, second)

- 2026-11-23-G: Google News RSS redirect URLs again failed to resolve via WebFetch this entire run
  (bare "Google News" header, no content, on 5 separate attempts), extending the standing
  2026-10-25-A/E/2026-11-22-J outage pattern across a fourth day; WebSearch-plus-direct-outlet-URL
  remained the only working path for every Google News-sourced queue lead.
- 2026-11-23-H: A SatNews piece ("Scientists and Regulators Weigh 150x Emission Claims...") on
  SpaceX's pending FCC million-satellite data-center filing had no byline, no named study, and no
  link to its source, failing the attribution bar outright; a dedicated WebSearch traced the actual
  claim to a named UCL preprint (Eloise Marais and Connor Barker, awaiting peer review in the ACS
  journal *Earth and Space Chemistry*), which essopenarchive.org itself 403'd on direct fetch.
  Scientific American (Nov. 18, byline Jacklin Kwan, a direct Marais quote) and Futurism (Nov. 22,
  independently written, a different Marais quote) both fetched cleanly and gave clean
  `corroboration_2plus` at the mainstream base tier; led with the earlier, more-detailed outlet
  rather than the thin trade piece that actually surfaced in the queue. Worth remembering that when
  an academic preprint is the real newsy fact, lead with whichever mainstream outlet's own reporting
  you can directly fetch, not the (likely 403'd) preprint host or a thin, unbylined trade rewrite.
- 2026-11-23-I: A Bluesky "satellite constellation" search hit claiming Poland's Creotech got a
  fresh "€59M" sovereign-constellation funding round traced, on a dedicated search, to the CAMILA
  program's original April 2025 ESA contract (later extended to ~€59M total, still within 2026);
  left undrafted as a stale resurfacing rather than republished off the bot repost's framing.
- 2026-11-23-J: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on six
  same-company-plus-category dedup collisions at once (four on the UCL/SpaceX emissions item, two
  on the Citi price-target item, all against unrelated SpaceX regulatory/financial items in the
  window); adding the `dedup_distinct` entries merged cleanly on the second attempt ("merged 4 new,
  0 updated, 0 held"), 1343 items up from 1339. Confirmed via a direct `jq` read of all four new
  items' `snr`/`category`/`impact`/`kind` fields (BTC/Botswana: SNR 4, trade base plus
  `corroboration_2plus`; UCL emissions study: SNR 4, mainstream base plus `corroboration_2plus`;
  AssamSAT: SNR 4, mainstream base plus `corroboration_2plus`; Citi price target: SNR 2, trade base
  minus `corroboration_none`) and a `jq empty` parse check on all seven touched data files (items,
  state, held, source_ledger, sources, candidates, registry-candidates); held and
  registry-candidates were untouched (no held entries; none of the four new items' companies/
  entities had a registry profile with a like-for-like crossfeed metric). `bun run build` was not
  attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~6h gap, unfiltered full source list (2026-11-23, third)

- 2026-11-23-K: A Payload "Industry Shares Plan for Moon Base Power Tower" piece read like a fresh
  gap on first glance but turned out to be a deeper feature on the already-published Nov. 10
  Redwire $40M NASA Moon Base contract (same figure, same program), naming the broader architecture
  (miniCAST) and two uncredited-elsewhere partners (Blue Origin's Honeybee Robotics for storage,
  Yank Technologies for wireless power transfer); folded in as a no-bump `attach`+`patch` rather
  than drafted as a new item. Worth checking a company's most recent registry items by name before
  treating a differently-titled feature as a new program.
- 2026-11-23-L: A CGTN "UK joins 10 other nations in NATO STARLIFT" piece read as fresh news but the
  existing Nov. 17 STARLIFT item already named the UK as one of the ten founding Allies in its own
  `what_happened` text; left entirely unpatched as a stale-framing resurfacing, not a UK-specific
  development. Also left out: Nara Space's and ISRO's CARTOSAT-2F "satellite exceeds design life"
  design-life-milestone recaps (routine operational status, no commercial action, same shape as the
  standing evergreen-milestone exclusion), an ISpA conference recap restating already-known
  Jio/OneWeb/Starlink India spectrum status with no new dateable action, and an Iran intelligence-
  ministry weapons-seizure release whose only Starlink angle was one terminal among hundreds of
  firearms seized from alleged separatists (no commercial-operations angle, unverified claims about
  unnamed detainees).
- 2026-11-23-M: `bun scripts/finalize-sweep.ts` rejected the first two draft attempts on two
  different updated items' taglines exceeding 140 chars (one at a time, since the gate reports only
  the first violation); merged cleanly on the third attempt ("merged 2 new, 3 updated, 0 held"),
  1345 items up from 1343. Confirmed via a direct `jq` read of both new items' `snr`/`category`/
  `impact` fields (Eutelsat/Space Force: SNR 4, trade base plus `corroboration_2plus`; Verde
  Technologies/ISS: SNR 2, trade base minus `corroboration_none` off a single-sourced Payload
  exclusive) and all three updated items' grown `sources`/`updates` arrays (Redwire Moon Base: 3
  sources, 1 update, SNR unchanged at 4; Poland Starlink sabotage saga: 16 sources, 6 updates, SNR
  unchanged at 4; Quantum Space SPAC: 5 sources, 2 updates, SNR unchanged at its official_record
  ceiling of 5), and a `jq empty` parse check on all six touched data files (items, held, state,
  source_ledger, sources, candidates); held and registry-candidates were untouched (no held
  entries; neither new item's company had a registry profile with a like-for-like crossfeed
  metric). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~11.7h gap, unfiltered full source list (2026-11-24)

- 2026-11-24-N: A 196-candidate queue almost entirely Tesla-SpaceX-merger stock-reaction spam and a
  massive Pakistani-astronaut/Shenzhou-24 cluster (left out of scope throughout, same no-commercial-
  prime-named precedent as 2026-10-25-H/2026-11-20-C) still yielded six genuinely new items via direct
  IR/trade queue entries rather than Google News: Northrop's sixth Falcon 9 booking for Cygnus (Antares
  330 still undated), a White House Artemis funding-anomalies request, BlackSky's EpochGeo acquisition,
  ISRO's L&T-HAL industry-built-PSLV milestone, a routine Ariane 6/Amazon Leo batch, and Myriota's
  Series C first close. A WebSearch synthesis for "NASA Artemis $2 billion boost" surfaced an Axios URL
  that, fetched via the `r.jina.ai` proxy, turned out to be a verbatim 2019 Trump-administration Artemis
  funding request (same $1.6B-shaped ask, Bridenstine "down payment" quote) rather than today's story;
  caught only by checking the fetched content's own dateline against the headline's claimed year, and
  worth flagging as a new flavor of the stale-resurfacing trap: a search engine can index an old article
  under a URL/headline that reads as current. The live $2B figure was confirmed instead via Politico/
  piqmarkets.com/qncnews.com (all dated Nov. 23) and the earlier-fetched Ars Technica piece.
- 2026-11-24-O: A real figure quoted in a WebSearch result ("Rs 860 crore" for the L&T-HAL PSLV
  contract) did not appear in either directly-fetched article (Tribune, India Strategic) about today's
  ISRO-chief statement; left the figure out of the drafted copy entirely rather than trust the search
  synthesis, consistent with the standing never-state-a-fact-from-an-unfetched-source rule extended to
  numbers a search engine attaches to an otherwise-correct, dated story.
- 2026-11-24-P: `arianespace.com`/`newsroom.arianespace.com` fails the `first_party` anti-spoof check:
  the registry's `arianegroup.json` organization entity records `website` as `ariane.group`, a distinct
  legal entity from Arianespace itself; reclassified Arianespace's own launch-success release to `trade`
  rather than resubmit, same shape as the standing same-company-domain-mismatch precedents (Redwire,
  Airbus, JAXA). Also: Amazon's Leo constellation has no `amazon-leo` registry slug; the entity is still
  filed under the legacy `kuiper` slug/name in `src/data/registry/constellations/kuiper.json` (a
  registry-maintenance item for Florian, not something a sweep can fix) — crossfeed facts on an Amazon
  Leo item must target `entity_slug: "kuiper"`.
- 2026-11-24-Q: Six same-week procurement/contract dedup collisions needed pre-emptive `dedup_distinct`
  entries this run (Northrop/Cygnus vs. the NSSL Lane 2 contract mod sharing company+category; the White
  House Artemis request vs. five unrelated NASA/SpaceX-adjacent procurement items from the trailing
  week), confirming the standing prolific-category pre-emption practice extends to "procurement" as a
  category, not just a single prolific company, once several government funding/contract stories land
  in the same window.
- 2026-11-24-R: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (six dedup collisions
  above, plus the Arianespace first_party misclassification); merged cleanly on the second attempt after
  fixing an invalid `entity_slug` on the Amazon Leo crossfeed fact on a third attempt ("merged 6 new, 5
  updated, 0 held"), 1357 items up from 1351. Confirmed via a direct `jq` read of all six new items'
  `snr`/`category`/`impact` fields and all five updated items' grown `sources`/`updates` arrays
  (Tesla-SpaceX merger committees: 14 sources, 7 updates; Planet European defense deal: 3 sources, 1
  update; Simera Sense/Spacemanic: 2 sources, 1 update; SpaceX BEAD: 3 sources, 1 update; Zvezda PrK: 2
  sources, 1 update), the new `registry-candidates.json` `annotate_mismatch` entry for `kuiper.
  sats_launched_total` (Arianespace's own cumulative count is narrower than the registry field), and a
  `jq empty` parse check on all six touched data files (items, state, source_ledger, sources, candidates,
  registry-candidates); held was untouched (no held entries). `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~9h17m gap, unfiltered full source list (2026-11-25)

- 2026-11-25-A: A near-total-junk queue (SpaceX/Tesla-merger stock chatter, dozens of Shenzhou-24/
  Pakistan-astronaut syndicated wire pickups across small-town US papers via a single AP-style feed,
  off-topic BBC/Futurism/Space.com filler) still yielded four genuinely new items, three found entirely
  outside the queue: a discovery-pass M&A search surfaced Cerberus Capital Management's acquisition of
  Airbus U.S. Space & Defense's satellite manufacturing business (Via Satellite lead, FlightGlobal
  corroboration, both `trade`); Ars Technica's own reporting (unfetchable directly, but readable via the
  `r.jina.ai/<url>` proxy) that Amazon is moving a Falcon 9 mission from 2027 to December 2026 after
  ULA's Vulcan failure, with every other outlet found on a corroboration search explicitly crediting Ars
  Technica as its source rather than reporting it independently (`crawl: "found_none"` despite real
  topical pickup); Palmer Luckey's Nov. 18 DealBook Summit commentary on why Musk "shouldn't have to
  sacrifice the existence of the entire Starlink network" for Ukraine, found via a queue headline chased
  past its Yahoo Finance republish; and Northwood Space's own PR Newswire release on completing a
  full-duplex GEO phased-array link under an existing Space Force prototype contract, found only via
  Vivienne Machi's mandatory Aviation Week author-page leg, not the queue.
- 2026-11-25-B: The standing same-company-plus-category dedup heuristic fired on BOTH new `launch`-
  category and `geopolitical`-category items against items the drafting pass's own `items.json` greps
  (by company name) hadn't surfaced: the Amazon/Falcon 9 item collided with Tim Farrar's Nov. 18
  Falcon-9-access commentary and the Philippines/SpaceX launch-site-talks item (both company SpaceX +
  category launch); the Palmer Luckey commentary collided with the UK MOD Starshield-resilience item and
  the Ramaphosa/Musk South Africa BEE item (both company SpaceX + category geopolitical), neither of
  which shares any topic with Luckey's DealBook remarks. Worth the reminder that a `jq`/grep sweep by
  company name alone, run before drafting, will still miss same-category collisions that don't share any
  obvious keyword with the new item; checking the gate's own rejection message and adding all flagged
  `dedup_distinct` entries in one pass cleared both on the second attempt.
- 2026-11-25-C: `finalize-sweep.ts` also rejected a headline containing the word "milestone" ("Northwood
  Space completes GEO link milestone...") as hype under the exclamation-mark-adjacent hype-word gate;
  renaming to name the actual action ("closes full-duplex GEO link") cleared it immediately. Worth
  screening headline drafts for "milestone," not just obvious hype verbs, before submitting.
- 2026-11-25-D: Shell redirection to write intermediate files (`> /tmp/foo.json`, `> ./scratch.json`) is
  blocked in this sandbox even inside the repo's own working directory; large tool outputs must be read
  back via the harness's own saved-output file path (shown in the truncation notice) with the Read tool's
  `offset`/`limit`, not re-captured by shell redirection. Plan for this when triaging a large
  `candidates-context` queue.
- 2026-11-25-E: `bun scripts/finalize-sweep.ts` rejected the first attempt (four missing `dedup_distinct`
  entries above) and the second attempt (the "milestone" headline hype word); merged cleanly on the third
  attempt ("merged 4 new, 2 updated, 0 held"), 1361 items up from 1357. Confirmed via a direct grep read
  of all four new items' `snr`/`category`/`impact` fields and both updated items' patched headline/copy,
  plus the sweep log's three unrelated persistence-bump `snr_movements` entries and `signals`/`discovery`
  blocks (12-channel signals pass, 4 X handles, 8-query discovery matrix). `bun run build` was not
  attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~12h gap, unfiltered full source list (2026-11-25, second)

- 2026-11-25-F: A near-total-junk ~110-candidate queue (SpaceX/Tesla-merger stock chatter, dozens of
  Shenzhou-24/Pakistan-astronaut syndicated pickups across small-town US papers via a single AP-style feed)
  still surfaced a major first via the Google News launch feed itself: the FCC's same-day grant of SpaceX's
  "Starmind" authorization for up to 1 million orbital data-center satellites, the first US authorization
  for a space-based data-center constellation, widely covered within the hour (Reuters, CNBC, Light
  Reading, Seeking Alpha). Treated as a new item rather than an update to the existing Starmind filing/
  emissions-study items since this is the actual grant, not a filing or a third-party study of a pending
  one; needed `dedup_distinct` against five unrelated same-company-plus-category SpaceX+regulatory items
  in the window (Greenland Starlink enforcement, the UCL emissions study, the Vermilion Parish CUP, the
  BEAD no-cost deal, and Colombia/MinTIC), the last one found only from the gate's own rejection message.
  The FCC's own order (`docs.fcc.gov/public/attachments/DA-26-113A1.docx`) rendered as corrupted binary via
  WebFetch even after Reading the auto-saved local copy (a `.docx`, not a `.pdf`; the standing PDF-local-
  copy workaround does not generalize to Word documents), so the item led on Light Reading (trade) rather
  than an official_record source.
- 2026-11-25-G: Aerospacelab's own Nov. 24 inauguration of its 20,000-square-metre Charleroi satellite
  factory (Iris2's largest single production line, tied to the Sept. 10 €2.4B contract already published)
  surfaced via a Bluesky "satellite constellation" search hit, not the queue; Euronews and Kyiv Post carried
  the identical CEO Benoit Deper quote verbatim, reading as the same AFP wire text, but neither explicitly
  credited AFP and both fetched as distinct domains, so both were submitted per the standing
  don't-under-submit practice and left for the gate's title-collapse detection to adjudicate rather than
  pre-judging it a wire rewrite.
- 2026-11-25-H: Two existing items needed refinement, not new cards: SpaceX's BEAD no-cost deal (2026-11-23)
  had only a vague "~$700M"/"~$636M" range on record; Teslarati and SDxCentral (both fetched directly)
  gave the deal's finalized exact figure ($738M, ~476,000 locations) and new oversight terms (financial
  audits and procurement reporting dropped, performance-only oversight retained), landing a genuine
  `corroboration_2plus` bump (SNR 2 to 3). Louisiana's Nov. 23 pause of SpaceX's Vermilion Parish coastal
  permit review (a wildlife-habitat proximity concern, 30-day response window) patched the existing CUP
  item as a copy-only update, WDSU being the only outlet of several same-headline local-TV pickups
  (klfy.com, myarklamiss.com) that didn't 403 on direct fetch.
- 2026-11-25-I: `bun scripts/finalize-sweep.ts` rejected the first attempt (the Colombia/MinTIC dedup
  collision above, surfaced only in the gate's rejection message despite a pre-draft grep for SpaceX+
  regulatory items in the window); merged cleanly on the second attempt ("merged 2 new, 2 updated, 0
  held"), 1363 items up from 1361. Confirmed via a direct grep read of both new items' `snr`/`category`/
  `impact` fields (FCC Starmind grant: SNR 4, trade base plus `corroboration_2plus`; Aerospacelab factory:
  SNR 4, mainstream base plus `corroboration_2plus`) and both updated items' grown `sources` arrays (BEAD:
  5 sources, SNR 2 to 3; Vermilion Parish CUP: 2 sources, SNR unchanged at 2), plus the sweep log's
  `snr_movements` entry and `signals`/`discovery` blocks (13-channel signals pass, 2 X handles, 8-query
  discovery matrix). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~8.5h gap, unfiltered full source list (2026-11-26)

- 2026-11-26-A: `signalsPass.checked` must list the exact `bsky.app/profile/<handle>` URLs from
  `signals-context`'s `fetchable` array, not the `public.api.bsky.app/xrpc/app.bsky.feed.getAuthorFeed`
  API endpoint actually used to fetch them; the first draft attempt was rejected ten times over (one per
  bluesky channel) for listing the API URLs instead. The standing practice of hitting the AT Protocol
  endpoint to get real content (the bare profile page is a JS shell) is still correct and still required;
  just report it back to the gate under the bsky.app profile URL it corresponds to.
- 2026-11-26-B: A `Rocket Lab posts record $268 million Q3 revenue, $515 million in new Neutron orders`
  item was almost drafted as new before a grep of recent same-company items caught that this exact Nov. 9
  SEC 8-K/earnings release was already published same-week as
  `2026-11-09-rocket-lab-q3-2026-neutron-backlog` (SNR 5, 3 sources, all the same figures). Worth the
  reminder that a discovery-pass WebSearch surfacing a company's own earnings release can look like a gap
  when the original sweep already caught it off the SEC filing directly; grep `items.json` by company
  name across the trailing 2-3 weeks before drafting any financial/earnings item, not just the headline
  terms from the search.
- 2026-11-26-C: SpaceX's own announcement (not Musk's personal pledge) that it will donate one Class A
  share to every active Trump Account, with Musk personally matching the gift, was judged out of scope
  under the same personal-philanthropy-is-not-a-corporate-event precedent as Musk's October pledge
  (2026-11-22-K) and Shotwell's July gift: it is a philanthropic gesture tied to a federal savings program,
  not a disclosed financial transaction (funding round, M&A, 8-K figure, bankruptcy) that changes the
  company's capital structure or market position. The corporate (not purely personal) framing this time is
  a genuine distinction from the prior precedent; flagging for Florian in case the corporate-donation angle
  should be treated differently from a founder's personal gift.
- 2026-11-26-D: A SemiAnalysis-attributed "SpaceX cuts Blackwell GPU spot prices" claim, repeated across a
  dozen crypto/financial-news mirrors (KuCoin, CryptoBriefing, Futunn, Longbridge, AGI Hunt, ExplainX,
  HuggingNews), traced back to an unlinked, never-directly-fetched SemiAnalysis report with no SpaceX or
  Anthropic confirmation; left entirely undrafted per the standing never-draft-from-synthesis-of-an-
  unfetched-page rule, extending it to a secondhand industry-analyst claim rather than a news article.
  A Spain-based EOS-X Space funding round (€110M/$120M, Nov. 6) traced to a stratospheric-balloon tourism
  company, not an orbital one; left out of scope on the standing suborbital/non-orbital-tourism exclusion
  regardless of the funding angle.
- 2026-11-26-E: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the bsky.app URL format
  above, ten violations at once); merged cleanly on the second attempt ("merged 3 new, 2 updated, 0
  held"), 1366 items up from 1363. Confirmed via a direct `jq` read of all three new items' `snr`/
  `category`/`impact` fields (EnduroSat/Blue Origin: SNR 4, trade base plus `corroboration_2plus`;
  MaiaSpace: SNR 2, trade base minus `corroboration_none`, a same-domain mirror having explicitly credited
  European Spaceflight so not counted as independent; GalaxEye/Bellatrix: SNR 4, mainstream base plus
  `corroboration_2plus`) and both updated items' grown `sources`/`updates` arrays (Hera: 4 sources, 1
  update, SNR unchanged at its first-party ceiling of 5; Starlink/Ukraine saga: 107 sources, 51 updates,
  SNR unchanged at its indirect-sourcing ceiling of 4), the sweep log's four unrelated persistence-bump
  `snr_movements` entries, and a `jq empty` parse check on all four touched data files (items, state,
  held, source_ledger); held and registry-candidates were untouched (no held entries; none of the three
  new items' companies had a registry profile with a like-for-like crossfeed metric). `bun run build` was
  not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~3h gap, unfiltered full source list (2026-11-26, second)

- 2026-11-26-F: A near-total-junk 71-candidate queue (SpaceX/Trump-Accounts stock-giveaway pledge mirrors,
  extending the standing personal-philanthropy-is-not-a-corporate-event precedent from 2026-11-22-K/
  2026-11-26-C, plus a Pakistani-astronaut/Shenzhou-24 cluster, out of scope per the standing
  no-commercial-prime-named precedent) and a clean 8-query discovery matrix plus 14/17 fetchable signals
  channels yielded exactly one genuine development, found via Jeff Foust's bluesky repost: on-record
  scientific pushback (astrophysicist Adam Becker and the American Astronomical Society via an AP/KSAT
  piece, Monash University's Michael Brown via his university's own Medianet expert-comment release) against
  the Nov. 25 FCC Starmind authorization, folded in as an `attach`+`patch` enrichment with no `bump` (the
  item was already at its indirect-sourcing ceiling of 4; a 4th and 5th source added zero delta, confirming
  the ceiling holds regardless of corroboration count once reached). A Cosmoserve "raises $6 million" Business
  Today piece read as fresh but Inc42's own earlier report dated the actual seed round to Nov. 5, three weeks
  stale; a classified USSF-380 Falcon 9 launch was still "Go for Launch" for Nov. 29 per Launch Library,
  i.e. not yet flown, so left undrafted rather than published as a scheduling note. A WSJ "Amazon's rival to
  Starlink is struggling" feature was left undrafted as a synthesis of already-published facts (the Vulcan
  failure, an Arianespace satellite-batch delay) rather than drafted as a new item with its own fact.
- 2026-11-26-G: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new, 1
  updated, 0 held"), 1366 items unchanged (update-only sweep). Confirmed via a direct `jq` read of the
  updated item's grown `sources` (5, up from 3) and `updates` arrays and unchanged `snr`/`snr_trace` (still 4,
  only the pre-existing `corroboration_2plus` modifier logged, the two new attaches producing zero-delta
  pushes as expected at the ceiling), the sweep log's `signals`/`discovery` blocks, and a `jq empty` parse
  check on all six touched data files (items, held, state, source_ledger, sources, candidates); held and
  registry-candidates were untouched (no held entries; the update carried no crossfeed-eligible fact). `bun
  run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~11h52m gap, unfiltered full source list (2026-11-26, third)

- 2026-11-26-H: A Telecompaper/aggregator-sourced "German armed forces plan satellite constellation" lead
  (Satcom BW 4) carried wildly inconsistent satellite counts (100/200/600) and budget figures (€8-10B/€15B/
  €35B) across secondary write-ups, because several conflated two distinct programs (SATCOMBw Stage 4
  secure comms vs. the separate SPOCK 2 reconnaissance constellation) and one cited a stale January 2026
  estimate from before Rheinmetall-OHB and Airbus merged into one consortium. Handelsblatt.com itself
  (German business daily, paywalled on other articles in the past) fetched cleanly for the specific,
  dated Nov. 24 piece and gave one internally consistent figure set (600 satellites, €15B incl. VAT/10-yr
  ops, three unnamed insiders, signature "within weeks," Bundestag Q1 2027, first launch NET 2030); worth
  going straight to the primary outlet's own most-recent, dated article rather than trusting aggregator
  summaries when a program's reported numbers disagree across sources.
- 2026-11-26-I: ITU's own press release (itu.int) fetched cleanly for a same-day PP-26 (Plenipotentiary
  Conference, Doha, Nov. 9-27) resolution, the first ITU PP-26 resolution dedicated to lunar spectrum;
  worth checking itu.int directly for other PP-26 outcomes before this year's conference closes Nov. 27.
- 2026-11-26-J: Bluesky stale-cache (2026-11-22-C/F) recurred for three different accounts this run
  (chenryspace, tmfassociates, sciguyspace all served months-old feeds) while the other seven bluesky
  fetches were current; confirms the stale-cache risk is per-fetch, not a fixed account list, and every
  bluesky result still needs its own newest-post-date sanity check against `lastSweep`.
- 2026-11-26-K: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 3 new, 1
  updated, 0 held"), 1369 items up from 1366. Confirmed via a direct grep read of all three new items'
  `snr`/`category`/`impact` fields (Rheinmetall/OHB/Airbus Bundeswehr: SNR 2, mainstream base minus
  `corroboration_none`; Thales Alenia SPV: SNR 2, trade base minus `corroboration_none`; ITU lunar
  spectrum: SNR 5, official_record ceiling) and the updated Tamaulipas debris item's grown
  `secondary_urls` (8, up from 5) with SNR correctly unchanged at 4 (no bump requested, Sheinbaum's
  airspace-talks request folded in as a copy-only enrichment). `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~8h20m gap, unfiltered full source list (2026-11-27)

- 2026-11-27-A: A ~95-candidate queue was almost entirely two sagas: the FCC's Nov. 25 Starmind grant
  drawing a second wave of astronomer/academic reaction (Common Dreams, Space Connect, AP "scientists
  skeptical," several Bluesky "judgement-bot" posts) and Musk/SpaceX's doubled kids-stock pledge
  (out of scope, standing personal-philanthropy precedent 2026-11-22-K/2026-11-26-C). Both the Starmind
  item and the Tamaulipas debris/Mexico-airspace-talks item had already absorbed this exact reaction wave
  via the prior sweep's updates; checking each item's own `updates[]` log before drafting caught both as
  zero-delta before spending a corroboration crawl on either.
- 2026-11-27-B: Rocket Lab's own GlobeNewswire mission-success release for "Night Owls Never Sleep"
  (Synspective's 14th StriX satellite, 101st Electron flight) carried a template date error, "September 27,
  2026," on every mirror checked (StockTitan, a lifestyle-site reprint, QuiverQuant's AI summary) despite
  being published and the mission itself occurring Nov. 26-27; Launch Library's own record (net
  2026-11-27T00:15Z, status "Payload Deployed") resolved the true date cleanly. Worth cross-checking a
  wire release's stated date against Launch Library/computed sources when a GlobeNewswire mirror's date
  looks implausible relative to its publish timestamp, rather than trusting the press text verbatim.
- 2026-11-27-C: rocketlabcorp.com and globenewswire.com both 403'd on every direct WebFetch attempt as
  usual; StockTitan and a lifestyle-magazine syndication site both cleanly reprinted the same GlobeNewswire
  release text and were usable as `wire_pr` leads (collapsed as a wire rewrite at finalize, no SNR cost).
- 2026-11-27-D: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on a 141-char tagline
  (one over the 140 limit) on the IN-SPACe item; trimming it merged cleanly on the second attempt ("merged
  2 new, 1 updated, 0 held"). Confirmed via a direct grep read of both new items' `snr`/`category`/
  `impact` fields (Rocket Lab/Synspective: SNR 4, `wire_pr` base, no corroboration bump since trade-tier
  corroboration doesn't lift a wire_pr base; IN-SPACe/SSLV: SNR 4, mainstream base plus
  `corroboration_2plus`) and the Isar Aerospace/Nova Scotia item's grown `sources` array, the sweep log's
  two unrelated persistence-bump `snr_movements` entries, and a `jq empty` parse check on all six touched
  data files (items, state, held, source_ledger, sources, candidates). `bun run build` was not attempted,
  per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~3h9m gap, unfiltered full source list (2026-11-27, second)

- 2026-11-27-E: A WebSearch for "Europe space agency contract announcement November 27 2026" synthesized a
  confident-looking claim that ESA's Council of Ministers "approved on November 27" a record budget and a
  new defense-related "European Resilience from Space" fund; a direct follow-up search surfaced the actual
  dates across several outlets (sciencebusiness.net, space.com) showing the Bremen Ministerial Council ran
  Nov. 26-27, **2025**, a full year stale. The search engine's synthesis silently dropped the year, the same
  shape as 2026-11-24-N's "search engine indexes an old article under a URL/headline that reads as current"
  trap, but this time with no article URL at all to check a byline against, just a confident prose summary;
  worth a second, date-focused search whenever a WebSearch synthesis states a big institutional-budget
  figure with no linked source attached, since there's nothing to directly fetch and verify otherwise.
- 2026-11-27-F: ESO's own domain (eso.org) press release failed `finalize-sweep`'s `official_record`
  anti-spoof allowlist (it only recognizes gov/court/procurement-register domains, not intergovernmental
  research-organization domains); reclassifying to `trade` cleared it. Worth remembering `official_record`
  is narrower than "authoritative institution's own site" and defaulting non-gov institutional press
  releases (ESO, and likely other IGOs) to `trade` rather than retrying `official_record`.
- 2026-11-27-G: A chain of low-tier blog pickups (basenor.com, world-today-news.com, both previously
  unseen in this file) reporting "$250M+ of Tesla Megapacks installed at Starbase" traced only to a Tesla
  investor's (Sawyer Merritt) X post referenced secondhand, not independently verified via the syndication
  endpoint or any outlet with its own reporting; left entirely undrafted per the standing
  never-draft-from-synthesis-of-an-unfetched-page rule, the same shape as the 2026-11-26-D SemiAnalysis
  case. basenor.com reads as a low-quality Tesla-accessories content-farm blog; treat it as unreliable by
  default rather than a new source worth classifying.
- 2026-11-27-H: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on the ESO official_record
  misclassification above; merged cleanly on the second attempt ("merged 1 new, 1 updated, 0 held"), 1372
  items up from 1371. Confirmed via a direct `jq` read of the new Nvidia/SpaceX-13F item's `snr`/`category`/
  `impact`/`kind` fields (SNR 5, official_record ceiling off the SEC EDGAR 13F-HR filing itself, dated on
  its actual Nov. 16 filing date per the predates-window chase rule) and the updated Starmind item's grown
  `sources` (6, up from 5) and `updates` (2, up from 1) arrays with SNR correctly unchanged at 4, plus a
  `jq empty` parse check on all six touched data files (items, held, state, source_ledger, sources,
  candidates); held and registry-candidates were untouched (no held entries; the new item's crossfeed
  facts list was empty with a note, since a 13F share count isn't a crossfeed-eligible organization field).

## Narrow re-check, ~11.5h gap, unfiltered full source list (2026-11-27, third)

- 2026-11-27-I: A pre-draft `grep -n "Zhuque-3"` (with the hyphen) against `items.json` missed the
  already-published `2026-11-20-landspace-zhuque3-engine-reuse-test` item entirely, because that item's own
  id and body text use the unhyphenated "Zhuque3"/"Zhuque-3 Y2" spelling inconsistently; drafted the LandSpace
  engine-requalification story (China In Space, SpaceNews) as a new item and got rejected at finalize on the
  same-event dedup check before fixing it into an `updates[]` attach with `bump: "corroboration_4plus"` (two
  new independently-written trade sources beyond the original two Chinese-mainstream sources). Worth grepping
  a company/program name both with and without hyphens (or just the bare product name, e.g. "Zhuque") before
  trusting a pre-draft dedup check cleared something as new.
- 2026-11-27-J: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on the Zhuque-3 dedup
  collision above; merged cleanly on the second attempt ("merged 2 new, 3 updated, 0 held"), 1374 items up
  from 1372. Confirmed via a direct read of both new items' `snr`/`category`/`impact` fields (MDA/Blue Canyon:
  SNR 5, first_party ceiling off mda.space, domain-matched to the registry's recorded website; Stoke
  Space/SLC-14: SNR 5, first_party ceiling off stokespace.com) and all three updated items' `snr`/`sources`
  fields (LandSpace: SNR 3 to 4 via the new `corroboration_4plus` bump; Aerospacelab: SNR unchanged at 4, 3
  sources up from 2; Axelspace GRUS-3: SNR unchanged at its first-party ceiling of 5, grown `secondary_urls`).
  `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~8.5h gap, unfiltered full source list (2026-11-28)

- 2026-11-28-A: An 86-candidate queue was almost entirely two already-handled sagas (the Nov. 25 FCC
  Starmind reaction wave and the Musk/SpaceX kids'-stock-pledge doubling, out of scope per the standing
  personal-philanthropy precedent) plus Black-Friday/retail-deal filler from Space.com and Futurism noise
  unrelated to space. The lone genuine new item was a routine Chinese Yaogan-50 04 recon-satellite launch,
  found via Launch Library and confirmed with Xinhua's own English piece (english.news.cn) plus China In
  Space's independent write-up, same sourcing pattern as the 50-02/50-03 precedents.
- 2026-11-28-B: Bluesky profile pages (`bsky.app/profile/<handle>`) still render as blank JS shells on
  plain WebFetch; the `https://public.api.bsky.app/xrpc/app.bsky.feed.getAuthorFeed?actor=<handle>&limit=10`
  endpoint worked cleanly for all 10 bluesky fetchable channels this run, continuing the standing
  workaround. Three of ten (chenryspace, tmfassociates, sciguyspace) again served months-old cached feeds
  (same stale-cache pattern as 2026-11-26-J), confirming it recurs on largely the same accounts run over
  run, not randomly; worth flagging those three specifically for a fresher cache or an alternate fetch path
  if it keeps happening. spacepolicyonline.com's plain page 403'd/bot-checked but its bluesky channel
  substituted cleanly; europeanspaceflight.substack.com/feed 403'd but the site itself and the author's own
  bluesky both worked, so coverage of that person was not lost.
- 2026-11-28-C: European Spaceflight's own top headline, "Hundreds of ArianeGroup Workers Strike in Bremen"
  (a 24-hour IG Metall action, nearly the whole Bremen Ariane-6-upper-stage workforce), was left undrafted
  once ArianeGroup's own statement (also on the same outlet, in a same-day follow-up) confirmed the strike
  did not affect the Ariane 6 delivery schedule: a labor action with an explicit no-commercial-impact
  outcome reads as below the inclusion bar even though the employer and vehicle are both tracked.
- 2026-11-28-D: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 1 new, 0
  updated, 0 held"), 1375 items up from 1374. Confirmed via a direct `jq` read of the new Yaogan-50 04
  item's `snr`/`snr_trace`/`category`/`impact` fields (SNR 4, mainstream base off Xinhua plus
  `corroboration_2plus` from China In Space) and a `jq empty` parse check on all six touched data files
  (items, held, state, source_ledger, sources, candidates); held and registry-candidates were untouched (no
  held entries; the item's crossfeed facts list was empty with a note, since a military recon launch states
  no organization-level fact for CASC). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md
  procedure update.

## Narrow re-check, ~3.5h gap, unfiltered full source list (2026-11-28, second)

- 2026-11-28-E: A near-total-junk 32-candidate queue (fabricated/bot-shaped Bluesky outrage over the Nov.
  25 FCC Starmind grant, the already-fully-covered Mexico/Sheinbaum airspace-talks escalation, unflown
  USSF-380/Cygnus NG-25 previews) yielded one genuine new item found via the queue's own Google News:
  launch entry: Bloomberg reported (via a Briefs republish, Bloomberg itself unfetchable) that SpaceX is
  exploring acquiring Anterix's and NextNav's 900 MHz spectrum for its direct-to-device push; every other
  mirror found (oninvest, Yahoo Finance, webull, tipranks) explicitly credited Bloomberg as the source, so
  a genuine quoted-phrase corroboration search still landed `crawl: "found_none"` despite real stock-market
  reaction, an honest SNR 2. Separately, Rocket Lab's own 101st-Electron release plus Space.com/
  spaceanddefense.io write-ups confirmed the mission was also the vehicle's 22nd launch of 2026, a new
  annual record beating 2025's 21; folded into the existing same-day item as a no-bump copy enrichment
  (already at its wire_pr ceiling of 4).
- 2026-11-28-F: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on an updated item's
  patched `explainer.tagline` at 158 chars (the original item's own tagline was well under the limit, but
  folding the "annual record" phrase into it pushed it over); trimming it merged cleanly on the second
  attempt ("merged 1 new, 1 updated, 0 held"), 1376 items up from 1375. Confirmed via a direct read of the
  new Anterix/NextNav item's `snr`/`snr_trace`/`category`/`impact` fields and the Rocket Lab item's patched
  `explainer` fields, plus a `jq empty`-equivalent grep sanity check on the touched data files (items,
  state, source_ledger, sources, candidates). `bun run build` was not attempted, per the 2026-09-09

## Narrow re-check, ~3.5h gap, unfiltered full source list (2026-11-28, third)

- 2026-11-28-G: Several Indian outlets (Inshorts, The Hindu, NewsBytes, thereader.ai) reported ISRO's
  Human Space Flight Centre "Mission ANTARIKSH" analog-training-facility industry invitation as a fresh
  November 26 Expression of Interest; the actual document, found via ISRO's own `eproc.isro.gov.in`
  portal (tender no. HSFC/Group-A/HS202600021801, a readable PDF once WebFetch's "compressed/encoded"
  response was re-read via the Read-tool-on-local-copy workaround), is dated 05-10-2026 with a bid
  submission due date of 04-11-2026, already three weeks past by this run. Left undrafted as
  stale/misdated rather than trust a cluster of secondary outlets' "EoI" framing over the primary
  document's own dates; worth the reminder that a government e-procurement portal is the fastest way to
  settle a "fresh government invitation" story's real age when several news write-ups agree on a date
  that conflicts with the primary record.
- 2026-11-28-H: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new, 0
  updated, 0 held"), 1376 items unchanged (zero-new-item sweep). Confirmed via a direct `jq` read of
  `state.json`'s new sweep-log entry (summary, signals 14-channel/0 X handles, discovery 8-query matrix)
  and a `jq empty`-equivalent check on all four touched data files (candidates, source_ledger, sources,
  state); items and held were untouched. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md
  procedure update.

## Narrow re-check, ~1h20m gap, unfiltered full source list (2026-11-28, fourth)

- 2026-11-28-I: A near-total-junk ~23-candidate queue (SpaceX/Tesla-merger stock chatter, unflown
  USSF-380/Cygnus NG-25/Kinetica-1 launch previews, the already-published FCC Starmind/Aerospacelab-
  factory/Anterix-spectrum stories) still yielded two genuine finds, both analyst/credit-market pieces
  on SpaceX: record CDS spreads (24/7 Wall St. lead, a TIKR piece independently sourcing JPMorgan data
  via an investor's X post as `corroboration_2plus` despite citing different basis-point figures than
  the lead, a legitimate metric-mismatch-is-annotated case) and Gary Black's Tesla-merger dilution
  warning. A Benzinga piece on Black's warning 403'd at its own domain but was readable in full via a
  Longbridge syndication mirror that explicitly attributed it to Benzinga by byline; led the item on
  that mirror URL, classed `trade`/"Benzinga (via Longbridge)", same republication-attribution pattern
  as the 2026-11-01-G Yahoo/Benzinga case. Black's own X post was dated Nov. 24, three days before the
  Nov. 28 24/7 Wall St. pickup that actually surfaced it in the queue; dated the item on the original
  Nov. 24 statement per the predates-window chase convention rather than today's pickup date. A thin
  Musk X remark ("Google is interested in additional SpaceX capacity," no figure or timeline beyond the
  already-published $920M/month deal) was left undrafted per the standing thin-Musk-tweet-restating-
  known-facts precedent, as was a one-day-later PhoneArena rewrite of the already-published Nov. 27
  Anterix/NextNav spectrum item (same URL slug shape, unconfirmable since the page 403'd and the
  `r.jina.ai` proxy hit a Cloudflare block, so left unattached rather than assume it added anything).
- 2026-11-28-J: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 2 new, 0
  updated, 0 held"), 1378 items up from 1376. Confirmed via a direct read of both new items' `snr`/
  `snr_trace`/`category`/`impact`/`kind` fields (both SNR 4: trade base 3 plus `corroboration_2plus`)
  and the sweep log's `signals`/`discovery` blocks (15-channel signals pass, 5 X handles, 8-query
  discovery matrix). A direct check confirmed all five touched data files (items, state, source_ledger,
  sources, candidates) parsed and matched expectations; held and registry-candidates were untouched (no
  held entries; both items' crossfeed facts lists were empty with a note, since a CDS spread and a
  merger-dilution scenario are neither one a registry-eligible organization fact). `bun run build` was
  not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~6.5h gap, unfiltered full source list (2026-11-29)

- 2026-11-29-A: A WaPo "Iran used Elon Musk's Starlink in attacks on U.S. forces" story (a dozen mirrors
  in the queue: CNBC, TechCrunch, Times of Israel, Jerusalem Post, Newser) traced to a classified US
  military assessment and leaked internal SpaceX reaction (Musk "enraged," tightened reseller oversight),
  not any on-record SpaceX or government statement; left entirely out of scope under the standing
  conflict-analysis/battlefield-OSINT exclusion, same shape as the same-day Jerusalem Post "Ukraine used
  Israeli tech amid Starlink speed limit" piece (also WSJ-sourced to Ukrainian military personnel, also
  left out). The exclusion applies even when the operator (SpaceX) is the one reportedly reacting, since
  the reaction itself was reported secondhand, not stated by SpaceX on the record.
- 2026-11-29-B: A different investor's 13F on the same company can still dedup-collide on the gate's
  coarse same-company+category+7-day heuristic: drafting Millennium Management's Q3 13F SpaceX stake cut
  (filed Nov. 16, same filing date as the already-published Nvidia 13F item) got flagged against FOUR
  unrelated existing financial items (two analyst price-target commentaries, one analyst-forecast
  commentary, and the Nvidia 13F) purely on shared company + category + date proximity; all four needed
  `dedup_distinct` attestations before the gate would accept it as a genuinely new event. Worth
  remembering that any new SpaceX-financial item within a week of an existing one should pre-emptively
  carry `dedup_distinct` reasons rather than assuming the dedup check will only fire on true duplicates.
- 2026-11-29-C: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the four dedup
  collisions above); merged cleanly on the second attempt ("merged 1 new, 0 updated, 0 held"), 1379 items
  up from 1378. Confirmed via a direct read of the new item's `snr`/`category`/`impact` fields (SNR 5,
  official_record ceiling off the SEC EDGAR filing index page itself, trade plus informal corroboration
  adding no further lift at the ceiling) and a `jq empty` parse check on all six touched data files
  (items, held, state, source_ledger, sources, candidates); held and registry-candidates were untouched
  (no held entries; the item's crossfeed facts list was empty with a note, since a 13F share count isn't
  a crossfeed-eligible organization field). `bun run build` was not attempted, per the 2026-09-09
  CLAUDE.md procedure update.

## Narrow re-check, ~5h gap, unfiltered full source list (2026-11-29, second)

- 2026-11-29-D: Launch Library's auto-translated "AIRSAT-12 & 13" payload name for a same-day Long March
  6C launch did not match any Chinese coverage; the actual satellites were reported as "中科卫星12星、13星"
  (Zhongke-12/13), X-band SAR satellites built by GalaxySpace (银河航天), bringing its cumulative SAR fleet
  to 20 per Beijing News (via Sina) and Caiwen, confirmed independently by China News Service's generic
  launch-success wire and the LL2 record itself. Worth remembering LL2's English payload names for Chinese
  commercial smallsat rideshares are sometimes a rough transliteration (空天 Kongtian/"air-space" → AIRSAT)
  rather than the name any Chinese outlet actually uses; searching the LL2 name alone misses the story,
  searching the Chinese designator plus "SAR"/"卫星" finds it.
- 2026-11-29-E: The same rocket also carried two "天基云技术验证01星、02星" (Tianjicloud Technology
  Verification 01/02) satellites; every Chinese wire rewrite of the launch (chinanews, thepaper, jiemian,
  sina) named them but none described their purpose, builder, or operator, despite a surface-level
  naming resemblance to China's "星云星座计划" (Xingyun/space-cloud constellation plan, unveiled Nov. 9) and
  a Beijing space-data-center push covered the same week; no source actually ties the two together, so
  they went undrafted beyond a bare mention rather than assume the connection. Worth re-checking if a
  later source ever states what these two satellites are for.
- 2026-11-29-F: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (`draft.coverage: "eo" is
  not a known category`; coverage must be drawn from the category enum, not from tags) and merged cleanly
  on the second attempt ("merged 1 new, 0 updated, 0 held"), 1380 items up from 1379. Confirmed via a
  direct read of the new item's `snr`/`snr_trace`/`category`/`impact`/`tags` fields (SNR 4, mainstream
  base 3 off Beijing News via Sina, `corroboration_2plus` from 4 distinct sources, no title-collapse
  triggered despite all four covering one launch) and a `jq empty` parse check on all six touched data
  files (items, held, state, source_ledger, sources, candidates); held and registry-candidates were
  untouched (no held entries; the item's crossfeed facts list was empty with a note, since neither
  GalaxySpace nor the Chinese Academy of Sciences has a registry profile). Signals pass covered 15
  fetchable channels (one site 403'd, its bluesky substituted) and 6 X-handle searches, all already-known
  content; discovery pass ran the full 8-query matrix, every candidate already published. `bun run build`
  was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## ~10.5h gap, unfiltered full source list (2026-11-29, third)

- 2026-11-29-G: The harvested queue (96 candidates) was almost entirely one WaPo "Iran used Starlink"
  syndication cluster (a dozen outlets) plus the already-published FCC Starmind authorization being
  re-rewritten by a second wave of outlets and several Dan Ives/analyst SpaceX-AI-hyperscaler prediction
  pieces; none of it was new. The only queue-sourced item was an ISRO press release (isro.gov.in itself,
  first-party, found via the Google News non-US-space feed) on a 200-second LME-1100 gas generator test:
  worth noting the gate's coarse same-company+category+7-day dedup heuristic flagged it against TWO
  unrelated existing ISRO engine-test items (a GSLV-F19 cryogenic flight-acceptance test, a PSLV
  third-stage solid-motor ground test) purely on shared actor/category/date proximity; both needed
  `dedup_distinct` attestations before the gate accepted it as a genuinely new engine program.
- 2026-11-29-H: Bluesky profile pages (bsky.app/profile/...) return an empty JS shell via WebFetch, same
  as the 2026-11-28 note; the public API endpoint
  (`https://public.api.bsky.app/xrpc/app.bsky.feed.getAuthorFeed?actor=<handle>&limit=10`) reliably
  returns the actual posts with text and createdAt and is the correct mechanism for every bsky-fetchable
  signals channel, not just a fallback for one failed site.
  signals.json entries resolve XRPC `actor` best by `.bsky.social`
  handle, e.g. `jfoust.bsky.social`, not a display name.
- 2026-11-29-I: Two further candidates surfaced only through the signals pass, both from Andrew
  Parsonson's European Spaceflight (a whitelisted signals channel, floored as `whitelist`/`observer`
  since he was reporting on ArianeGroup and HyImpulse as a third party): a 650-worker, 24-hour IG
  Metall strike at ArianeGroup's Bremen Ariane-6-upper-stage plant (Nov. 24, company says no delivery
  impact, scored `noise` since the strike's own reporting says it didn't move anything), and HyImpulse's
  first hot-fire test of its HyPLOX-90 motor with thrust vector control installed (tested Nov. 16,
  announced Nov. 27, scored `notable` as a late-stage qualification milestone toward SL1's 2027 debut).
  A discovery-pass search for "FCC spectrum satellite license decision" also surfaced a real,
  non-duplicate item (an FCC NPRM on satellite market-access reciprocity, announced Nov. 24, vote set for
  Dec. 17) that the harvested queue never carried at all; its own `docs.fcc.gov` PDF attachment links
  returned two different WRONG documents (an April 2026 agenda, then a December 2025 agenda) via WebFetch
  despite search results citing them as the right URL, so the item was sourced to trade coverage
  (Orbital Wire, Space Law Journal, Benton Institute, Starpath Global) instead; worth remembering that a
  docs.fcc.gov attachment URL surfaced by search is not reliably the document the search snippet
  describes, and should be spot-checked against its own dateline before treating it as first-party.
- 2026-11-29-J: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the two ISRO dedup
  collisions above); merged cleanly on the second attempt ("merged 4 new, 0 updated, 0 held"), 1384 items
  up from 1380. A direct check confirmed all six touched data files (items, held, state, source_ledger,
  sources, candidates) parsed; held and registry-candidates were untouched (no held entries; all four
  items' crossfeed facts lists were empty with notes, since none of ISRO's test-subsystem fact,
  ArianeGroup's site-level strike headcount, the cross-cutting FCC NPRM, or unprofiled HyImpulse touch a
  registry-eligible organization field). Signals pass covered 12 of 17 fetchable channels (rotating the
  rest) and 5 X-handle searches; discovery pass ran the full 8-query matrix. `bun run build` was not
  attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~1h12m gap, unfiltered full source list (2026-11-29, fourth)

- 2026-11-29-K: An X-handle search for Sandra Erwin during the signals pass surfaced an unrelated
  SpaceNews search hit, "Ford Takes Stake in Revolution Space" (Nov. 23), a legacy automaker with no
  current space business taking an undisclosed minority stake in spacecraft maker Revolution Space; the
  queue never carried it and it predates this narrow window by six days, but it is squarely on scope and
  notable, so it was chased back to its own Nov. 23 announcement date per the predates-window rule rather
  than dropped as stale. `finalize-sweep` rejects `first_party` for a company with no registry entry even
  when its own domain (fromtheroad.ford.com) carries the full release verbatim: the anti-spoof check can
  only verify a domain against a registered entity, so an unprofiled actor's own press page cannot pass as
  `first_party` no matter how legitimate; leading with the Business Wire copy on Yahoo Finance as `wire_pr`
  (base tier 4) and reclassifying Ford's own page to `trade` for corroboration cleared it (and
  correctly wire-rewrite-collapsed against the Business Wire lead at finalize). Worth remembering this is
  a distinct failure mode from the ESO case (2026-11-27-F, an org whose own domain just isn't in the
  `official_record` allowlist): here the actor itself (Ford) has no registry profile at all, so
  `first_party` is categorically unavailable regardless of which exact page or subdomain is cited.
- 2026-11-29-L: The same-day Cygnus NG-25/CRS-25 ISS cargo launch (Falcon 9 from Cape Canaveral, booster
  landed at LZ-40, Cygnus XL "Jim Lovell") dominated the queue as a dozen near-identical mirrors; NASA's
  own blog post had the complete facts (cargo mass, docking time, Canadarm2 capture crew) and served as a
  clean first-party lead. The gate's coarse same-company+category+7-day dedup heuristic flagged it against
  TWO unrelated existing SpaceX/launch-category items (the Nov. 22 NROL-136 Vandenberg turnaround-record
  item, the Nov. 24 Amazon/Falcon-9-after-Vulcan-failure item) purely on shared company and date proximity;
  both needed `dedup_distinct` attestations before the gate accepted it as a genuinely new, distinct launch
  event, the same pattern as the 2026-11-29-B/G SpaceX-financial and ISRO-engine-test collisions.
- 2026-11-29-M: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the two dedup collisions
  above, plus the Ford `first_party` misclassification); merged cleanly on the second attempt ("merged 2
  new, 0 updated, 0 held"), 1386 items up from 1384. Confirmed via a direct `jq` read of both new items'
  `snr`/`snr_trace`/`category`/`impact` fields (Cygnus NG-25: SNR 5, first_party ceiling off nasa.gov;
  Ford/Revolution Space: SNR 4, wire_pr base off the Business Wire/Yahoo Finance copy, no further lift at
  the wire_pr ceiling despite three corroboration sources) and the sweep log's wire-rewrite collapse entry
  (Ford's own page correctly collapsed against the Business Wire lead), plus a `jq empty` parse check on
  all six touched data files (items, held, state, source_ledger, sources, candidates); held and
  registry-candidates were untouched (no held entries; neither item's companies, Ford, Revolution Space,
  Northrop Grumman, SpaceX, nor NASA, had a registry profile with a like-for-like crossfeed metric).
  Signals pass covered 15 of 17 fetchable channels (rotating out the two duplicate-person URLs) and 4
  X-handle searches; discovery pass ran the 8-query matrix plus 2 free-slot queries. `bun run build` was
  not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~7.5h gap, unfiltered full source list (2026-11-30)

- 2026-11-30-A: SpaceX's on-record, on-the-X denial of a Washington Post report that Iran used Starlink
  against US forces ("patently false," demanding a retraction) cleared the conflict-analysis/
  battlefield-OSINT exclusion that left the SAME underlying WaPo scoop and "leaked internal SpaceX
  reaction" out of scope just one sweep earlier (2026-11-29-A): once the operator's reaction is itself
  on the record (quoted directly by CNBC, CBS, TechCrunch) rather than reported secondhand, and a
  government official (Trump: "it's possible") and a House Intel Committee chair (Himes, pressing SpaceX
  and renewing a funding-threat letter) are also on the record, the CLAUDE.md geopolitical carve-out
  applies. Kept the item narrowly on the dispute/statements (SpaceX's denial, Trump's comment, Himes'
  pressure) and did NOT restate the specific battlefield operational detail TechCrunch's fuller piece
  carried (a named March 1 drone strike, a Kuwait base, a six-service-member death toll, SpaceX's alleged
  internal reseller-policy tightening): that detail is still an unattributed-to-the-operator operational-
  use claim and stays out even when the surrounding dispute is in scope. Worth the general principle: an
  operator's on-record denial of an operational-use claim can itself be the in-scope event without the
  underlying claim's operational specifics coming along for the ride.
- 2026-11-30-B: A Chinese Long March 6C launch's second payload pair (Tianjicloud Technology
  Verification-01/02, already published two sweeps earlier as "not described further in any source" per
  2026-11-29-E) had its purpose resolved by two follow-up outlets neither in the original draft's search:
  a Futunn mirror of a Chinese financial-news wire (科创板日报, empty on direct WebFetch, readable via the
  `r.jina.ai` proxy) named China Academy of Space Technology as the developer and tied the satellites to
  a "space-based cloud" / "Tianshu Tiansuan" space-computing-power verification program; a second,
  independently-bylined Indian tech-news outlet (The420, citing Xinhua/CCTV) corroborated the same
  framing with different wording. Worth re-running a dedicated search for a story's own previously-flagged
  open question ("what is X for") a sweep or two later rather than assuming the gap is permanent.
- 2026-11-30-C: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 3 new, 2
  updated, 0 held"), 1389 items up from 1386. Confirmed via a direct `jq` read of all three new items'
  `snr`/`category`/`impact` fields (SpaceX/Iran denial: SNR 4, mainstream base plus
  `corroboration_4plus`, geopolitical/notable; Astrobase $75M Series A: SNR 2, trade base minus
  `corroboration_none`, financial/notable; Air New Zealand/Starlink: SNR 4, `wire_pr` base plus
  mainstream corroboration, partnership/noise) and both updated items' grown `sources`/`updates` arrays
  (Tesla/SpaceX merger: 15 sources up from 14, 8 updates up from 7; GalaxySpace/Tianjicloud: 6 sources up
  from 4, 1 update), the sweep log's two unrelated persistence-bump `snr_movements` entries, and a direct
  parse check on all six touched data files (items, state, source_ledger, sources, candidates, held, the
  last unchanged). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~4h gap, unfiltered full source list (2026-11-30, second)

- 2026-11-30-D: The entire 64-entry harvested queue (dominated by SpaceX/Tesla merger wire rewrites,
  SpaceX/Iran Starlink dispute follow-ups, and Starmind FCC-approval reaction posts) was already fully
  captured by existing items; nothing in it needed a new item or even an update attach, since the
  merger and Iran items already carried every fact the new wire pickups repeated. The only genuinely new
  candidate came from a discovery-pass search on the queue's own top story (SpaceX's USSF-380 launch
  mentioned only in passing by Bluesky launch-watchers): Falcon 9 booster B1082 flew its 27th mission,
  extending its own fleet-leading reuse record (set at 26 flights on 2026-10-27) for a classified Space
  Force Space Data Network payload from Vandenberg. Two independent trade/mainstream sources
  (Spaceflight Now, KEYT) both stated the exact flight count independently, a clean corroboration.
- 2026-11-30-E: A discovery-pass hit, "EOS-X Space raises $120M" (Nov. 6, Madrid, $1.2B valuation), is a
  scope trap worth remembering: EOS-X is a stratospheric-balloon near-space tourism company (a
  Space-Perspective-style capsule, not an orbital vehicle), so its funding round is a suborbital-tourism
  routine event, explicitly out of scope per CLAUDE.md (suborbital tourism qualifies only for first
  flights and incidents). A big dollar figure and a space-sounding name are not enough; check what the
  company actually flies before drafting a funding item.
- 2026-11-30-F: The gate's coarse same-company+category+7-day dedup heuristic flagged the USSF-380 item
  against TWO unrelated existing SpaceX/launch items in one pass (the Nov. 29 Cygnus NG-25/CRS-25 cargo
  launch, and the Nov. 24 Amazon/Falcon-9-after-Vulcan-failure item): both needed `dedup_distinct`
  attestations before the gate accepted it, the same pattern now seen on 2026-11-29-B/G/L. Worth no
  longer being surprised by this: any SpaceX launch item drafted within 7 days of another SpaceX
  launch-category item should carry `dedup_distinct` preemptively rather than iterating on rejections.
- 2026-11-30-G: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (missing the Amazon/
  Vulcan-failure dedup collision above); merged cleanly on the second attempt ("merged 1 new, 0 updated,
  0 held"), 1390 items up from 1389. Confirmed via a direct `jq` read of the new item's `snr`/
  `snr_trace`/`category`/`impact`/`tags` fields (SNR 4, trade base off Spaceflight Now,
  `corroboration_2plus` from KEYT) and a `jq empty` parse check on all six touched data files (items,
  state, source_ledger, sources, candidates, held); held and registry-candidates were untouched (no held
  entries; the item's crossfeed facts list was empty with a note, since a per-booster reuse count isn't a
  tracked registry field). Signals pass covered 14 of 17 fetchable channels (one substack 403'd,
  substituted with the same person's main site) and 4 X-handle searches; discovery pass ran a 10-query
  matrix. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~10h gap, unfiltered full source list (2026-11-30, third)

- 2026-11-30-H: A still-open science-category gap: NASA's own mission blog (science.nasa.gov) disclosed
  Nov. 18 that Voyager 1 stopped sending science/engineering data after Nov. 14 (onboard-computer issue,
  carrier signal only, diagnosis possibly weeks out), overshadowing the probe's Nov. 18 one-light-day
  milestone; no prior sweep had drafted it despite it recirculating in Jeff Foust's bluesky feed on Nov.
  30. Dated it on the actual Nov. 14 onset per the predates-window chase convention, led on NASA's own
  blog (first_party), and used a `r.jina.ai`-proxied Quartz piece (which itself cites CNN/Reuters, not
  just NASA) for genuine mainstream corroboration with a quote NASA's post didn't carry. Tripped the
  standing same-company+category+7-day dedup heuristic against the unrelated Nov. 9 ESCAPADE Earth-flyby
  item purely on shared company NASA + category science; one `dedup_distinct` entry cleared it.
- 2026-11-30-I: Payload's "Exclusive: ORBITInsure and Sector88..." space-insurance black-box story had
  several apparent mirrors (Matrix News, orbital-wire.com) in a corroboration search, but orbital-wire.com's
  own page explicitly credits Payload by name and date in a "Sources" footer; treated as one source
  (`crawl: "found_none"`), the same outlet-explicitly-credits-another-outlet non-independence check as
  2026-11-03-G, now seen on an exclusive product scoop rather than a wire/analysis piece.
- 2026-11-30-J: Three bluesky signals channels (chenryspace, tmfassociates, sciguyspace) again served
  months-stale cached feeds via the `public.api.bsky.app` endpoint, continuing the exact pattern flagged on
  2026-11-26-J/2026-11-28-B/2026-11-29-H; it is reliably the same three accounts every run now, worth a
  standing note rather than re-discovering it each sweep.
- 2026-11-30-K: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the ESCAPADE dedup
  collision above); merged cleanly on the second attempt ("merged 5 new, 0 updated, 0 held"), 1395 items
  up from 1390. Confirmed via a direct `jq` read of all five new items' `snr`/`category`/`impact` fields
  (Isar Spectrum Super Heavy: SNR 5, first_party ceiling off isaraerospace.com; Kepler $430M Series D: SNR
  4, trade base plus mainstream pickup, financial/major off the largest-round-to-date stated-value test;
  ORBITInsure/Sector88: SNR 2, trade base minus `corroboration_none`; OSC SCC application form: SNR 5,
  official_record ceiling; Voyager 1 data outage: SNR 5, first_party ceiling off nasa.gov) and a `jq empty`
  parse check on all seven touched data files (items, state, held, source_ledger, sources, candidates,
  registry-candidates); held and registry-candidates were untouched (no held entries; none of the five
  items' companies had a registry profile with a like-for-like crossfeed metric). `bun run build` was not
  attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~11.8h gap, unfiltered full source list (2026-12-01)

- 2026-12-01-A: A mostly-junk ~60-candidate queue (Starship/Vulcan rehash, SpaceX/Iran-Starlink and
  SpaceX/Tesla-merger stock chatter, Cyber Monday telescope-deal filler, several dead-end bluesky bot
  posts) still yielded two genuine finds chased past their headline: a bluesky "US Space Force MEO
  Satellite Launch Delayed to 2027" repost led to a Nov. 17 GAO report (via DefenseScoop, the actual
  original) on parts shortages pushing Boeing/Millennium Space Systems' first Epoch 1 missile-warning
  satellites from FY2026 to FY2027/May 2027, a genuine predates-window gap no prior sweep had drafted;
  and a bluesky "Airborne, ICEYE Netherlands Sign MOU" repost led to Airborne's own Nov. 19 release on
  scaling Dutch composite satellite-structure production for ICEYE's constellation. Both companies
  (Boeing, Airborne) had zero other same-week items, so neither needed a `dedup_distinct` entry despite
  the standing company+category heuristic.
- 2026-12-01-B: The 8-query discovery matrix's financial-round query directly surfaced a genuinely new,
  same-day funding announcement (Satelyx, UK in-orbit-demonstration-as-a-service, Headline Asia-led,
  undisclosed amount): Satelyx's own `satelyx.com/news/...` press release and a SiliconANGLE write-up
  gave clean `corroboration_2plus` at the standing no-registry-host `trade` tier (no registry entity
  exists for Satelyx, so its own domain could not pass `first_party` regardless of how clearly it's the
  company's own announcement). Every other matrix hit (Exploration Company's "new" $450M Series C via
  Vestbee, an ITU-lunar-spectrum Via Satellite follow-up, Kepler's $430M round, Isar's Spectrum Super
  Heavy) traced to stories already published in the immediately preceding same-day sweeps once checked
  against `items.json`; the Exploration Company one was a genuine stale-recirculation trap, a Vestbee
  repost misdating the already-published July 26 $450M Series C close to "September 9."
  mlq.ai (an unfamiliar aggregator domain, no prior classification precedent in this file) 403'd on
  direct WebFetch but fetched cleanly via the `r.jina.ai/<url>` proxy with detailed, internally
  consistent facts (exact UTC time, named chief/deputy designers with attributed quotes, a 122-satellite
  cumulative count matching Andrew Jones's china-in-space.com background piece and NASASpaceflight's
  independently-fetched preview's "17th flight" count); treated as `trade` on the strength of that
  cross-source consistency rather than discarded as an unknown domain.
- 2026-12-01-C: CAS Space's Kinetica-1 flew its first-ever sea launch (Dec. 1, 01:49 UTC, Tiangang-series
  LEO-PNT navigation-augmentation satellites for Huoyan/MinoSpace), surfaced by the queue's own Launch
  Library entry and a directly-fetched NASASpaceflight preview naming the same "17th flight" count;
  china-in-space.com (Andrew Jones) supplied the "first sea launch" framing and named-designator quotes
  that neither the preview nor Launch Library carried. Sources genuinely disagreed on the launch's exact
  location (Global Times per a secondary summary said waters off Guangdong; Launch Library's own pad
  data pointed to the Shandong-based Dongfang Hangtiangang vessel); left the specific province out of the
  copy entirely rather than pick a side, since no directly-fetched source resolved the conflict.
- 2026-12-01-D: Re-confirmed the three-stale-bluesky-account pattern (chenryspace/Caleb Henry,
  tmfassociates/Tim Farrar, sciguyspace/Eric Berger all served cached feeds many months old via
  `getAuthorFeed`, consistent with 2026-11-26-J/2026-11-28-B/2026-11-29-H/2026-11-30-J) a fifth
  consecutive run; the other 7 bluesky and 5 site/substack fetchable legs (minus the 2 harvester-duplicate
  domains, spacepolicyonline.com and europeanspaceflight.com bare sites) all returned content, all already
  published. A discovery-pass ISRO query surfaced a genuine, independently-sourced enrichment instead: an
  IANS wire figure (Rs 860 crore) for the existing Nov. 24 HAL-L&T PSLV-N1 item's contract value, the
  first time any outlet had stated a number for that deal (2026-11-24-O had explicitly left the same
  figure out for lacking a direct-fetch confirmation); India New England News's own IANS credit line
  confirmed it as a distinct wire source from the item's existing Tribune/India Strategic leads.
- 2026-12-01-E: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 4 new, 2
  updated, 0 held"), 1399 items up from 1395. Confirmed via a direct `jq` read of all four new items'
  `snr`/`category`/`impact` fields (Satelyx, Airborne/ICEYE, Boeing/Epoch1, CAS Space/Kinetica-1: all SNR
  4, trade base plus `corroboration_2plus`) and both updated items' grown `sources`/`updates` arrays
  (ISRO/HAL-L&T: 3 sources, 1 update; FCC Starmind: 7 sources, 3 updates, SNR correctly unchanged at its
  non-first-party ceiling of 4), plus a `jq empty` parse check on all seven touched data files (items,
  held, state, source_ledger, sources, candidates, registry-candidates); held and registry-candidates
  were untouched (no held entries; none of the four new items' companies had a registry profile with a
  like-for-like crossfeed metric). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md
  procedure update.

## Narrow re-check, ~11.8h gap, unfiltered full source list (2026-12-01, second)

- 2026-12-01-F: A GTC Washington DC news day produced NVIDIA's own first-party-shaped "Kyber Galaxy"
  space-computing launch (in partnership with SpaceX): the same no-registry-entity-means-no-first_party
  rule from the 2026-11-29-K Ford case applies to NVIDIA too (no `organizations/nvidia.json`), so the
  item led on the GlobeNewswire wire copy (via a Manila Times mirror, `wire_pr` tier 4) with
  `nvidianews.nvidia.com` itself reclassified `trade` for corroboration; finalize correctly wire-rewrite
  collapsed the NVIDIA Newsroom URL against the GlobeNewswire lead since both carry the identical
  headline. Separately, two Bloomberg-sourced Nov. 30 scoops picked up by this run's queue (SpaceX/Bloom
  Energy's 4.3GW/$24B Starbase data-center permit, and SpaceX+Firefly's elimination from Golden Dome's
  first interceptor-prototype milestone) both had a dozen+ mirrors that EVERY ONE explicitly credited
  Bloomberg as the original reporter, the same non-independence pattern as 2026-11-28-E/2026-11-30-I;
  both correctly scored `crawl: "found_none"` despite the mirror count.
- 2026-12-01-G: Three Payload exclusives (K2 Space's Vanguard Mars 2028 reveal, General Galactic's Ark
  first-flight test, Lockheed Martin Ventures/In-Q-Tel's Proteus Space investment) each had a dozen
  "pickups" that were all syndication mirrors or wire re-reports explicitly crediting Payload/SpaceNews;
  none added independent confirmation, so all three correctly scored `crawl: "found_none"` at their
  trade-tier base despite the apparent mirror count. The exception: Verra Space's $3M pre-seed (also a
  Payload exclusive) got genuine independent corroboration from UCL Ventures' own portfolio-news page,
  one of the round's participating investors, which named additional co-investors (Tiny VC, La Ventura,
  OPRTRS Club) the Payload piece didn't list; worth remembering a participating investor's own site is a
  legitimate, independent corroboration leg for small funding rounds that otherwise look single-sourced.
- 2026-12-01-H: Rotated the signals-pass fetchable-channel budget down to 10 of 17 by skipping the three
  Bluesky accounts (Caleb Henry, Tim Farrar, Eric Berger) that have now served months-stale cached feeds
  via `getAuthorFeed` for 6 consecutive sweeps (2026-11-26-J through 2026-11-30-J); treating that as an
  established dead-weight pattern rather than re-fetching them every run freed budget for a genuine find
  (Marco Langbroek's real-time Bluesky tracking of a Zhuque-2E rocket-stage uncontrolled reentry, which
  Belgium's Belspo had warned could hit its territory; it actually came down near the Russia-China
  border, floored `whitelist`/`observer` and drafted as a `noise`-impact incident since no harm resulted).
- 2026-12-01-I: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (one tagline at 146
  chars over the 140 limit); merged cleanly on the second attempt ("merged 10 new, 3 updated, 0 held"),
  1409 items up from 1399. Confirmed via a direct `jq` read of all ten new items' `snr`/`category`/
  `impact` fields and the three updated items' appended `updates` entries (Poland Starlink-arson
  extradition, Stoke Space's SEC-grown round size, Iran's on-record "lawful spoils" statement), the sweep
  log's wire-rewrite collapse entry, and a `jq empty`-equivalent parse check on all five touched data
  files (items, state, source_ledger, sources, candidates); held and registry-candidates were untouched
  (no held entries; none of the ten new items' companies had a registry profile with a like-for-like
  crossfeed metric). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~10h gap, unfiltered full source list (2026-12-02)

- 2026-12-02-A: A near-total-junk ~114-candidate queue (SpaceX/Tesla-merger stock chatter, dozens of
  analyst reaction pieces to the already-published Nov. 25 FCC Starmind authorization and the Dec. 1
  NVIDIA Kyber Galaxy reveal) still yielded three genuine finds, none of them from the obvious queue
  entries: a Chinese launch startup's seed round (Space Origin/BlueStar-1, found via one of the
  non-US-space Google News hits), Starlink's own largest-disclosed controlled-deorbit action (~1,000
  satellites, found via a discovery-pass-adjacent search on a BASENOR queue entry most agents would
  discard on sight as a Tesla-accessories retail blog), and a freshly filed Ukrainian-American FCC
  petition against SpaceX's 800 MHz spectrum deal (found by searching past the queue's "Musk's push to
  acquire Starlink Mobile spectrum" Google News redirect, not from the redirect itself). Worth the
  reminder that a retail/accessories site's "news" blog (BASENOR, TeslaNorth) is still an attributable
  `informal` source under the SNR model, not an automatic discard, when it directly quotes a company's
  own statement and a second independent blog corroborates the same facts without crediting the first.
- 2026-12-02-B: Payload's "FCC OKs SpaceX Data Center Plan" restated the already-published Nov. 25
  Starmind authorization but added one genuinely new fact the original draft didn't carry: the FCC
  order's staged deployment deadlines (begin by 2033, 100,000+ satellites by 2035, full constellation by
  2040). Folded in as a no-bump `updates[].attach` + `patch` rather than left unattached, per the
  standing "attach for reader value even when the score can't move" rule (2026-11-06-J) extended to a
  pure PR-rewrite-shaped restatement that still happens to carry one new verbatim figure buried in it.
- 2026-12-02-C: Confirmed two Dealroom-sourced/adjacent rewrites are NOT independent corroboration: an
  Astrobase Rs 700 crore (India) piece (Trak.in) explicitly credited TechCrunch's original $75M Series A
  story by name in an image caption, extending the outlet-credits-another-outlet non-independence check
  to attribution buried in a caption rather than body text; a BlackSky/NRO EOCL Gen-3 Via Satellite piece
  was a near-verbatim press-release amplification of BlackSky's own already-published first-party release
  with no new figures, correctly left unattached (first_party ceiling already hit, no reader value added
  per the 2026-11-05-E precedent). A $44B SpaceX "Saturn Funding Trust" GPU-leasing financing story
  (CNBC) was judged out of scope despite the eye-catching figure: the article explicitly states the
  financing is for terrestrial GPU leases, not Starmind/orbital compute, extending the 2026-11-06-H
  SpaceX-terrestrial-AI-compute-is-out-of-scope precedent to structured debt financing specifically, not
  just analyst commentary.
- 2026-12-02-D: Trump's on-the-record "looking at" China's Pentagon-confirmed space-weapon test, and a
  Korea Daily "China space and deep-sea weapons" military-superiority piece, were both left out of scope
  as pure military-capability/ASAT reporting with no stated commercial-space angle (distinct from the
  Iran/Starlink saga precedents, which clear the bar only once an operator's own on-record statement or a
  direct government statement about commercial service policy is in the mix).
- 2026-12-02-E: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 3 new, 1
  updated, 0 held"), 1412 items up from 1409. Confirmed via a direct `jq` read of all three new items'
  `snr`/`snr_trace`/`category`/`impact` fields (Space Origin: SNR 4, trade base plus
  `corroboration_2plus`; Starlink deorbit: SNR 2, informal base plus `corroboration_2plus`; Ukrainian-
  American petition: SNR 2, mainstream base minus `corroboration_none`) and the updated FCC Starmind
  item's grown `sources` (8, up from 7) and `updates` (4, up from 3) arrays, plus four unrelated
  persistence-bump `snr_movements` entries and a `jq empty` parse check on all seven touched data files
  (items, state, held, source_ledger, sources, candidates, registry-candidates); held and
  registry-candidates were untouched (no held entries; none of the three new items' companies had a
  registry profile with a like-for-like crossfeed metric). `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~1h23m gap, unfiltered full source list (2026-12-02, second)

- 2026-12-02-F: A near-total-junk ~20-candidate queue (SpaceX/Tesla merger P/E stock takes, recirculated
  NVIDIA Kyber Galaxy and FCC Starmind coverage, generic openPR.com "EO market size" filler, a stale
  Planet-Berlin-factory Bluesky repost of the already-published Sept. 22 story) yielded nothing directly;
  both new items came from the signals pass instead. Vivienne Machi's Aviation Week author page (a
  fetchable signals channel, not an X search) surfaced York Space Systems' ReadyNow turnkey
  spacecraft/launch-slot inventory program same-day; the underlying Business Wire release 403'd directly
  but a financialcontent.com "bizwire" mirror carried the full verbatim text, numbers, and quotes. Jonathan
  McDowell's Bluesky fed a genuinely new fact (Russia ending 60 years of UN Registration Convention
  compliance for military satellites) that was correctly left out: pure military-transparency/ASAT-adjacent
  reporting with no stated commercial-space angle, the same test applied to the Trump/China-space-weapon
  story one sweep earlier (2026-12-02-D).
- 2026-12-02-G: ESA's own commercialisation.esa.int page, reporting the outcome of a mission ESA funded and
  ran (Tyvak International's LIDE 5G cubesat demo), classified `first_party` and cleared anti-spoof only
  after adding "European Space Agency" to the item's `companies` list alongside Terran Orbital: the gate
  checks a `first_party` domain against the item's OWN listed entities, not just the item's main subject,
  so a funder/operator partner's first-party domain needs its name in `companies` too, not just prose
  attribution. Worth remembering as the inverse of the Ford/NVIDIA/York no-registry-profile pattern: here
  the entity (ESA) DOES have a registry profile and its domain DOES match, the only missing piece was
  listing it as a company.
- 2026-12-02-H: A Bloomberg-reported ISRO PSLV "January 2027 return to flight" story (found via the
  discovery pass's launch-matrix query) was deliberately left undrafted despite being new-ish: every
  mirror found was either paywalled (Bloomberg, Business Standard, newsbytesapp) or a placeholder-only
  aggregator page that 403'd or returned no real body text, so no source could support new verbatim facts
  beyond what the existing Nov. 12 PSLV ground-test and Nov. 24 HAL-L&T industry-built-PSLV items already
  carry (both already state a Q1-2027/early-2027 target). Treated thin/unfetchable mirrors of a paywalled
  original as insufficient grounds for even a no-bump `updates[].attach`, rather than attaching a source
  whose exact wording couldn't be verified.
- 2026-12-02-I: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (`draft.coverage` used a
  tag, "connectivity", instead of a category); merged cleanly on the second attempt ("merged 2 new, 1
  updated, 0 held"), 1414 items up from 1412. Confirmed via a direct `jq` read of both new items' `snr`/
  `snr_trace`/`category`/`impact` fields (Tyvak LIDE: SNR 4, trade base off SpaceNews plus
  `corroboration_2plus` from ESA's first-party page; York ReadyNow: SNR 4, `wire_pr` base off the
  Business Wire mirror, no further lift despite Aviation Week corroboration since wire_pr's ceiling is 4)
  and the updated Vermilion Parish item's grown `sources` (5, up from 4) and `updates` (2, up from 1)
  arrays, plus a `jq empty` parse check on all six touched data files (items, state, held, source_ledger,
  sources, candidates); held and registry-candidates were untouched (no held entries; neither new item's
  companies, Terran Orbital or York Space Systems, had a registry profile with a like-for-like crossfeed
  metric; ESA's profile has no like-for-like field either). `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~11.8h gap, unfiltered full source list (2026-12-02, third)

- 2026-12-02-J: A WebSearch-surfaced "Isar Aerospace ΣYNDEO-3 ESA IOD/IOV contract" lead (returned by a
  plain "Europe ESA space launch contract December 2026" discovery query) traced via a dedicated follow-up
  search to a December 1, 2025 contract-signing announcement, a full year stale; the FlightGlobal headline
  in the same result set ("Isar Aerospace to develop heavy-lift launch vehicle") was actually about the
  already-published Nov. 30 Spectrum Super Heavy reveal, a reminder that one discovery query's result list
  can silently mix two unrelated Isar stories under similarly-styled headlines. Left undrafted on the stale
  date alone.
- 2026-12-02-K: A paywalled SpaceNews piece ("Chinese experimental satellites demonstrate close formation
  in Starlink-heavy orbit," Andrew Jones byline, Dec. 2) could not be drafted: the only content beyond the
  headline came from WebSearch's own synthesis, which repeated the identical "two Shiyan satellites...
  several weeks...150 Starlink satellites" sentence verbatim across three separate queries, and no
  independently-fetchable mirror or china-in-space.com write-up turned up despite a targeted
  orbitalradar.com conjunction-data chase (which did confirm a real SHIYAN-33/STARLINK-5712 close approach,
  but at 3.41 km on Sept. 24, not a formation-flying claim). Left undrafted per the standing
  never-draft-from-synthesis-of-an-unfetched-page rule; worth a direct SpaceNews re-fetch once the
  paywall/rate-limit clears, since the underlying story (a genuine incident/geopolitical angle) looks real.
- 2026-12-02-L: A Reuters wire story (AZSPACE's Haidian-1 commercial-space-station-prototype launch, "Shi Bu
  and Liz Lee" byline) was syndicated verbatim across a dozen local-radio-affiliate sites (wtaq.com,
  duke.fm, kfgo.com, wtbx.com) all sharing the identical headline "Chinese firm AZSPACE launches commercial
  space-station prototype"; used one readable mirror as the lead (`mainstream`) rather than stacking any of
  the others as corroboration, with Launch Library's own aggregator record as the genuine second source.
  mlq.ai 403'd on direct fetch for a deeper backgrounder; shattered.io and everythingspace.online (both
  thin aggregator "launch report" sites, no prior classification precedent in this file) independently
  confirmed the same facts but were left out of `scoring.sources` since the Reuters mirror plus Launch
  Library already supported the item cleanly.
- 2026-12-02-M: A SpaceX GPU-financing-adjacent "SpaceX pays $20 million to Vermilion Parish" BASENOR queue
  lead traced to the already-known August PILOT upfront payment actually being disbursed; a direct
  TeslaNorth fetch corrected an earlier WebSearch synthesis's wrong date (Dec. 1) and vague recipient list,
  giving the real Nov. 24 disbursement date and exact per-recipient figures (Police Jury $8.79M, school
  board $7.81M, sheriff's office $1.94M, three smaller recipients unspecified). Worth the general reminder
  that a WebSearch synthesis of a numbers-heavy local story is worth a direct re-fetch even when the
  underlying gist checks out, since it can still get the date and the breakdown wrong.
- 2026-12-02-N: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on one tagline at 149
  chars (Portugal/Santa Maria); merged cleanly on the second attempt ("merged 10 new, 1 updated, 0 held"),
  1424 items up from 1414. Confirmed via a direct `jq` read of all ten new items' `snr`/`category`/`impact`
  fields (Planet/Exolaunch: SNR 5 first-party ceiling; the other nine: SNR 4 off `corroboration_2plus`; PSN
  Indonesia and UK/Rassvet sanctions both landed `major` on the stated-value/market-access test) and the
  Starbase Louisiana item's grown `sources` (21) and `updates` (13) arrays, plus a `jq empty` parse check on
  all six touched data files (items, state, held, source_ledger, sources, candidates); held and
  registry-candidates were untouched (no held entries; none of the ten items' companies had a registry
  profile with a like-for-like crossfeed metric). `bun run build` was not attempted, per the 2026-09-09
  CLAUDE.md procedure update.

## Narrow re-check, ~11.8h gap, unfiltered full source list (2026-12-03)

- 2026-12-03-A: WebFetch on a bare `bsky.app/profile/<handle>` URL returns only the handle string, no post
  content; the signals-pass bluesky channels are unfetchable that way. The working fetch is the public
  AT-proto endpoint `https://public.api.bsky.app/xrpc/app.bsky.feed.getAuthorFeed?actor=<handle>&limit=N`,
  which WebFetch renders as real posts with verbatim text and `createdAt` timestamps. Used this for all 11
  bluesky-type fetchable signals channels this run; worth using going forward instead of the plain profile
  URL.
- 2026-12-03-B: A single Bluesky repost ("asteroid mining startup AstroForge plans to launch a laser-equipped
  spacecraft... as early as this month") had no linked article and no corroborating primary source on a
  targeted search; it traced only to the already-published Sept. 21 Autonomy-1 item with no new verifiable
  detail (no laser payload mentioned anywhere, no confirmed December date). Left undrafted rather than
  treated as an update, since nothing in it could be attributed past what's already published.
  Separately, two Google-News-queue leads that looked fresh were confirmed stale on direct search: a Dec. 3
  "Mexico asks US for Starship talks" piece was a low-quality aggregator (Avi-Go) rehash of the already-
  published Nov. 26 Sheinbaum request, and a "fireball over Russian sky" piece was new coverage of the
  already-published Zhuque-2E uncontrolled reentry (same event, no new fact). Both were correctly left
  undrafted and not even attached as corroboration, since neither added a fact beyond what's already on
  the existing items and neither item's SNR needed the lift.
- 2026-12-03-C: A same-company-plus-category dedup false positive: drafting a Jin Air Starlink in-flight-Wi-Fi
  item tripped matches against both the Nov. 29 Air New Zealand Starlink item and the Dec. 1 Nvidia/SpaceX
  Kyber Galaxy orbital-compute item, purely on shared "SpaceX" company plus "partnership" category within 7
  days; `dedup_distinct` on both cleared it. Worth remembering that the heuristic fires on SpaceX's sheer
  breadth of simultaneous storylines (aviation Wi-Fi deals, orbital compute, spectrum, launches all sharing
  one company name), not just on genuinely related stories.
- 2026-12-03-D: `bun scripts/finalize-sweep.ts` rejected the first four draft attempts, all on the same
  `explainer.tagline` 140-char cap (one item's tagline came in at 153, 161, 150, and 157 chars across the
  four drafts needing trims); merged cleanly on the fifth attempt ("merged 5 new, 1 updated, 0 held"), 1429
  items up from 1424. Confirmed via a direct `jq` read of all five new items' `snr`/`category`/`impact`
  fields (Amazon Leo Seattle/Bellevue investment: SNR 5 first-party ceiling, impact major; the other four:
  SNR 4 off `corroboration_2plus`, trade/mainstream base) and the updated SpaceX-Grain spectrum item's grown
  `sources` (13, up from 11) and `updates` (6, up from 5) arrays, plus seven unrelated persistence-bump
  `snr_movements` entries and a `jq empty` parse check on all six touched data files (items, state, held,
  source_ledger, sources, candidates); held and registry-candidates were untouched (no held entries; none of
  the five items' companies had a registry profile with a like-for-like crossfeed metric this run, though
  Thales Alenia Space and Terran Orbital both have profiles with no crossfeed-eligible field stated in their
  articles). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~12.2h gap, unfiltered full source list (2026-12-03, second; retry of a prior failed run)

- 2026-12-03-E: A near-total-junk ~150-candidate queue (dozens more SpaceX/Tesla merger stock-reaction
  pickups, SpaceX orbital-data-center chatter, launch-watcher Bluesky bot reposts) still yielded four
  genuine finds, all via WebSearch past the queue's headlines rather than the queue itself: Amazon's own
  `aboutamazon.com` release of a 120-launch New Glenn contract with Blue Origin (SNR 5, first-party ceiling,
  widely corroborated by Ars Technica/GeekWire/Bloomberg, impact `major` on the actor's-largest-to-date test
  even with no dollar figure stated); Bureau 1440's third Rassvet batch, found via a Militarnyi Bluesky
  repost and confirmed on NBC News, a day after the UK's Dec. 2 sanctions on the same company (routine
  megaconstellation batch, `noise`); ICEYE's sovereign Gen5 SAR pitch to Spain's Ministry of Defence via a
  Spanish trade outlet (Infodefensa), single-sourced at `crawl: found_none`, SNR 2; and Aalyria's own
  Business-Wire-announced Tightbeam laser-link record, which turned out to be genuinely double-sourced
  (`wire_pr` base 4 via a financialcontent.com bizwire mirror, Business Wire itself unfetchable, plus an
  independently-quoted Payload exclusive with a different executive and different framing), landing SNR 4.
- 2026-12-03-F: Several leads traced to stale or out-of-scope material and were correctly left undrafted
  after a direct fetch, worth remembering as a batch of distinct trap types: an EIB Bluesky post recapping
  the Aerospacelab/Ectro Charleroi megafactory was a pure restate of the already-published Nov. 24 item
  (which already covered the Nov. 30 Ectro rebrand); a Germany €6.7bn military-space-budget story (lasers,
  jamming, ASAT weapons, a GISMO inspector-satellite constellation) was judged primarily ASAT/weapons
  reporting with no named commercial contractor on the record, extending the 2026-12-02-D China/Pentagon
  ASAT precedent even though it nominally includes a sovereign reconnaissance constellation; a SpaceX FAA
  filing claiming 10,000 launches/reentries a year by 2035 was a five-week-old (Oct. 26) comment resurfacing
  via a blog recap, not fresh news; and an Australian Bluesky post about a "landmark space treaty" clearing
  the way for a SpaceX Top End launch/recovery hub traced via the `r.jina.ai` proxy to a 2024-vintage
  Technology Safeguards Agreement story, not anything from this week. Two ISRO "PM Modi congratulates ISRO
  on NVS-03/GSLV-F18" Google News queue entries were confirmed stale: that launch was already published
  2026-10-30.
- 2026-12-03-G: Treated an AT&T FCC filing opposing SpaceX's Grain 800 MHz spectrum deal (via Light Reading,
  "stalking horse" and nationwide-buildout-risk arguments, found via a Google News redirect plus a direct
  WebSearch once the redirect itself rendered as a bare "Google News" shell) as a no-new-item update to the
  existing Dec. 1 Ukrainian-American-groups petition item rather than a separate item, since both are
  opposition filings in the same FCC proceeding against the same pending acquisition; set
  `bump: "corroboration_2plus"` to reverse the item's existing `corroboration_none` penalty (SNR 2 to 3),
  on the judgment that a second independent filer's opposition to the same pending deal counts as
  corroboration of the story's substance even though the two filers argue different grounds. Separately,
  Andrew Parsonson's own same-day European Spaceflight piece (ESA's provisional €9bn crew-launch-capability
  estimate, a possible second Ariane 6 pad, a €260M/€100M funding-redirect breakdown ahead of the Dec. 15
  Rome ministerial) was folded into the existing Oct. 5 "ESA outlines 10-year, 10 billion euro" item as a
  no-bump `updates[].attach` (already at its non-first-party SNR ceiling of 4) rather than a new item, since
  both describe the same program heading to the same Dec. 15 decision point, 59 days apart -- worth noting
  the literal 7/30-day dedup windows don't cleanly cover a slow-moving institutional program story like this
  one, and "same decision point, same program" was treated as the operative test instead.
- 2026-12-03-H: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 4 new, 2
  updated, 0 held"), 1433 items up from 1429. Confirmed via a direct `jq` read of all four new items'
  `snr`/`category`/`impact` fields and both updated items' grown `sources`/`updates` arrays (ESA crew plan:
  4 sources, 1 update; Ukrainian-American FCC petition: 2 sources, 1 update, SNR 2 to 3) plus the sweep log's
  `snr_movements` entry, and a `jq empty` parse check on all six touched data files (items, state,
  source_ledger, sources, candidates, held; held was untouched, no held entries this run). Only 3 html-only
  sources were due for direct fetch this run (Planet Labs, BlackSky, EUSPA procurement per
  `fetch-list.ts`); all three fetched clean with no new on-scope stories. `bun run build` was not attempted,
  per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~11.3h gap, unfiltered full source list (2026-12-04)

- 2026-12-04-A: A near-total-junk queue (dozens of SpaceX/Tesla merger stock-reaction pickups, an Amazon/
  Blue Origin 120-launch-deal recap already published 2026-12-03, a UK/Rassvet sanctions Via Satellite
  recap with no new fact beyond the existing 2026-12-02 item) still yielded two genuine new-entrant
  finds via queue entries most agents would skip as routine PR: Parallax Space's stealth exit (Via
  Satellite lead, SpaceNews corroboration, two already-flown Transporter rideshare missions behind it)
  and ICON's lunar-regolith-simulant facility (Payload lead, space.texas.gov grant-award page as
  `official_record` corroboration, its own domain reporting its own grant decision). Both landed SNR 4
  off a trade/trade or trade/official_record pair, confirming a state space-commission grant page is a
  usable `official_record` corroboration leg distinct from the company's own first-party announcement.
- 2026-12-04-B: A discovery-pass hit on an M&A/bankruptcy query surfaced a European Spaceflight recap of
  Orbex's failed acquisition and liquidation; traced via direct search to already-fully-covered history
  (Orbex entered administration February 2026, its Sutherland spaceport assets sold to HIE in August,
  its UK manufacturing assets and Prime IP sold to Omnidea in September) with nothing new in the hit
  itself. Worth the general reminder that a WebSearch summary citing a "recent" failed-acquisition
  headline can be a stale aggregator rewrite of a months-old collapse; check the full prior-coverage
  arc before treating it as a new bankruptcy event.
- 2026-12-04-C: A predates-window chase (Port of Brownsville/SpaceX pipeline, land and lease agreements
  projected at $125M over 50 years) found three independently-bylined regional outlets dated three
  different weeks (Rio Grande Guardian Nov. 6 with a Port Director quote, RGV Business Journal Nov. 15,
  Texas Construction Hub Nov. 24 with new pipeline-registration detail not in the earlier two); none
  credited each other, so all three scored as genuine corroboration despite restating the same $125M
  headline figure across a three-week span. Dated on the earliest direct-fetched report (Nov. 6) per the
  predates-window convention, since the underlying event (the MOU/agreements) is a single signing, not a
  recurring one. The item needed FOUR separate `dedup_distinct` entries against unrelated same-week
  SpaceX supplier-contract items (SDA Plaser laser study, Filtronic, STIF, Singulus) purely on shared
  company SpaceX + category `contract`, confirming the standing heuristic fires just as broadly on
  `contract` as it does on `launch`/`financial`/`procurement`.
- 2026-12-04-D: A paywalled Aviation Week "Portal Space Tests Ammonia-Based Thrusters" teaser (found via
  the signals pass's Vivienne Machi author-page leg) gave no verifiable new figures beyond what the
  existing Oct. 20 Atomic-6/Starburst-1 item's own Nov. 4 update already stated (ammonia thruster burns
  "planned"); a WebSearch for independent coverage found only background (delta-v spec, launch recap)
  with nothing datably new for December. Left unattached per the standing never-draft-from-an-unfetched-
  paywalled-summary rule; worth rechecking if the article opens up or a trade outlet covers the actual
  results.
- 2026-12-04-E: Rotated the signals-pass fetchable-channel budget to 13 of 17, continuing to skip the
  three Bluesky accounts (chenryspace/Caleb Henry, tmfassociates/Tim Farrar, sciguyspace/Eric Berger)
  that have now served months-stale cached feeds via `getAuthorFeed` for 7+ consecutive sweeps (the
  pattern first flagged 2026-11-26-J), and also skipped the europeanspaceflight.substack.com leg as a
  duplicate of the main europeanspaceflight.com site already covered. No X handles were searched this
  round (budget went entirely to the 13 fetchable channels); worth revisiting the rotation if X leads
  start going stale too.
- 2026-12-04-F: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (one tagline at 141
  chars, three missing `dedup_distinct` entries beyond the one pre-empted) and a second attempt for one
  more tagline at 154 chars; merged cleanly on the third attempt ("merged 3 new, 1 updated, 0 held").
  Confirmed via a direct read of all three new items' `snr`/`snr_trace`/`category`/`impact` fields
  (Parallax Space and ICON both SNR 4 via `corroboration_2plus`; Port of Brownsville SNR 4 off 3 mainstream
  sources) and the Boca Chica State Park item's grown `updates` array (now 4 entries) reflecting SpaceX's
  formal 1,200-acre offer and the Dec. 11 closed-door briefing. `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~4.3h gap, unfiltered full source list (2026-12-04, second)

- 2026-12-04-G: A near-total-junk ~70-candidate queue (dozens more SpaceX/Tesla merger stock-reaction
  pickups, CGTN non-space lifestyle/firefighting-drone pieces, Federal Register airworthiness directives
  and fishing-permit notices, stale Bluesky launch-schedule bots and jokes) yielded two genuine new items
  via WebSearch past the queue's thin headlines: Starlink's own on-record statement that it has cleared
  all of India's security requirements for its Unified License and is now awaiting spectrum allocation
  (Free Press Journal lead, Telangana Today wire-rewrite corroboration, SNR 4); and a Payload exclusive on
  ESA's small (200,000 euro each) Orbit Fab UK / deltaVision contracts to study European in-orbit
  refueling depots ahead of the 2028 ministerial (single-sourced, `crawl: found_none`, SNR 2). A CGTN
  state-media piece on China's Kuaizhou-11/AZSPACE DEAR-6/DEAR-11 launch (already published Dec. 2 off a
  Reuters/WTAQ lead) added one new fact, the vehicle's eighth-flight count, folded in as a no-bump attach
  rather than a new item.
- 2026-12-04-H: Two single-outlet "wins a contract" leads turned out to be the SAME program reaching a
  later stage, not new procurements: Hanwha Systems' 335-billion-won ($254.7M) SAR-constellation contract
  (Korea JoongAng Daily, through Nov. 2031) is the finalized signed value for the Oct. 30 item's 368.5B-won
  winning BID, a bid-to-signature gap worth attaching but not a new item; and ISRO's Dec. 3-4
  "NVS-03 now fully operational" announcements (Jitendra Singh quote via Open Magazine) are the completed
  in-orbit-testing follow-up to the same satellite's Oct. 30 launch item, which had already reported
  "minimum operational configuration" on launch day. Both folded in as no-bump `updates[].attach`; worth
  the general reminder that a "X wins Y contract" headline a month after an already-published award is
  worth checking for a bid-value-vs-signed-value or launch-vs-operational distinction before treating it as
  new. A Reuters wire story ("Russia expands its rival satellite network to Starlink, with an eye on
  Ukraine") was confirmed to be the exact same NBC News-sourced story already published as the Dec. 3
  Bureau 1440 Rassvet third-batch item (identical NBC URL); left untouched, no new fact.
- 2026-12-04-I: A $50 billion SpaceX "Colossus 3" terrestrial AI data center in Willcox, Arizona (Arizona AG
  Kris Mayes town hall, hundreds of residents, demands for written guarantees) was left out of scope,
  extending the standing SpaceX-terrestrial-AI-compute precedent (2026-11-06-H) to a data-center siting
  fight with no orbital/satellite angle at all. Likewise, "OpenAI reverses Cursor cutoff after new deal
  with SpaceX" is purely about SpaceX's $60bn Cursor (AI coding tool) acquisition and OpenAI model access
  inside Grok Build; no space-industry angle, left out.
- 2026-12-04-J: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 2 new, 4
  updated, 0 held"), 1438 items up from 1436. Confirmed via a direct read of both new items' `snr`/
  `category`/`impact` fields (Starlink India: SNR 4, mainstream base plus `corroboration_2plus`; ESA
  refueling study: SNR 2, trade base minus `corroboration_none`) and all four updated items' grown
  `sources`/`updates` arrays, plus a `jq empty` parse check on all five touched data files (items, state,
  source_ledger, sources, candidates); held and registry-candidates were untouched (no held entries;
  neither new item's companies had a registry profile with a like-for-like crossfeed metric this run).
  `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~7.2h gap, unfiltered full source list (2026-12-04, third)

- 2026-12-04-K: A near-total-junk 128-candidate queue (overwhelmingly Tesla/SpaceX merger stock-reaction
  churn and already-published Qualcomm/Starmind/India pickups) still yielded four finds, three of them only
  via WebSearch past the queue's thin headlines. One trap caught before drafting: an FAA space-launch-notice
  Bluesky repost and a Google News redirect both described SpaceX's NROL-132 Falcon 9 at Vandenberg as if
  already flown, but the FAA window itself (PRIMARY: 12/04 2002Z-2345Z) was still hours in the future
  relative to `now` in the sweep-context briefing (17:18Z); left undrafted rather than publish a launch that
  had not yet happened. Always check a launch candidate's stated window against the briefing's `now`
  timestamp before treating "SpaceX launches X" queue language as a completed event.
- 2026-12-04-L: Cross-source payload-count conflict on the MDA CHORUS mission: SpaceQ's own account called
  the second CHORUS satellite "ICEYE-built X-band," which on its own read could imply CHORUS is just 2
  satellites total, while Space.com/Spaceflight Now independently stated 2 MDA CHORUS satellites + 2 separate
  ICEYE-owned SAR satellites + 1 SEOPS mystery payload (5 total). Resolved by going back to MDA's own
  September first-party press release (CHORUS = "two new spacecraft, one X-band, one C-band," i.e. the X-band
  unit is ICEYE-manufactured FOR MDA) plus a direct Spaceflight Now fetch that explicitly separated "MDA
  satellites (2, one X-band built by ICEYE)" from "ICEYE payloads (2, listed by SpaceX as ICEYE-1 and
  ICEYE-2)": the apparent contradiction was actually two true, non-conflicting facts (ICEYE as subcontractor
  on MDA's satellite vs. ICEYE's own separate satellites on the same rocket) that a single summarized source
  phrased ambiguously. Worth the general lesson: when two direct-fetched trade sources seem to disagree on a
  satellite count, check whether a third source's more granular breakdown reconciles them as compatible facts
  phrased differently, before treating it as a genuine same-metric contradiction needing a dispute flag.
- 2026-12-04-M: A Mexican regulatory story (Semarnat/Profepa drafting a SpaceX debris-cleanup protocol,
  surfaced only via a single terse Bluesky repost of a bne IntelliNews teaser) needed a direct fetch of the
  original Spanish-language regional outlet (El Imparcial) plus an independent English-language Xinhua wire
  account to get a verbatim, attributable quote (Profepa chief Mariana Boy) and the triggering Nov. 13
  Starship Flight 15 debris-wash-up detail; WebSearch's own synthesis of the story was accurate here but thin
  on attribution, confirming the standing direct-fetch-over-synthesis practice earns real detail even on
  foreign-language stories when a working translation-capable fetch is available. Drafted as a new item
  (not an update) against the three-week-old debris-washup item, since government regulatory response is a
  different fact/event than the debris discovery itself despite sharing company SpaceX.
- 2026-12-04-N: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (three same-company-plus-
  category dedup collisions: Hisdesat/ICEYE's Spain procurement item against the existing ICEYE Gen5 SAR
  pitch-to-Spain item, and the Mexico/SpaceX regulatory item against both the FCC Starmind authorization and
  the Starlink India clearance items, purely on shared company + category + 7-day window); merged cleanly on
  the second attempt with `dedup_distinct` entries on each ("merged 4 new, 0 updated, 0 held"), 1442 items up
  from 1438. Confirmed via a direct read of all four new items' `snr`/`snr_trace`/`category`/`impact` fields
  and the sweep log's `added`/`coverage`/`signals`/`discovery` blocks. Signals pass covered 13 of 17
  fetchable channels (rotating out the three months-stale bluesky accounts plus the europeanspaceflight
  substack duplicate, per the standing 2026-11-26-J pattern); discovery pass ran a 9-query matrix. `bun run
  build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~8h gap, unfiltered full source list (2026-12-05)

- 2026-12-05-A: A Bluesky `getAuthorFeed` call for one target handle (`marcolangbroek.bsky.social`) returned a
  mixed feed of OTHER accounts' posts (Dwayne Day, Mieke van Stigt, Bleddyn Bowen) interleaved with the target's
  own, apparently reply/thread context the API includes alongside the author's own posts; only entries explicitly
  attributed to the target person in the response are theirs, so always check the per-post author field rather
  than assuming every post in the response belongs to the handle requested.
- 2026-12-05-B: A commercial-EO-imagery angle turned a pure ASAT/weapons-test story (Reuters' "China fired
  satellite weapon at missile" scoop) into a publishable item without reopening the standing conflict-analysis
  exclusion: Vantor and Australia's HEO Space both put their own imagery and a named CEO quote on the record
  characterizing the Shiyan-33 satellite, which is squarely CLAUDE.md's "operator confirming... imagery
  provision" carve-out for the geopolitical category. Kept the copy narrowly on the imagery-provision fact
  (what Vantor/HEO Space saw and said) and did not restate the DIA-style "China is developing space weapons"
  framing as the story's own claim; the standing China-ASAT/DIA-report exclusion (2026-12-02-D and peers) still
  applies when no commercial imagery/service angle is present.
- 2026-12-05-C: NASA's own PDF (`nasa.gov/wp-content/uploads/...`) rendered as corrupted binary via WebFetch,
  the standing pattern; Reading the tool's auto-saved local copy of the fetched PDF (shown in the WebFetch
  error output) worked cleanly and gave the full verbatim seven-focus-area text, extending the
  2026-11-11-F/2026-11-12-L PDF-local-copy workaround from FCC/Federal Register PDFs to a NASA-hosted one.
- 2026-12-05-D: A SpaceNews piece paywalled beyond its headline and lede (Norway/Andøya military-controlled
  area) was still published at an honest thin SNR 2 rather than held or skipped: the only corroborating mirror
  found (beloud.com) explicitly credited SpaceNews as its source, so `crawl: "found_none"` was the honest
  attestation despite real pickup existing. A six-week-old background piece on the same broader Norway/Germany
  military-launch-pad program (grosswald.org's Oct. 16 "Signal No. 173") was correctly NOT used as
  corroboration for this specific Dec. 4 development, since it predates and does not state the "military-
  controlled area" fact itself.
- 2026-12-05-E: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 6 new, 1
  updated, 0 held"), 1448 items up from 1442. Confirmed via a direct `jq` read of all six new items'
  `snr`/`category`/`impact` fields and the ESA independent-crewed-spaceflight item's grown `sources` (6, up
  from 4) and `updates` (2, up from 1) arrays with `snr` correctly unchanged at its non-first-party ceiling of
  4, the sweep log's two unrelated persistence-bump `snr_movements` entries, and a `jq empty` parse check on
  all seven touched data files (items, state, held, source_ledger, sources, candidates,
  registry-candidates); held and registry-candidates were untouched (no held entries; none of the six new
  items' companies had a registry profile with a like-for-like crossfeed metric, confirmed via a direct
  registry directory listing for Andoya Spaceport and NASA, neither of which carries a field this run's facts
  touched). `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~3.6h gap, unfiltered full source list (2026-12-05, second)

- 2026-12-05-F: A near-total-junk 31-candidate queue (SpaceX/Tesla merger stock chatter, a wall of bot/joke
  Bluesky "spacex launch" search hits including affiliate-link spam and a satirical "China tested a space
  weapon on Alderaan" NewsThump piece, already-published NVS-03/Mexico-debris/MDA-CHORUS recaps) still
  yielded three genuine finds, none from the queue's own headlines: a Blue Origin New Glenn GS2 first hotfire
  at NASA's Stennis B-2 stand (NASASpaceflight lead, Blue Origin's own X post as informal corroboration since
  x.com never matches blueorigin.com's registry domain per the standing anti-spoof precedent); Spain's
  Hoyo de Manzanares site win for an IRIS2 ground gateway (chased from a Google-News-shell redirect that
  rendered blank, resolved via WebSearch to Infodefensa/Tech Times, dated on the actual Nov. 30 announcement
  per the predates-window convention); and a new Chinese commercial lunar-lander startup, Tuoyu Lanyue,
  whose prototype-assembly reveal traced through several Chinese financial portals (10jqka, 36kr, 163.com,
  sina.cn) all explicitly crediting one Beijing Business Today original, correctly scored `crawl: "found_none"`
  despite the mirror count (same credits-the-original-outlet non-independence pattern as 2026-11-28-E and
  peers, now seen on a Chinese-language story).
- 2026-12-05-G: A Google News "FCC gives SpaceX approval to send 1 million data-center satellites" redirect
  and a "SpaceX to launch 32 European satellites from California this weekend" redirect both rendered as
  bare Google News shells on direct WebFetch (the standing pattern); WebSearch past the headlines resolved
  the first to the already-published Nov. 25 Starmind FCC authorization (folded in CBS News's new critic
  voices, AAS's Roohi Dalal on asteroid-detection risk and Columbia's David Sandalow's "more satellites than
  stars" line, plus BCG's $30B/GW cost estimate, as a no-bump copy update) and the second to Eutelsat's
  OneWeb-21 renewal launch, scheduled for Dec. 6, still in the future relative to this sweep's `now` and
  correctly left undrafted rather than reported as having happened.
- 2026-12-05-H: Checked a Falcon 9/NROL-53 Launch Library queue entry directly against its own `net`/window
  fields (Dec. 10, still days out) before treating it as flown, extending the 2026-12-04-K
  check-the-window-against-`now` discipline from an FAA Bluesky repost to a Launch Library aggregator entry
  too.
- 2026-12-05-I: A Tesla shareholder-meeting quote (board chair Robyn Denholm: "we have not yet reached an
  agreement, and we cannot guarantee that we will" on the SpaceX merger, Dec. 3) surfaced via a Bluesky
  "spacex launch" search hit two days after the fact; folded into the existing Oct. 20 special-committees
  item as a no-bump copy update (TechCrunch lead, Yahoo Finance corroboration) rather than a new item, since
  it is the same ongoing merger-committee story tempering the Nov. 30 WSJ "deal by year-end" report.
- 2026-12-05-J: The New Glenn GS2 hotfire item tripped the standing same-company-plus-category dedup
  heuristic against an unrelated Nov. 29 SpaceX/Cygnus NG-25 cargo-launch item purely because both items
  listed "NASA" in `companies` (as a test-stand/mission partner, not the story's subject) alongside category
  `launch`; a third `dedup_distinct` entry (beyond the two Blue-Origin-specific ones) cleared it, worth
  remembering the heuristic can fire on a secondary/partner company shared between two otherwise unrelated
  launch items, not just the story's lead actor.
- 2026-12-05-K: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the NASA-shared-company
  dedup collision above) and a second attempt for an `updates[].attach` source entry missing its required
  `via` field even though it was the item's own newly-added fact, not corroboration of an existing claim;
  merged cleanly on the third attempt ("merged 3 new, 2 updated, 0 held"), 1451 items up from 1448. Confirmed
  via a direct `jq` read of all three new items' `snr`/`category`/`impact` fields (Blue Origin GS2: SNR 4,
  trade base plus informal corroboration; Spain/IRIS2: SNR 4, trade base plus mainstream corroboration;
  Tuoyu Lanyue: SNR 2, mainstream base minus `corroboration_none`) and both updated items' grown
  `sources`/`updates` arrays, plus a `jq empty` parse check on all seven touched data files (items, state,
  source_ledger, sources, candidates, held, registry-candidates; held and registry-candidates were
  untouched, no held entries or crossfeed facts this run). Signals pass covered 10 of 17 fetchable channels,
  rotating out the three months-stale Bluesky accounts plus duplicate-person legs; no X handles searched,
  budget went entirely to fetchable channels. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md
  procedure update.

## Narrow re-check, ~10.5h gap, unfiltered full source list (2026-12-05, third)

- 2026-12-05-L: Self-caught process bug, the 2026-07-05-J pattern recurring: the first draft's `signalsPass.note`
  and `summary` text described an Avio/IRIDE no-bump enrichment (Andrew Parsonson's Bluesky post on completed
  satellite integration) as already folded in, but the draft's own `updates` array never actually included it.
  finalize-sweep has no cross-check between a draft's prose and its actual newItems/updates arrays, so this
  slipped through the first merge; caught on a post-merge reread and fixed with a second, correction-only
  finalize-sweep call that attached the missed source. Before running finalize-sweep, diff every claim made in
  `summary`/`signalsPass.note`/`discoveryPass.note` against what the draft's `newItems`/`updates` arrays
  actually contain, every time, not just when something feels off.
- 2026-12-05-M: A near-total-junk ~93-candidate queue (Federal Register OMB/NOAA/FAA notices, SpaceX/Tesla
  merger stock-reaction Google News spam, off-topic Futurism/BBC/CGTN pieces, bot-shaped Bluesky "spacex
  launch" search hits) yielded zero candidates of its own; both new items came from the reliable legs instead.
  The signals pass's Andrew Jones/Bluesky and Xinhua direct fetch surfaced China's first Tianwen-2 asteroid
  sample (Kamo'oalewa), a genuine dated science-category program event (CLAUDE.md's sample-return clause);
  Xinhua classed `mainstream` per the 2026-07-13 Tianwen-2 arrival-item precedent, not `official_record`,
  keeping the state-media-fact-of-record distinction consistent two sweeps apart. The discovery pass's Europe
  query surfaced a genuine commentary item (Creotech CEO Grzegorz Brona calling SpaceX a launch "gatekeeper"
  for Europe, via Euronews): every one of the dozen syndicated mirrors found on a corroboration search
  (Yahoo Canada, Newswav, inkl, beloud, kantan.news) carried the identical Euronews headline/text verbatim,
  confirmed `crawl: "found_none"` rather than credited as independent pickup despite the mirror count.
- 2026-12-05-N: SpaceX's Nvidia GPU financing saga (tracked since 2026-10-06, grown $40B to $44B through five
  updates) picked up a formally LARGER, newly-signed master lease (up to $51.3 billion, per SpaceX's own Dec. 4
  SEC 8-K) distinct from the Nov. 21 "final, upsized" $44B pricing; used the upgrade path to switch the item's
  `source_url` to the SEC 8-K itself (official_record, first-party-tier) rather than treat it as a brand-new
  item, since it is the same ongoing SpaceX/Apollo/Nvidia financing story this site has consistently tracked as
  in-scope despite the chips going to terrestrial data centers (unlike the 2026-12-02-C "Saturn Funding Trust"
  CNBC piece, ruled out of scope as a seemingly separate story; the two were never reconciled and may be the
  same underlying vehicle under different names, flag for Florian if that needs sorting out). Separately, the
  Vermilion Parish Sheriff's Office's own new transparency page (`vermilionsheriff.gov/transparency/spacex-pilot`,
  official_record) gave a clean, government-sourced breakdown of the Starbase Louisiana PILOT payment splits and
  confirmed the $25M Base PILOT due Dec. 31 had not yet landed as of Dec. 3; worth remembering as a reliable
  go-to source for future updates on that saga instead of re-deriving splits from press coverage.
- 2026-12-05-O: `russianspaceweb.com`'s bare homepage fetch returned garbled/non-current dates ("March 3," "50
  years ago") rather than a clean recent-posts list, unlike Anatoly Zak's Bluesky feed which gave clean,
  correctly-dated posts; when checking his freshness for the signals pass, prefer the Bluesky `getAuthorFeed`
  leg over the bare homepage fetch.
- 2026-12-05-P: `bun scripts/finalize-sweep.ts` merged cleanly on the second attempt after fixing one
  `explainer.for_who: null` (must be a string or omitted, never null) in the first draft ("merged 2 new, 4
  updated, 0 held"), then a third, correction-only finalize-sweep call (see 2026-12-05-L) added the missed
  Avio/IRIDE attach ("merged 0 new, 1 updated, 0 held"), 1453 items up from 1451. A correction-only draft with
  zero `discoveryPass.queries` was rejected (the gate requires at least 6 regardless of whether queries were
  genuinely already run earlier in the same sweep); resubmitting the same already-run query list satisfied it.
  Confirmed via a direct `jq` read of both new items' `snr`/`category`/`impact`/`kind` fields, the GPU-financing
  item's switched `source_url` and grown `sources` (18, up from 17), the Starbase Louisiana item's grown
  `sources` (22, up from 21) and `updates` (14, up from 13), and the Avio item's grown `sources` (2, up from 1)
  and new `updates` entry, plus a parse check on all seven touched data files (items, held, state,
  source_ledger, sources, candidates, registry-candidates). `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~1h gap, unfiltered full source list (2026-12-05, fourth)

- 2026-12-05-Q: An 18-candidate queue (mostly SpaceX/Tesla merger stock chatter and terrestrial AI/GPU-compute
  pieces, all out of scope per the standing 2026-11-06-H precedent) still yielded one genuine find chased past
  a Bluesky repost's thin headline: SpaceX's first-ever barge move of Starship-class hardware (Super Heavy
  Booster 24) from Starbase toward Kennedy Space Center LC-39A, confirmed via a direct BASENOR fetch (informal
  tier) plus Tim Dodd's (Everyday Astronaut, whitelisted) X post retrieved verbatim via the syndication
  endpoint, floored `whitelist`/`observer` even though the lead source was an unrelated informal blog, not the
  whitelisted person's own post. A second, same-whitelisted-person Felix Schlang post (Dec. 3, "not quite ready
  yet") was correctly excluded as predating the actual Dec. 4 roll once its syndication timestamp was checked,
  extending the standing check-the-timestamp-before-citing discipline (2026-12-04-K/2026-12-05-H) specifically
  to signals X posts, not just FAA/Launch Library windows.
- 2026-12-05-R: The discovery pass's Japan query surfaced a genuinely new, independent find outside the queue
  entirely: JAXA's Dec. 1 announcement of a Feb. 1, 2027 maiden-launch date for its long-delayed Epsilon S
  rocket (FlightGlobal lead, Nikkei Asia corroboration), dated on the announcement date per the predates-window
  convention. No registry profile exists for JAXA's Epsilon line, so the crossfeed block was empty with a note
  rather than left off.
- 2026-12-05-S: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 2 new, 0 updated, 0
  held"), 1455 items up from 1453. Confirmed via a direct `jq` read of both new items' `snr`/`category`/
  `impact` fields (both SNR 4) and a parse check on all seven touched data files (items, held, state,
  source_ledger, sources, candidates, registry-candidates); held and registry-candidates were untouched (no
  held entries; neither item's company, SpaceX or JAXA, had a registry profile with a like-for-like crossfeed
  metric this run). Signals pass covered 11 of 17 fetchable channels, rotating out the three months-stale
  bluesky accounts plus duplicate-person legs; discovery pass ran an 8-query matrix. `bun run build` was not
  attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~7h gap, unfiltered full source list (2026-12-06)

- 2026-12-06-A: A near-total-junk ~60-candidate queue (SpaceX/Tesla-merger and GPU-rental-price stock
  chatter, a wall of NROL-132 launch-confirmation Bluesky bots, two already-published China-ASAT-reaction
  pieces) still yielded the sweep's two queue-sourced items (NROL-132 itself, off Spaceflight Now plus
  Launch Library and an unfamiliar informal aggregator, gsmglobalnews.com, which credited DVIDS/SpaceX
  directly rather than any trade outlet, a usable independent corroboration leg) and a thin, single-sourced
  BASENOR item on a Pad 2 water-deluge test anomaly (no SpaceX statement, no second outlet on a dedicated
  search); both genuinely new finds this run (Astranis's advisory-board additions, a DIU Project Hydra
  software award to Anduril/Leonardo DRS/Snowflake) came only from the signals pass's X-search leg
  (Sandra Erwin's SpaceNews byline), not the queue or the 8-query discovery matrix.
- 2026-12-06-B: Two signals-pass finds were judged out of scope on the same test (no stated commercial-
  provider angle): Lori Glaze's retirement as NASA's human-spaceflight chief (a personnel departure, not a
  contract or program outcome affecting a commercial prime) and a National Academies report on NASA
  Goddard workforce cuts (an internal science-center safety/staffing story with no procurement or
  commercial-market read stated by any source). Flag for Florian if either read is too strict, same shape
  as the standing routine-personnel/pure-institutional-report exclusions.
- 2026-12-06-C: A paywalled SpaceNews piece's own press release was findable on the actor's own newsroom
  (astranis.com/blog/...) once the newsroom's own listing page was fetched directly rather than guessing a
  URL slug from the headline; worth defaulting to fetching the newsroom index page first when a direct
  guess at a press-release URL 404s.
- 2026-12-06-D: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (both new SpaceX+launch
  items missed a same-company-plus-category dedup collision against the existing Dec. 4 Super Heavy
  Booster 24 barge-transit item); merged cleanly on the second attempt ("merged 4 new, 1 updated, 0
  held"), 1459 items up from 1455. Confirmed via a direct `jq` read of all four new items'
  `snr`/`category`/`impact` fields (NROL-132: SNR 4; Pad 2 deluge: SNR 1, informal floor; Project Hydra:
  SNR 4; Astranis: SNR 2, trade base minus `corroboration_none`) and the Tesla/SpaceX merger item's grown
  `sources` (18, up from 15) and `updates` (10, up from 9) arrays, plus a `jq empty` parse check on all
  seven touched data files (items, held, state, source_ledger, sources, candidates,
  registry-candidates); held and registry-candidates were untouched (no held entries; none of the four
  new items' companies had a registry profile with a like-for-like crossfeed metric). `bun run build` was
  not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~4.4h gap, unfiltered full source list (2026-12-06, second)

- 2026-12-06-E: Andrew Jones's own Bluesky post calling a new Chinese lunar-transport entrant "Beijing-based
  T-Space, founded by a Tsinghua PhD team" (Dec 3) read as a brand-new company name but was actually his own
  English shorthand for the already-published Tuoyu Lanyue item (same Tsinghua-PhD-team detail, same
  Earth-Moon-transport pitch, same Dec. 7 Zhuhai Airshow debut); worth checking a signals-pass "new company"
  claim against recently-published Chinese-company items by DESCRIPTION (founder background, product pitch,
  named event) before treating an unfamiliar English name as proof of a genuinely new entrant, not just a
  company-name grep.
- 2026-12-06-F: Two separate stock-blog recaps (a Barclays "Musk at 56% of votes" Tesla-SpaceX note and a
  Gene Munster "bettors still give it 90% odds" piece, both carrying today's date in their URL slugs) traced
  via direct search to source articles from October 23 and earlier respectively; both left undrafted as
  stale recirculation, extending the standing pattern (ISRO chairman, Telesat/Goldberg, SyLEx, Munster's own
  July-to-current odds climb) to shattered.io-style content-farm posts that reuse a current date in the URL
  slug while recapping month-old analyst notes.
- 2026-12-06-G: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new, 1
  updated, 0 held"), 1459 items unchanged. The sweep's only genuine find, SpaceX VP Kiko Dontchev's own X
  post ("39A is complete and ready for launch", retrieved verbatim via the syndication endpoint) confirming
  Pad 39A's tower is finished, folded into the existing Dec. 4 Booster 24 barge-transit item as a no-bump
  `updates[].attach` (`via: "corroboration"`, the only value `DraftAttach` accepts besides `upgrade`, even
  though the fact itself was new rather than corroborating an existing claim). Confirmed via a direct `jq`
  read of the item's grown `sources` (4, up from 2) and new `updates` entry, and a parse check on all six
  touched data files (items, held, state, source_ledger, sources, candidates). `bun run build` was not
  attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~10.5h gap, unfiltered full source list (2026-12-06, third)

- 2026-12-06-H: WebFetch cannot render individual Bluesky author-profile pages (`bsky.app/profile/<handle>`)
  for the signals pass: it returns a generic "I don't have access to social media" refusal instead of post
  content for all 7 handles tried this run (josef-aschbacher, marco-langbroek, jeff-foust,
  spacepolicyonline, anatoly-zak, andrew-jones, andrew-parsonson), even though the harvester's Bluesky
  *keyword-search* queue entries (which hit a different, working API path) render fine with real post text.
  The 5 non-Bluesky fetchable legs (site/newsletter type: JSR, SpacePolicyOnline, European Spaceflight,
  Aviation Week author page, Main Engine Cut Off) all returned real, correctly-dated content. Until a
  working Bluesky author-feed rendering is found, treat the Bluesky-profile fetchable legs as a soft
  failure like a dead source for this leg (still "checked", just expect no usable content) rather than
  re-trying the same WebFetch approach every sweep.
- 2026-12-06-I: A near-total-junk ~70-candidate queue (SpaceX/Tesla merger stock chatter, China-ASAT/Golden-
  Dome reaction pieces, a wall of OneWeb-21/NROL launch-schedule bots) yielded nothing of its own; the only
  two genuine finds came from the open-web discovery pass past the queue entirely: SpaceX president Gwynne
  Shotwell's on-record Reagan National Defense Forum statement (Dec. 6) that Starlink has been misused in
  military kill chains and that traffic belongs on Starshield, sourced only to financial/blog-tier outlets
  (Benzinga, FourWeekMBA, KuCoin News) despite the newsworthiness, since no SpaceNews/Breaking
  Defense/Defense News piece on it could be found after several targeted searches, correctly scored
  `informal` base + `corroboration_2plus` to SNR 2, `notable` impact; and Nvidia's own Dec. 1 Kyber Galaxy
  hardware reveal (72 Rubin GPUs/36 Vera CPUs, solar-powered, 2027 launch) for SpaceX's Starmind satellites,
  folded into the existing Nov. 25 Starmind FCC item as a no-bump attach. Nvidia has no registry profile, so
  `nvidianews.nvidia.com` failed the anti-spoof `first_party` check (no registered domain to verify against)
  and had to be reclassified `wire_pr`; a self-hosted corporate newsroom release for an unregistered actor is
  not first-party-verifiable by the gate, use `wire_pr` for it. A dozen other leads (ICEYE/Avio, Common
  Space/Satellogic, Northrop/SpaceX Antares help, Stoke Space SEC filing, Astrobase, Iridium NTN Direct, NASA
  CLD deadline extension, Hanwha SAR signed-contract pickup) all traced to stories already published Nov.
  10-29 or Dec. 1-4, now recirculating via content-farm sites (basenor.com, wisevoter.com crediting Benzinga,
  shattered.io) or stock-blog recaps reusing a current-dated URL slug, extending the standing stale-
  recirculation pattern (2026-12-06-F and peers).
- 2026-12-06-J: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the Shotwell item shared
  company SpaceX and category `geopolitical` with the existing Nov. 29 "SpaceX denies Iran Starlink use"
  item inside 7 days, the standing same-company-plus-category dedup false positive) and a second attempt for
  one tagline at 166 chars; merged cleanly on the third attempt ("merged 2 new, 1 updated, 0 held"), 1461
  items up from 1459. Confirmed via a direct `jq` read of both new items' `snr`/`snr_trace`/`category`/
  `impact` fields and the Starmind item's grown `sources` (11, up from 9) and `updates` (6, up from 5), plus
  a parse check on all seven touched data files (items, held, state, source_ledger, sources, candidates,
  registry-candidates); held and registry-candidates were untouched (no held entries; neither new item's
  company, SpaceX or DLR, had a registry profile with a like-for-like crossfeed metric this run). Signals
  pass covered 12 of 17 fetchable channels; discovery pass ran a 12-query matrix covering the full required
  coverage plus several targeted verification searches. `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~1h gap, unfiltered full source list (2026-12-06, fourth)

- 2026-12-06-K: Self-caught process bug, the 2026-07-05-J/2026-12-05-L pattern recurring in a new shape:
  piping a dedup grep for "satsure" through `head -10` to stay within output limits silently cut off the
  match list before it reached the already-published Nov. 20 `2026-11-20-satsure-antariksh-vc-fund-7m`
  item (its headline doesn't start with "SatSure wins", so the matching lines sat past the 10-line
  budget), and the first draft treated a discovery-pass SatSure Series B lead as a brand-new item;
  `finalize-sweep.ts` caught the same-event collision on the first attempt and named the existing id
  directly in its rejection message, which is the only reason it didn't ship as a duplicate. When a
  dedup grep against `items.json` is piped through `head` to manage output size, treat a truncated
  result as inconclusive, not as "not found" — rerun without a line cap (or grep a more specific phrase)
  before concluding a story is new.
- 2026-12-06-L: WebFetch on `bsky.app/profile/<handle>` for the signals pass returned real, correctly-
  dated post content this run (Josef Aschbacher, Marco Langbroek, Andrew Jones, Andrew Parsonson all
  rendered via the public `getAuthorFeed` API URL, not the bare profile URL), confirming the
  2026-12-03-A/2026-12-05-O workaround still holds; the bare profile URL itself was not re-tested. All
  four accounts' newest posts predated this run's ~1h gap.
  A near-total-junk queue (SpaceX/Tesla merger stock-reaction spam, launch-schedule bots, a stale
  AZSPACE "Dier-6/Dier-11" recap of the already-published Dec. 2 Haidian-1 item under translated
  component names) yielded nothing of its own. Two queue-adjacent leads chased via WebSearch both
  resolved to already-published facts: an Ars Technica Rocket Report's "Amazon shores up launch
  capacity" item recapped the already-published Nov. 24 Ariane 6/Falcon 9 reallocation story, and a
  Google News "Feds approve SpaceX's data center in space" piece was the already-published Nov. 25
  Starmind FCC item. A genuinely new find, Tesla's Starlink Mini holiday email bundle (Electrek lead,
  TeslaNorth independent corroboration with a different quote), published cleanly at SNR 4 noise; a
  Stoke Space Dec. 1 SEC Form D filing ($1.13B sold of a $1.3B target, 66 investors) folded into the
  existing Sept. 8 Series E item as a no-bump official_record attach, holding at its first-party ceiling
  of 5.
- 2026-12-06-M: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the SatSure same-event
  collision above); merged cleanly on the second attempt, after converting it to a no-bump attach on the
  existing item, ("merged 1 new, 2 updated, 0 held"), 1462 items up from 1461. Confirmed via a direct
  `jq` read of the new Tesla/Starlink item's `snr`/`snr_trace`/`category`/`impact` fields (SNR 4: trade
  base 3 plus `corroboration_2plus`) and both updated items' grown `sources` (SatSure: 3, up from 2;
  Stoke Space: 6, up from 5) and `updates` (both: 2, up from 1) arrays, plus a `jq empty` parse check on
  all seven touched data files (items, held, state, source_ledger, sources, candidates,
  registry-candidates); held and registry-candidates were untouched (no held entries; neither item's
  companies had a registry profile with a like-for-like crossfeed metric this run). Signals pass covered
  6 of 17 fetchable channels (no X handles searched, narrow gap); discovery pass ran a 9-query matrix.
  `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.
