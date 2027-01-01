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

## Narrow re-check, ~7.3h gap, unfiltered full source list (2026-12-07)

- 2026-12-07-A: Querying the Bluesky public `getAuthorFeed` API with `actor=jfoust.bsky.social` (Jeff Foust's
  listed handle in signals.json) returned posts attributed to `spacenewsinc.bsky.social` instead, all genuine
  SpaceNews trade headlines (Amazon/New Glenn, Tianwen-2, Starmind astronomer pushback) but not Foust's own
  account; treated the result as a soft handle-resolution quirk rather than Foust's actual feed, used the
  headlines only as leads to check against items.json rather than as attributed Foust posts, and would not
  float them as his own on-record statements. Worth rechecking the handle next run before trusting the
  attribution.
- 2026-12-07-B: A near-total-junk ~30-candidate queue (SpaceX/Tesla-merger stock-analyst chatter, OneWeb-21/
  Starlink launch-schedule bots, two off-topic Futurism pieces) yielded nothing of its own. The signals pass
  and an 8-query discovery matrix surfaced several real-looking leads that all traced to already-published
  stories once checked directly: Google News redirects recirculating ESA's 2015 CleanSat page and the already-
  published Sept. 10 ESA/ISRO cooperation extension as if new; a Teslarati "SpaceX's blunt message to FAA"
  piece and a SpaceNews "astronomers push back on Starmind" piece that were the same Dec. 6 Reagan Forum speech
  and the already-exhaustively-sourced Starmind astronomer criticism, respectively; Kepler's $430M Series D,
  Stoke Space's Series E, SatSure's Series B, CAS Space's first sea launch, Hisdesat's Spain contract, the FCC
  reciprocity NPRM, and Orbex's insolvency all already published (Orbex's WebSearch hit was literally from
  February). The two genuine finds were a new on-record Shotwell FAA quote from the same Reagan Forum speech
  (Teslarati, not in the existing item) and ISRO's newly reported January 2027 PSLV return-to-flight target
  (Bloomberg via Business Today), both folded in as no-bump attaches.
- 2026-12-07-C: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new, 2 updated,
  0 held"), 1462 items unchanged. Confirmed via a direct `jq` read of both updated items' grown `secondary_urls`
  and `updates` arrays (Shotwell item: 3 secondary URLs up from 2; ISRO PSLV item: 1 secondary URL up from 0)
  with `snr` unchanged on both, the sweep log's three unrelated persistence-bump `snr_movements` entries, and a
  `jq empty` parse check on all six touched data files (items, state, held, source_ledger, sources,
  candidates); held was untouched (no held entries this run). Signals pass covered 12 of 17 fetchable channels;
  discovery pass ran an 8-query matrix covering the full required coverage. `bun run build` was not attempted,
  per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~4.5h gap, unfiltered full source list (2026-12-07, second)

- 2026-12-07-D: SpaceX's own Nov. 25 commitment to drop one Class A share into every active "Trump Account"
  (plus a matching Musk personal share, a federal children's-savings program) was never drafted by any prior
  sweep despite the queue surfacing follow-up coverage of Musk's Dec. 6 "within a week" distribution-timing
  remark; judged out of scope again here, same test as the Thiel 13F/CalPERS-Grain investor-position
  precedents (2026-11-14-K/2026-12-01-D region): a philanthropic equity gift tied to a political savings
  program has no stated transaction terms, acquirer, or market-access change for SpaceX itself, so it fails
  the "director acts on this" test even though it is a genuine SpaceX corporate action with real dollar
  exposure. Worth trusting this read on sight if the story keeps resurfacing rather than re-deriving it.
- 2026-12-07-E: A Spire Global "awarded $33.2M NOAA task order" story recirculated widely because the task
  order's two-year performance PERIOD begins Dec. 1, 2026, but the press release itself is dated Sept. 22,
  2026; the ir.spire.com release's own publish timestamp (not the task-order start date in the body text) is
  what exposed the five-month staleness. Worth checking a contract story's stated effective/start date against
  its actual publish date whenever they're both present and differ, not just the headline's apparent freshness.
- 2026-12-07-F: Two Chinese state outlets (china.org.cn and People's Daily Online/en.people.cn) carried the
  CNSA reusable-rocket-standards story under the IDENTICAL headline ("China launches standards system for
  reusable carrier rockets"), a same-wire-dispatch tell; used only the People's Daily copy and treated both as
  one corroboration unit rather than stacking them, while China Daily's own differently-headlined, independently
  bylined piece and The Paper's (澎湃新闻) separate Chinese-language writeup counted as the two genuinely distinct
  corroborating legs. `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 1 new, 0
  updated, 0 held"), 1463 items up from 1462. Confirmed via a direct `jq` read of the new item's `snr`/
  `snr_trace`/`category`/`impact` fields (SNR 4: mainstream base 3 plus `corroboration_2plus`) and a parse
  check on all five touched data files (items, state, source_ledger, sources, candidates); held and
  registry-candidates were untouched (no held entries; the item named no tracked company or registry entity).
  Signals pass covered 10 of 17 fetchable channels (rotated out 3 months-stale bluesky legs plus 3 legs
  duplicating this run's own harvester feed fetches); discovery pass ran an 8-query matrix. `bun run build` was
  not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~11.9h gap, unfiltered full source list (2026-12-07, third)

- 2026-12-07-G: Two major, unrelated same-day stories broke simultaneously and both traced cleanly through
  official filings: Blue Origin's first-ever outside funding round ($10B Series A, $140B valuation, Coatue
  and Bezos co-leading, Amazon/Nvidia/OpenAI participating) and SpaceX/Tesla's formal termination of their
  merger talks, confirmed via Tesla's own Dec. 7 SEC 8-K ("unable to reach agreement on the terms...with
  respect to valuation") rather than any of the many secondary writeups. Followed the 2026-12-05-N precedent
  of switching a living-document item's `source_url` to the dispositive SEC filing via the upgrade path
  without a `rescore` block; `snr_trace.base` stays pinned to the original lead's class either way (confirmed
  by re-reading the GPU-financing item's own trace), so the upgrade is cosmetic for the score, just the more
  authoritative link. blueorigin.com's own newsroom 429'd on three separate attempts across the run; published
  off three independent secondary outlets (Reuters/Investing.com, Silicon Republic, The Next Web) instead of
  holding for an unfetchable first-party page.
- 2026-12-07-H: A Zak bluesky post claiming Russia's new crew-vehicle (PTK, ex-Orel) helicopter drop test
  ended in an unofficial, uncorroborated "fatal crash" from a parachute failure was directly contradicted by
  TASS's and Bloomberg's own Roscosmos-sourced accounts of the same Dec. 7 test, both describing successful,
  on-plan progress through a new testing phase with no failure mentioned; left undrafted both for the
  contradicted claim and because the program itself (a pure Roscosmos crew vehicle with no named commercial
  contractor or market angle) fails the human-spaceflight scope test regardless. Worth remembering that an
  official state-media account explicitly describing a test as successful outweighs an "unofficial sources"
  claim of failure on the same event, even from an otherwise-reliable signals channel.
- 2026-12-07-I: Oklo's own newsroom page (oklo.com) classed `trade`, not `first_party`, since neither Oklo
  nor Zeno Power has a registry organization profile for the anti-spoof domain check to verify against,
  extending the standing unregistered-actor pattern (Kratos, Caltech, NTT, Nvidia) to a first-party-shaped
  nuclear-isotope supply announcement.
- 2026-12-07-J: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 3 new, 3 updated,
  0 held"), 1466 items up from 1463. Confirmed via a direct `jq` read of all three new items'
  `snr`/`category`/`impact` fields (Blue Origin funding: SNR 4 major financial; OneWeb 21 launch: SNR 4 noise
  launch; Zeno/Oklo: SNR 4 notable contract) and all three updated items' grown `sources`/`updates` arrays
  (SpaceX/Tesla merger: 20 sources/11 updates; Vantor/Shiyan-33: 3 sources/1 update; Starmind FCC: 12
  sources/7 updates), the registry-candidates queue's two new `null_fill` proposals for Blue Origin's
  `funding_latest`/`valuation_latest`, and a `jq empty` parse check on all seven touched data files (items,
  state, held, source_ledger, sources, candidates, registry-candidates); held was untouched (1 pre-existing
  entry, unchanged). Signals pass covered 10 of 17 fetchable channels; discovery pass ran a 6-query matrix
  covering the full required coverage. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md
  procedure update.

## Narrow re-check, ~11.75h gap, unfiltered full source list (2026-12-08)

- 2026-12-08-A: A near-total-junk ~140-candidate queue (overwhelmingly Tesla/SpaceX merger-termination
  rehash across dozens of outlets, already fully captured by the prior same-day sweep's Dec. 7 update)
  yielded nothing of its own; all five genuine finds came from the signals pass or open-web discovery.
  Andrew Parsonson's bluesky post on ESA's proposed EUR260M ministerial ask (part of a EUR9B program to
  launch European astronauts independently by 2036) was the sweep's biggest find, chased to
  europeanspaceflight.com and orbital-wire.com for the full figures and named Neuenschwander/Aschbacher
  quotes; neither source is in sources.json yet, worth adding orbital-wire.com as a candidate feed given
  it has now independently broken or corroborated two genuine stories in one sweep (this and the SatVu/
  Space42 pieces below).
- 2026-12-08-B: SatVu (HotSat-3 first-light imagery) and Space42 (an Amazon Leo UAE broadband reseller
  deal) were both brand-new companies to the feed with no registry entity; both press-style write-ups
  classed `trade` (Via Satellite, SatNews) rather than `first_party` per the standing no-registry-host
  workaround. The Space42/Amazon Leo partnership collided with the existing Dec. 2 Allegiant/Amazon Leo
  in-flight-Wi-Fi item on company+category (`partnership`) alone; one `dedup_distinct` entry (different
  customer, different market) cleared it on the first attempt.
- 2026-12-08-C: A India RISAT-1 uncontrolled-reentry story (14 years in orbit, decommissioned SAR
  satellite) had no mainstream Indian outlet (Times of India, Hindu, ANI) coverage on a dedicated search;
  only low-tier aggregator sites (GKToday, Startuppedia) carried it, with genuinely different reentry
  times from different tracking sources (Digantara vs. US Space Command/Space-Track) rather than a wire
  rewrite. Published anyway at an honest informal-tier SNR 2 per the standing weak-sourcing-is-not-a-hold
  rule, with both tracking claims attributed rather than picking one; this is the kind of orbital-safety
  incident CLAUDE.md requires to publish regardless of operator or sourcing tier.
- 2026-12-08-D: An Axios-exclusive "US moves to cut more rocket launch regs" story (two new FAA Part 450
  NPRMs: a ground-safety exemption for commercial sites on federal land, and narrowing debris
  population-exposure analysis to the public) had axios.com itself 403 on every direct-fetch attempt, and
  the first several mirrors found (politicalwire.com, khanlist.com, upstract.com) all explicitly credited
  Axios with no added detail or 403'd themselves; FlyingMag (an aviation trade outlet, independently
  written, with its own 217-operations-in-2025 baseline figure) and GSM Global News (an informal
  aggregator with a named Sean Duffy quote and the 217-of-329-worldwide figure) gave genuine,
  independently-reported corroboration once found via a second, more targeted search. Worth remembering
  an "Exclusive:" story's thin, Axios-crediting mirrors are not proof the story can't be independently
  corroborated; a second search for the regulatory mechanism itself (not the outlet's headline) found two
  real trade/informal sources that never mention Axios at all.
- 2026-12-08-E: Confirmed the signals-pass budget-rotation logic once more (2026-12-04-E and peers): of 17
  fetchable channels, dropped the three months-stale bluesky accounts (Caleb Henry, Tim Farrar, Eric
  Berger) plus Marcia Smith's and Andrew Parsonson's own-domain site/substack legs (both already in this
  run's harvester health block), leaving 10 checked individually; `jfoust.bsky.social`'s `getAuthorFeed`
  again resolved to `spacenewsinc.bsky.social` posts, not Jeff Foust's own account, extending 2026-12-07-A.
  Anatoly Zak's Dec. 7 claim of a fatal PTK helicopter-drop-test crash (already flagged contradicted by
  TASS/Roscosmos official accounts per 2026-12-07-H) was re-surfaced in his feed but correctly left
  undrafted a second time rather than re-litigated.
- 2026-12-08-F: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 5 new, 2
  updated, 0 held"), 1471 items up from 1466. Confirmed via a direct `jq` read of all five new items'
  `snr`/`category`/`impact` fields (ESA crew-launch: SNR 4 notable; SatVu: SNR 4 noise; Space42/Amazon
  Leo: SNR 4 notable; RISAT-1: SNR 2 noise; FAA Part 450: SNR 4 notable) and both updated items' grown
  `sources`/`updates` arrays (Kazakhstan EO constellation: 6 sources/3 updates; SpaceX SDN Backbone: 5
  sources/2 updates), plus a `jq empty` parse check on all seven touched data files (items, state,
  source_ledger, sources, candidates, held, registry-candidates); held was untouched (1 pre-existing
  entry, unchanged; no new held entries, no crossfeed facts on any of the five new items). `bun run build`
  was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~11.75h gap, unfiltered full source list (2026-12-08, second)

- 2026-12-08-G: Vantor's own `vantor.com` blog (first-party, already in sources.json) carried a Dec. 8
  "Space Sentry" product-launch press release that doubled as new, dateable enrichment of the standing
  Shiyan-33 saga (an Aug. 23 image sequence showing only one of two radar reflectors deployed, plus
  separate open-payload-bay imagery of a different Chinese spaceplane); drafted the product launch as
  its own new item (company's own action, distinct event from the Dec. 4 third-party-imagery item) while
  also attaching the Shiyan-33-specific fact to the existing item as a no-bump update. A WebSearch
  synthesis claimed this exact product had an earlier Aug. 23, 2026 launch date; the direct fetch of the
  actual press release said plainly "this is a new product launch" today, confirming the standing
  trust-the-direct-fetch-over-search-synthesis rule applies to a product's own claimed launch date, not
  just quoted figures.
- 2026-12-08-H: China's Ministry of National Defense (spokesperson Jiang Bin) issued an on-record denial
  ("oppose any attempts to baselessly hype up the so-called 'China space threat'") of the Oct. Shiyan-33
  weapons-test reporting, via Xinhua; folded into the existing item as a no-bump copy update rather than
  held or left out, since CLAUDE.md requires attributing the actor's own on-record response once it
  exists. Classed Xinhua `mainstream`, not `official_record`, consistent with the 2026-12-05-M
  state-media-fact-of-record precedent (the spokesperson statement is a fact of record that China said
  this, not a claim about satellite capability itself).
- 2026-12-08-I: Marco Langbroek's (TU Delft, signals.json whitelisted, verified_active Bluesky) own post
  questioning the anti-ballistic-missile reading of the Shiyan-33 test on pure orbital-geometry grounds
  was usable as a direct Bluesky post (not his blog, which 404'd on a guessed URL); fetching the author
  feed's raw JSON gave the exact post URI/rkey needed for a citable permalink even though the summarized
  feed view only showed text and timestamp.
- 2026-12-08-J: An India PIB "Strengthening India's Space Sovereignty" Google News hit (fresh-looking
  Dec. 8 timestamp) traced via search to a near-identical superkalam.com current-affairs writeup dated
  15-08-2026; left undrafted as stale recirculation of August statistics, extending the
  current-dated-URL-recaps-old-content pattern (2026-12-06-F and peers) to an Indian government press
  release rather than a stock-blog or content-farm post.
- 2026-12-08-K: A Bloomberg "SpaceX, Blue Origin Are Tapping Supercooled LNG for Rocket Fuel" piece was
  left undrafted as an evergreen trend/explainer (fuel-chemistry background, aggregate consumption
  projections) with no single dateable transaction or filing in the retrievable summary, consistent with
  the standing evergreen-explainer exclusion; a Craft Prospect SpaceNews "product portfolio" piece was
  excluded on the same ground (direct fetch confirmed "no specific contracts, funding amounts, or dated
  product launches").
- 2026-12-08-L: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (`draft.coverage` must
  list category values like "product"/"financial", not tag values like "eo"); merged cleanly on the
  second attempt ("merged 3 new, 1 updated, 0 held"), 1474 items up from 1471. Confirmed via a direct
  read of all three new items' `snr`/`category`/`impact` fields (Vantor Space Sentry: SNR 5 notable
  product; EarthDaily Ukraine: SNR 5 notable product; ArianeGroup/LFI: SNR 4 noise financial) and the
  Shiyan-33 item's grown `sources` (6, up from 3) and `updates` (2, up from 1) arrays. Signals pass
  covered 7 of 17 fetchable channels; discovery pass ran an 8-query matrix. `bun run build` was not
  attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~11.8h gap, unfiltered full source list (2026-12-09)

- 2026-12-09-A: A near-total-junk ~101-candidate queue (dominated by dozens of Google News hits
  rehashing the Tesla/SpaceX merger-termination fallout plus bot-shaped Bluesky "spacex launch"
  search accounts) yielded almost nothing of its own; nearly every genuine find came from the signals
  pass (SpacePolicyOnline's own bluesky feed surfaced the NASA-Italy lunar habitat signing, the NASA
  Authorization Act, and the Gateway-redirect CR same day) or from chasing a single Via Satellite
  publish run that landed four distinct government/defense stories (Honeywell/OneWeb, Elveo/SES,
  NATO DIANA, Viasat Australia) within the same hour on 2026-12-08.
- 2026-12-09-B: Two queue/discovery leads turned out to be stale recirculation rather than news and
  were correctly left undrafted after a direct-fetch check: an Indian "Isro to outsource assembly...
  30 satellites" Times of India piece traced to a tender notice originally published 18.06.2026 (six
  months old); a Kazakhstan "launch three satellites" Kursiv piece repeated September's KazEOSat-MR
  reporting almost verbatim, down to the same Kozhayev "if you only buy technologies..." quote.
  Confirms the current-dated-URL-recaps-old-content pattern (2026-12-06-F, 2026-12-08-J) generalizes to
  government-tender and quote-level recaps, not just blog-style content farms; worth diffing a napping
  story's quotes against an existing item before trusting a fresh-looking date.
- 2026-12-09-C: A WebSearch synthesis asserted a specific Dec. 9 Starlink/Kinetica-1 200-meter near-miss
  and a "mid-December" Starlink debris-producing anomaly, both with oddly precise figures for events
  that would postdate the sweep itself; direct WebFetch of the two cited sources (spaceanddefense.io,
  pottingshed.org) 403'd/404'd, so both leads were left undrafted as unverifiable rather than published
  on search-tool synthesis alone. A reminder that a WebSearch summary can produce confident, specific
  claims (exact distances, exact dates) that are not actually anchored in a fetchable source; the
  direct-fetch-over-search-synthesis rule (2026-12-08-G) extends to discarding a claim entirely when
  the fetch fails, not just to preferring the fetch when it succeeds.
- 2026-12-09-D: Six of eleven new items triggered the same-company/same-category 7-day dedup heuristic
  against unrelated SpaceX stories (a Starship-to-Florida logistics item flagged against five other
  SpaceX/launch items; an NRECA/BEAD regulatory letter flagged against three other SpaceX/regulatory
  items; a Vantor Shenlong-imagery item flagged against the existing Vantor/Shiyan-33 imagery item).
  All were genuinely distinct events and cleared on the first `dedup_distinct` attestation; the
  heuristic is coarse by design (shared company + category + window, not shared topic) and throws this
  many false positives whenever one prolific actor (SpaceX) or one prolific imagery vendor (Vantor)
  has several unrelated stories moving in the same week.
- 2026-12-09-E: `explainer.tagline` has a hard 140-char gate enforced by `finalize-sweep.ts` (CLAUDE.md
  says "max ~140" but the code does not round up); 9 of 11 drafted taglines needed tightening after the
  first rejection, several more than once. Worth drafting taglines short on the first pass (aim for
  ~120 chars) rather than writing a natural sentence and trimming after a rejection.
- 2026-12-09-F: `bun scripts/finalize-sweep.ts` rejected the first draft twice (tagline length, then
  six missing `dedup_distinct` attestations) before merging cleanly on the third attempt ("merged 11
  new, 1 updated, 0 held"), 1485 items up from 1474. Confirmed via a direct `jq` read of all eleven new
  items' `snr`/`category`/`impact` fields and the Starmind item's grown `sources` (14, up from 11) and
  `updates` (8, up from 7) arrays, plus a `jq empty` parse check on all touched data files (items,
  state, source_ledger, sources, candidates); held and registry-candidates were untouched (no held
  entries, no crossfeed facts attested on any of the eleven items: none stated an organization-vitals
  or registry-metric fact, only program/contract narrative). `bun scripts/check-feed.ts` required
  interactive approval not available in this run and was skipped; `bun run build` was not attempted,
  per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~2.4 day gap, unfiltered full source list (2026-12-11)

- 2026-12-11-A: Process bug in `finalize-sweep.ts` itself (not an agent mistake): submitting TWO
  separate `updates[]` entries against the SAME existing item id in one draft (one per attach, each
  with its own note) silently drops the FIRST entry's changelog note from the item's `updates[]` array.
  Both attaches' sources still land correctly (the source list grows by both), but `merged.updates`
  is built from `current.updates` (the on-disk array re-read fresh on each `draft.updates.forEach`
  iteration), not from the already-patched `base` used for sources/score, so the second iteration's
  push overwrites the first iteration's logged note entirely. Confirmed on the ICEYE/Avio item (two
  updates submitted: CONSOB filing note, then Leonardo stake-increase note; both sources attached,
  but only the Leonardo note appears in `updates[]`, now length 3 instead of the expected 4). Fix for
  future sweeps: when an item needs more than one dated development added in the same draft, combine
  them into ONE `updates[]` entry with a single note covering both and an `attach` array carrying all
  the new sources, rather than splitting into multiple entries against the same id.
- 2026-12-11-B: A ~320-candidate queue was almost entirely Tesla/SpaceX merger-termination stock
  chatter, SpaceX Arizona AI-data-center zoning coverage (out of scope: terrestrial data-center
  infrastructure, not a tracked space-economy event), and bot-shaped Bluesky "spacex launch" reposts;
  nearly all 18 genuine new items came from trade-press RSS (Payload, Via Satellite, European
  Spaceflight, SpaceflightNow, NASASpaceflight, SpaceNews) rather than the Google News or Bluesky
  search legs. Confirmed the Jeff Foust `jfoust.bsky.social` handle-resolution quirk (2026-12-07-A)
  persists: `getAuthorFeed` still returns `spacenewsinc.bsky.social` posts, not Foust's own.
- 2026-12-11-C: SpaceX's classified-launch cadence (NROL-53) collided with SEVEN other SpaceX+launch-
  category items inside the 7-day dedup window (NROL-132, two Starship/Starbase ground-logistics
  stories, an MDA/ICEYE rideshare, a Creotech-CEO commentary item, and the OneWeb-21 Eutelsat launch),
  all requiring individual `dedup_distinct` attestations; worth budgeting for this volume whenever a
  new SpaceX national-security launch lands in an already-busy SpaceX week. Separately, Amazon's new
  Relativity/Terran-R launch deal collided with the Dec. 3 Amazon/Blue-Origin New Glenn deal exactly at
  the edge of the window (7 days apart, same company "Amazon" + category "contract"); cleared with one
  `dedup_distinct` citing the different launch provider and vehicle.
- 2026-12-11-D: A SpaceSail/Telebras Brazil-delay story (Bloomberg, via an Investing.com mirror since
  bloomberg.com itself was not fetched) reported SpaceSail at "274 satellites in orbit" as of Nov. 3,
  very close to but not identical to the registry's existing canonical `sats_active_claimed` figure
  for Qianfan (236, GCAT, as of Nov. 5) and uncomfortably close to `sats_active_verified` (275,
  CelesTrak, machine-computed and never crossfed per the standing rule). Left the figure out of the
  crossfeed block entirely rather than attest `same_metric` either way on two numbers from different
  methodologies two days apart; a cleaner call than risking a false dispute-downgrade on an already-
  canonical field.
- 2026-12-11-E: `bun scripts/finalize-sweep.ts` rejected the first draft twice (a missed
  `dedup_distinct` on the Amazon/Relativity item against the Dec. 3 Blue Origin deal, then one
  `explainer.tagline` at 156 chars) before merging cleanly on the third attempt ("merged 18 new, 4
  updated, 0 held"), 1503 items up from 1485. Confirmed via a direct `jq` read of all 18 new items'
  `snr`/`category`/`impact` fields and all four updated items' grown `sources` arrays (ICEYE/Avio: 7,
  up from 5; Space Rider: 5, up from 3; Rassvet: 3, up from 2), the sweep log's three unrelated
  persistence-bump `snr_movements`, and a `jq empty` parse check on all seven touched data files
  (items, state, held, source_ledger, sources, candidates, registry-candidates); held was untouched (1
  pre-existing entry, unchanged), and no item's crossfeed carried a fact (several registry-matched
  companies, Planet Labs/Relativity Space/ArianeGroup/Rocket Lab/Impulse Space, none stated a
  crossfeedable organization-vitals figure). Signals pass covered 9 of 17 fetchable channels; discovery
  pass ran a 12-query matrix covering the full required coverage. `bun run build` was not attempted,
  per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~6h17m gap, unfiltered full source list (2026-12-11, fourth)

- 2026-12-11-F: `jfoust.bsky.social`'s `getAuthorFeed` resolved correctly to Jeff Foust's own posts this run
  (two genuinely his, including a Voyager 1 "frame sync" town-hall quote from project manager Suzanne Dodd),
  not `spacenewsinc.bsky.social`'s as in the 2026-12-07-A/2026-12-08-E quirk two sweeps running; treat the
  misresolution as intermittent, not a standing handle-mapping fault, and re-check the actual per-post author
  field each run rather than assuming either outcome.
- 2026-12-11-G: A bot-shaped account (`marsdailyreport.bsky.social`, mixing stock-ticker posts for space
  companies with off-topic filler) surfaced the sweep's biggest find, NASA ending the 25-year Mars Odyssey
  mission, a full sweep before any trade outlet's RSS feed carried it in this run's queue; worth not writing
  off an automated-looking account's feed on format alone when it's nominally space-adjacent.
- 2026-12-11-H: NASA's own mission blogs continue to bundle two distinct dateable facts in one post
  (`nasas-2001-mars-odyssey-ceases-operations-perseverance-returns-to-science`): Odyssey's end-of-mission
  and Perseverance's unrelated radio recovery. Drafted Odyssey as a new item and folded Perseverance's
  recovery into the existing Nov. 19 technical-issues item as a no-bump attach from the same URL; one
  first-party page can be the lead source for a new item and a corroboration attach for a different item in
  the same draft when it states two separate facts.
- 2026-12-11-I: A Texas Tribune Boca Chica park-sale update is syndicated near-verbatim by partner stations
  (WFAA, KXAN, KSAT, KRGV, TPR, San Antonio Current) crediting "The Texas Tribune" by name; none of these
  count as independent corroboration for an update attach, consistent with the standing wire-rewrite
  practice, extending it specifically to Tribune's own regional-partner redistribution model.
- 2026-12-11-J: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (one `explainer.tagline` at
  162 chars; a first trim only reached 144, still over, before a second trim to 128 cleared it); merged
  cleanly on the second submitted attempt ("merged 2 new, 5 updated, 0 held"), 1505 items up from 1503.
  Confirmed via a direct `jq` read of both new items'
  `snr`/`category`/`impact` fields (Gaofen-7 02: SNR 4, mainstream base plus aggregator corroboration,
  launch/noise; Mars Odyssey: SNR 5, first-party base, science/notable) and all five updated items' grown
  `sources`/`updates` arrays (Starlink/Ukraine: 110 sources/52 updates; Boca Chica: 9/6; Voyager 1: 5/1;
  Perseverance/Odyssey: 3/1; BEAD: 7/3), the sweep log's one unrelated persistence-bump `snr_movements`
  entry, and a `jq empty` parse check on all seven touched data files (items, state, held, source_ledger,
  sources, candidates, registry-candidates); held and registry-candidates were untouched (19 pre-existing
  held entries, unchanged; neither new item's company, CASC or NASA, had a registry profile with a
  like-for-like crossfeed metric this run). Signals pass covered 11 of 17 fetchable channels; discovery pass
  ran an 8-query matrix. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~5h gap, unfiltered full source list (2026-12-12)

- 2026-12-12-A: A near-total-junk 40-candidate queue (Boca Chica park-sale syndication rehash of the
  item's own same-day update, Starship/merger stock-analyst chatter, launch-preview Bluesky bots, a
  stale-resurfacing GSLV-F18/NVS-03 PIB page already published Oct. 30) yielded nothing of its own. The
  sweep's one genuine find came from chasing a Kyiv Post video analysis (Chuck Pfarrer, published Dec. 11)
  that named the "Daltonlars"/Daltons network and leader Beratcan Gökdemir behind the already-published
  Poland/Bulgaria/Lithuania Starlink arson items: that chase surfaced a genuinely new, well-corroborated,
  three-week-stale story the feed had entirely missed, Germany's BfV formally attributing the whole
  sabotage campaign to Russian intelligence direction (Bild, Nov. 28; independently confirmed by Euromaidan
  Press Nov. 29, Kyiv Independent Nov. 30, and an investigative YAC News piece Dec. 2). Published as its
  own new item (not an update to any of the three dated incident items, since the attribution report postdates
  all three by well over the 7-day/30-day matching windows) per the standing chase-a-stale-notable-gap rule
  (2026-07-08). The Kyiv Post video's own claim of "charges presented in Poland on December 7-8" could not be
  corroborated by any other source (YAC News's Dec. 2 piece still showed German extradition courts deciding)
  and was deliberately left out of the draft rather than risk an unverified claim.
- 2026-12-12-B: Two WebSearch leads looked dateably fresh but were confirmed stale once fetched directly: a
  SpaceNews "Second Starlink satellite suffers anomaly, generating debris" piece (search snippet implied
  "mid-December") was actually published March 30, 2026 about a Dec. 17, 2025 anomaly; a Satellogic "$18
  million contract" press release was dated May 26, 2026, not December. Extends the standing
  current-dated-search-recaps-old-content caution (2026-12-06-F and peers) to search-engine snippets on an
  otherwise-legitimate outlet/press-release page, not just content-mill recirculation.
- 2026-12-12-C: `bsky.app/profile/<handle>` pages still render as a bare JS shell on direct WebFetch (no
  posts); the `public.api.bsky.app/xrpc/app.bsky.feed.getAuthorFeed?actor=<handle>&limit=N` endpoint worked
  cleanly for all five accounts tried this run, continuing the standing practice (2026-11-13-P and peers) of
  using the API endpoint rather than the profile page. `jfoust.bsky.social` resolved correctly to Jeff
  Foust's own posts again this run (third time running correct per 2026-12-11-F), suggesting the
  2026-12-07-A/2026-12-08-E misresolution may have been a transient issue now resolved rather than a standing
  fault.
- 2026-12-12-D: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 1 new, 0
  updated, 0 held"), 1506 items up from 1505. Confirmed via a direct `jq` read of the new item's
  `snr`/`snr_trace`/`category`/`impact` fields (SNR 4: mainstream base 3 plus `corroboration_2plus` from 3
  distinct sources) and a `jq empty` parse check on all seven touched data files (items, held, state,
  source_ledger, sources, candidates, registry-candidates); held and registry-candidates were untouched (no
  held entries; the item named no registry-metric fact on SpaceX). Signals pass covered 6 of 17 fetchable
  channels (narrow gap, rotated out legs overlapping this run's own harvester feed fetches and months-stale
  accounts); discovery pass ran a 9-query matrix covering the full required coverage. `bun run build` was not
  attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~12h gap, unfiltered full source list (2026-12-12, second)

- 2026-12-12-E: Two of three genuine finds this run came from the signals pass's fetchable legs, not the
  queue or discoveryPass searches: Vivienne Machi's Aviation Week author page (a fetchable channel the
  harvester does not cover) surfaced the Dec. 9 Space Force Golden Dome interceptor-test story standalone,
  and Andrew Parsonson's own bluesky (distinct from his site/substack RSS the harvester already pulls)
  independently confirmed the Themis delay as a whitelist observer. Worth checking author-page/bluesky legs
  even in a near-total-junk queue; they found what ~100 queue entries and a 10-query discovery matrix did not.
- 2026-12-12-F: A WebSearch-surfaced "fresh" techspot.com Starlink/Kinetica-1 200m-near-miss lead, fetched via
  the `r.jina.ai` proxy (direct WebFetch 403'd), self-dated to December 12, **2025** in its own body text, a
  full year stale despite ranking as a top hit for a "December 2026" query. Extends the stale-content caution
  (2026-12-06-F, 2026-12-08-J, 2026-12-09-B, 2026-12-12-B) to a mainstream-shaped tech outlet, not just blogs
  or content farms, and matches the exact unverifiable claim already discarded in 2026-12-09-C; worth reading
  the fetched body's own dateline before trusting a query's apparent recency.
- 2026-12-12-G: africa.com's rewrite of TechAfrica News' Ethiopia ET-RSS2 assembly story explicitly named and
  linked techafricanews.com as its source twice; digitaleconomymag.com carried the identical facts same-day.
  Confirms African tech-news sites commonly syndicate one original verbatim rather than reporting
  independently, so a same-day second hit from a different domain still needs a check for an explicit
  "per [original outlet]" citation before counting as corroboration.
- 2026-12-12-H: `WebFetch` on two `news.google.com/rss/articles/...` redirect URLs (British Airways Starlink,
  Ethiopia ET-RSS2) returned only a bare "Google News" header with no article text or redirect target both
  times; switching to WebSearch for the same story found the actual publisher pages directly. The documented
  redirect-then-fetch procedure (prompts/update-items.md) didn't resolve here; WebSearch is the reliable
  fallback when a Google News redirect URL itself won't render.
- 2026-12-12-I: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 3 new, 2 updated,
  0 held"), 1509 items up from 1506. Confirmed via a direct `jq` read of all three new items'
  `snr`/`category`/`impact` fields (British Airways Starlink: SNR 2 informal-corroborated, partnership/noise;
  Ethiopia ET-RSS2: SNR 2 trade with found_none penalty, constellation/notable; Space Force interceptor: SNR 4
  trade-corroborated, procurement/notable) and both updated items' `updates` arrays (Themis: a `copy`-kind
  entry resurfacing the confirmed delay; Pad 2 deluge: a `copy`-kind entry resurfacing the Booster 23
  resolution), plus a `jq empty` parse check on all seven touched data files (items, state, held,
  source_ledger, sources, candidates, registry-candidates); held was untouched (19 pre-existing entries,
  unchanged; no new held entries, no crossfeed facts attested on any of the three new items). Signals pass
  covered 7 of 17 fetchable channels; discovery pass ran a 10-query matrix covering the full required
  coverage. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~5h13m gap, unfiltered full source list (2026-12-12, third)

- 2026-12-12-J: A 52-candidate post-junk queue (dominated by Starship-booster-convoy photo spam, SpaceX/
  Tesla merger-termination stock chatter, bot-shaped Bluesky "spacex launch" accounts, evergreen ISRO
  interview pieces) yielded zero drafts of its own; a Google News "ESA commissions world's first space
  debris removal" hit (fresh-looking Dec. 11 timestamp) traced via WebSearch to ESA's actual Dec. 2019
  ClearSpace-1 contract-award press release, a six-year-stale resurfacing, extending the
  current-dated-search-recaps-old-content caution (2026-12-06-F and many peers) to ESA's own newsroom
  getting recirculated by Google News, not just blogs or content farms.
- 2026-12-12-K: Both genuine new items this run came from legs the queue never surfaced. NASA's own blog
  (first-party, SNR 5) announced a Northrop Grumman CASTOR 30B kick-stage development proposal for Orion,
  found only via a discovery-pass query after SpacePolicyOnline's bluesky feed flagged "NASA announced
  today..." same-day; the only other coverage found (orbital-wire.com) was confirmed, on a direct check, to
  be an AI-written rewrite of NASA's own release with no independent fact added, so the crawl landed
  `found_none` at no penalty (first-party lead). Separately, a discovery-pass "earth observation contract
  award" query surfaced ASI's Dec. 9 VHR satellite contract to Thales Alenia Space (Leonardo/Telespazio/OHB
  Italia subcontracting), reported only by Italian trade/financial outlets (AstroSpace.it, Teleborsa.it,
  MilanoFinanza.it via the `r.jina.ai` proxy after a direct 403) with no ASI or Thales Alenia Space first-
  party page found despite a targeted site: search on both domains; published dated on the actual Dec. 9
  event per the standing chase-a-notable-gap rule rather than today's discovery date.
- 2026-12-12-L: Karman Industries' $320M Series B (rocket-engine-inspired turbomachinery heat pumps for
  AI data centers, SpaceX/Rocket Lab/Tesla/Rivian alumni) was left undrafted despite ranking near the top
  of a funding-round discovery query: it is a terrestrial data-center cooling company, not a launch or
  satellite hardware maker, the same out-of-scope read as SpaceX's own Arizona AI-data-center stories;
  "rocket-inspired" branding alone does not pull a company into scope.
  Two same-company/category dedup collisions (NASA/human-spaceflight against the Dec. 8 NASA-Italy lunar
  habitat item; Leonardo/contract against the Dec. 4 Anduril/Leonardo HYDRA item) both cleared on the first
  submit with `dedup_distinct` attested up front rather than discovered via a rejection.
- 2026-12-12-M: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (a missing `dedup_distinct`
  on the NASA kick-stage item against the Dec. 8 NASA/Italy lunar-habitat item, same company plus category);
  merged cleanly on the second attempt ("merged 2 new, 1 updated, 0 held"), 1511 items up from 1509.
  Confirmed via a direct `jq` read of both new items' `snr`/`snr_trace`/`category`/`impact` fields (NASA/
  Northrop kick stage: SNR 5 first-party; ASI/Thales Alenia VHR: SNR 4, trade base plus
  `corroboration_2plus` from 3 distinct sources) and the Gateway/CR item's grown `sources` (5, up from 3)
  and `updates` (1) arrays, plus a `jq empty` parse check on all seven touched data files (items, held,
  state, source_ledger, sources, candidates, registry-candidates); held (19 entries) and registry-candidates
  (5 entries) were both unchanged (no held entries; neither new item attested a crossfeed fact despite both
  companies, Northrop Grumman and Thales Alenia Space, having registry organization profiles, since neither
  source stated an organization-vitals metric). Signals pass covered 10 of 17 fetchable channels; discovery
  pass ran an 8-query matrix covering the full required coverage. `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~6.4h gap, unfiltered full source list (2026-12-13)

- 2026-12-13-A: A 27-candidate near-total-junk queue (Starship Flight 16 static-fire preview spam, SpaceX
  Arizona data-center zoning photos, stale Tesla/SpaceX merger-odds recaps, a wall of launch-alert/FAA-notice
  Bluesky bots previewing not-yet-flown USSF-321/Starlink/Globalstar missions) yielded its one genuine find
  from a Google News: non-US space entry rather than a launch feed: a Times of India "kill weapon" rewrite
  traced to Lockheed Martin's own Dec. 10 release (self-funded exo-atmospheric kill vehicle, Rocket Lab's
  HASTE rocket, Wallops Island, Feb. 2027), corroborated by SpaceNews, Defense News, Defence Industry Europe,
  and Interesting Engineering. A WebFetch of a GlobeNewswire/Yahoo Finance republish of Rocket Lab's own
  matching release rendered a wrong year ("February 2026") and a fabricated HASTE expansion ("Hypersonic
  Air-breathing Scramjet Test Experiment"); both were caught and discarded only by cross-checking three
  further independent fetches (defence-industry.eu, stocktitan.net, thedefensenews.com) that agreed on
  "February 2027" and the real acronym (Hypersonic Accelerator Suborbital Test Electron). rocketlabcorp.com's
  own article page still 403's directly, consistent with the standing pattern; its release was never cited
  as a source since it was never actually fetched (only confirmed via secondary pickups).
- 2026-12-13-B: Both other genuine finds came from the signals pass, not the queue or discovery matrix.
  Vivienne Machi's Aviation Week author page (a fetchable channel the harvester does not cover) surfaced a
  Dec. 12 "Space Domain Awareness Upgrade Remains Pressing Need For USSF" trend piece whose one concrete,
  buried fact, French SSA company Look Up Space commissioning its second radar (Rehua, Tahiti) on Dec. 8,
  traced cleanly to the company's own lookupspace.com blog post plus SatNews and Tahiti Infos corroboration;
  classed the company's own blog `trade` rather than `first_party` since it has no registry organization
  profile for the anti-spoof domain check to verify against (the standing no-registry-host workaround).
  Separately, a discovery-pass "Japan space company" query surfaced Astroscale's own Dec. 8 ADRAS-J reentry
  release (first mission to closely inspect a large piece of debris, 15m approach, Dec. 8 reentry after an
  Oct. 13 disposal-ops conclusion), corroborated by a second outlet (cosmicherald.com) that added an ADRAS-J2
  contract figure (13.2 billion yen) correctly left out of the crossfeed block as belonging to a different,
  future mission rather than Astroscale's own org vitals.
- 2026-12-13-C: A WebSearch-surfaced "SpaceX near-collision with Chinese satellite, 200m, Dec. 12" result
  read as fresh (no year in the snippet) but a direct fetch via the `r.jina.ai` proxy (techspot.com 403's
  directly) showed the article's own byline dated Dec. 15, **2025**, describing a Dec. 12, 2025 event, one
  year stale to the exact day; this is the identical claim already discarded twice before (2026-12-09-C,
  2026-12-12-F) under a 2026-dated search snippet. Worth the reminder that this specific stale claim keeps
  resurfacing in search results without a year and needs the same direct-fetch-date check every time, not
  just a "looks familiar" pass.
- 2026-12-13-D: A WESH "SpaceX Starship booster arrives at Florida's Space Coast" queue entry (Google News
  redirect URL rendered a blank "Google News" header on direct WebFetch, per the standing pattern; WebSearch
  found the real wesh.com URL, which fetched cleanly) gave two new facts, confirmed arrival at Port Canaveral
  Dec. 12 and Musk's January target for Starship's first Florida launch, folded into the standing Dec. 4
  Booster 24 barge-transit item as a no-bump attach+patch rather than a new item (same continuing transit
  event).
- 2026-12-13-E: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 3 new, 1
  updated, 0 held"), 1514 items up from 1511. Confirmed via a direct `jq` read of all three new items'
  `snr`/`category`/`impact` fields (Lockheed/Rocket Lab HASTE: SNR 5 first-party, product/notable; Look Up
  Space Tahiti: SNR 4, trade base plus corroboration, product/notable; Astroscale ADRAS-J: SNR 5 first-party,
  product/notable) and the Booster 24 item's grown `sources` (5, up from 2) and `updates` (2, up from 1)
  arrays, plus a `jq empty` parse check on all seven touched data files (items, held, state, source_ledger,
  sources, candidates, registry-candidates); held (19 entries) and registry-candidates were both unchanged
  (no held entries; none of the three new items' companies, Lockheed Martin Space/Rocket Lab/Look Up
  Space/Astroscale, had a registry profile with a like-for-like crossfeed metric this run). Signals pass
  covered 10 of 17 fetchable channels; discovery pass ran a 10-query matrix covering the full required
  coverage. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~12h gap, unfiltered full source list (2026-12-13, second)

- 2026-12-13-F: A 92-candidate post-junk queue (Tesla/SpaceX merger-termination stock chatter dominating
  "Google News: launch", a wall of bot-shaped Bluesky "spacex launch" accounts, repetitive Starship
  booster-transit photo spam, a cluster of near-identical ISRO free-online-training press items) yielded
  nothing of its own. Both genuine new items came from legs outside the queue: Jeff Foust's and Andrew
  Jones's bluesky feeds both independently surfaced the same SpaceNews repost of Kazakhstan's Artemis
  Accords signing (confirmed first-party via NASA's own release), and a discovery-pass EO-contract query
  surfaced Hanwha Systems' K-DEX 2026 unveiling of a self-funded 64-satellite SAR constellation and orbital
  AI data center, dated to the Dec. 7 Korea Times/Seoul Economic Daily report rather than today.
- 2026-12-13-G: A WebFetch summarization of spaceflightnow.com's "rolls off at Kennedy" live-coverage page
  hallucinated wrong weekday-to-date mappings (claimed arrival "Saturday, Dec. 14" and rolloff "Sunday,
  Dec. 15" when today is Dec. 13); the harvester's own `raw_excerpt` for the same URL, read directly, gave
  the correct and internally consistent dates (arrived Saturday Dec. 12, rolling off Sunday Dec. 13),
  matching the already-published item's Dec. 12 Port Canaveral arrival. Extends the standing practice of
  trusting `raw_excerpt`/direct fetch over a WebFetch summary specifically to date arithmetic, not just
  quoted figures.
- 2026-12-13-H: A Guardian piece on PEER's NEPA petition against the Starmind FCC grant (new critic/legal
  angle, attorney Isabella Dietz quoted across several secondary aggregators) could not be verified against
  a directly fetched primary or mainstream page: theguardian.com is an unfetchable domain for this tool,
  and every alternate outlet found (qz.com, newsy-today.com, executivegov.com) 403'd on direct WebFetch.
  Left undrafted rather than attach a quote sourced only from WebSearch snippets; the existing Starmind item
  already carries eight prior critic-voice updates, so the marginal loss is small.
- 2026-12-13-I: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 2 new, 2
  updated, 0 held"), 1516 items up from 1514. Confirmed via a direct `jq` read of both new items'
  `snr`/`snr_trace`/`category`/`impact` fields (Kazakhstan/Artemis Accords: SNR 5 first-party NASA;
  Hanwha K-DEX: SNR 4, mainstream base plus `corroboration_2plus` from 3 distinct sources) and both updated
  items' last `updates` entries (Booster 24 Gigabay rollout; Ship 43 Flight 16 static-fire progress), plus a
  `jq empty` parse check on all seven touched data files (items, held, state, source_ledger, sources,
  candidates, registry-candidates); held (19 entries, unchanged) and registry-candidates (3 entries,
  unchanged) were both untouched (neither new item attested a crossfeed fact: no registry profile for
  Hanwha Systems/Hanwha Aerospace, and Kazakhstan named no companies). Signals pass covered 10 of 17
  fetchable channels; discovery pass ran an 8-query matrix covering the full required coverage. `bun run
  build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~4h50m gap, unfiltered full source list (2026-12-13, second)

- 2026-12-13-B: A widely-syndicated "Chinese spacecraft nearly slammed into a Starlink satellite" story
  (SlashGear, Tom's Hardware, DataCenterDynamics, Eurasian Times, Wonderful Engineering, all with
  current-looking December 2026 datelines) traced via a direct Gizmodo fetch to its own stated publish
  date of December 15, **2025**, a full year stale; several of these outlets further conflated it with a
  separate, genuinely-January-2026 SpaceX statement about lowering ~4,400 Starlink satellites from 550km
  to 480km (itself prompted by an unrelated Dec. 17, 2025 debris anomaly), producing a multi-site "current"
  narrative built entirely from two different year-old stories stitched together. Extends the standing
  current-dated-search-recaps-old-content caution (2026-12-06-F and many peers) to a case where multiple
  independent-looking outlets all got the same stale conflation wrong, not just one content-mill site;
  worth fetching the originating article directly (not just a search snippet) whenever a "near miss"
  or "debris" story's own cited figures (satellite counts, altitudes) match a previously-published item
  almost exactly.
- 2026-12-13-C: Confirmed the signals-pass budget-rotation logic again: of 17 fetchable channels, dropped
  Marcia Smith's and Andrew Parsonson's own-site legs (both duplicate this run's own harvester feed
  fetches of spacepolicyonline.com and europeanspaceflight.com) plus Caleb Henry/Tim Farrar/Eric Berger's
  bluesky legs (months-stale per 2026-12-08-E), leaving 12 checked individually; `jfoust.bsky.social`'s
  `getAuthorFeed` again resolved to `spacenewsinc.bsky.social`'s repost rather than Jeff Foust's own
  posts, continuing the intermittent pattern first flagged 2026-12-07-A (correct again on 2026-12-11-F and
  2026-12-12-C, wrong again here).
- 2026-12-13-D: The sweep's one genuine new item, NASA's Dec. 7 Roman Space Telescope first-images
  release, was found via the `Signals YouTube: Scott Manley` queue entry (his video pointed at NASA's own
  first-images page) rather than the discoveryPass or fetchable signals legs; chased and published dated
  on the actual Dec. 7 release date per the standing chase-a-notable-gap rule despite being 6 days stale
  relative to the window. Five separate discoveryPass leads that looked fresh on a WebSearch snippet (a
  Stoke Space SEC-filing funding update, ESA's Rome ministerial vote, the stale Kinetica-1/Starlink
  near-miss above, a KBR/USGS contract, and an ISRO 30-satellite assembly EOI) were all confirmed stale,
  not-yet-decided, or already-flagged-stale (2026-12-09-B) once fetched directly, rather than drafted on
  search-snippet recency alone.
- 2026-12-13-E: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 1 new, 1
  updated, 0 held"). Confirmed via a direct `jq` read of the new Roman Space Telescope item's
  `snr`/`snr_trace`/`category`/`impact` fields (SNR 5, first_party base from NASA's own page, no
  modifiers) and the Starship Florida item's patched headline and grown `sources` (6, up from 4) and
  `updates` (1) arrays, plus a `jq empty` parse check on all seven touched data files (items, held, state,
  source_ledger, sources, candidates, registry-candidates); held and registry-candidates were untouched
  (no held entries; the Roman Space Telescope item named no registry-metric fact, correctly noted rather
  than left silent). Signals pass covered 12 of 17 fetchable channels; discovery pass ran an 8-query
  matrix covering the full required coverage. `bun run build` was not attempted, per the 2026-09-09
  CLAUDE.md procedure update.

## Narrow re-check, ~6.8h gap, unfiltered full source list (2026-12-14)

- 2026-12-14-A: Two Launch Library queue candidates (Rocket Lab's Electron/BlackSky Gen-3 6, SpaceX's
  Falcon 9/Starlink Group 15-21) had a `published_at` timestamp inside this run's window and read as
  completed launches from the candidate title alone, but a direct Launch Library fetch of each entry's
  own URL showed both still "Go for Launch" with a future NET (Electron: Dec. 14, 12:00 UTC, hours after
  this run's `now`; the Starlink batch: Dec. 19). `published_at` on a Launch Library queue entry is the
  record's last-modified time, not the launch time; always fetch the entry's own URL to confirm actual
  flown/success status before drafting a Launch-Library-sourced candidate as a completed launch, not just
  trust the queue timestamp or title. Confirmed USSF-321 (SB-AMTI/TH-4) actually flew via Space.com and
  Spaceflight Now's own direct, already-fetched articles instead, and drafted only that one.
- 2026-12-14-B: A Skyroot/HEX20/Exolaunch/OhmSpace four-company partnership for Vikram-1's second orbital
  flight (carrying HEX20's NILA III and Skyroot's own SCOPE cubesat) read as a Dec. 14 launch in one
  WebSearch synthesis, but a direct search confirmed the Nov. 18 announcement names no launch date at all;
  left undrafted both as unflown and, being a month-old routine partnership announcement with no stated
  value, below the chase-a-notable-gap bar anyway.
- 2026-12-14-C: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 1 new, 1
  updated, 0 held"), 1518 items up from 1517. Confirmed via a direct `jq` read of the new USSF-321 item's
  `snr`/`snr_trace`/`category`/`impact` fields (SNR 4: mainstream base 3 plus `corroboration_2plus` from
  Space.com and Spaceflight Now) and the Starship Florida item's grown `sources` (7, up from 6) and
  `updates` (2, up from 1) arrays, plus a `jq empty` parse check on all seven touched data files (items,
  held, state, source_ledger, sources, candidates, registry-candidates); held was untouched (19
  pre-existing entries; no crossfeed fact on the new item, since the source's "130th Falcon 9 launch of
  2026" is a calendar-year count, not the registry's all-time `flights_total`). Signals pass covered 12 of
  17 fetchable channels; discovery pass ran a 9-query matrix covering the full required coverage. `bun run
  build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~12h gap, unfiltered full source list (2026-12-14, second)

- 2026-12-14-D: `finalize-sweep.ts`'s `host === base || host.endsWith("." + base)` anti-spoof rule means a
  subdomain of a registry-recorded website passes as `first_party` as long as it shares the registered
  APEX domain (www-prefix stripped): `investors.planet.com` matched Planet Labs' recorded
  `https://www.planet.com` (apex `planet.com`) and cleared as first-party on the first attempt, unlike the
  JAXA `global.jaxa.jp`/`www.jaxa.jp` case (2026-11-20-H) where neither host is a subdomain of the other.
  Worth checking whether a press-release subdomain shares the registry's apex domain before defaulting to
  `trade` on the no-registry-host/domain-mismatch precedents; it can still be a clean first-party hit.
- 2026-12-14-E: A near-total-junk queue (SpaceX/Tesla merger-termination stock chatter, Trump Account
  SpaceX-share-donation coverage, out of scope per the standing personal-philanthropy precedent) still
  yielded eight genuinely new items, split evenly between trade-press queue entries (Via Satellite's EMSA/
  Airbus/EUSI and AST SpaceMobile/AT&T pieces, European Spaceflight's IRIS2/Arianespace piece) and
  open-web discovery past thin queue headlines (the EU's 22nd Russia sanctions package naming Bureau 1440/
  Rassvet, Rocket Lab's $591M Viasat/Equatys bus order, ICEYE's own Tactical Access release, Planet's own
  Brazilian Federal Police renewal). The Rocket Lab/BlackSky Gen-3 #6 "confidential customer" launch
  resolved cleanly via Launch Library's own mission title ("Insight In Shining Armor (BlackSky Gen-3 6)"),
  the same aggregator-confirms-an-unannounced-payload pattern as prior Rocket Lab/BlackSky launches.
- 2026-12-14-F: The gate's coarse same-company+category+7-day dedup heuristic fired on company Rocket Lab
  (vs. the Dec 8 NASA/Impulse Space contract), company Viasat (vs. the Dec 8 Viasat/Australia SGS-E
  contract) for the Equatys item, and company Planet Labs (vs. the Dec 10 Europe defense deal) for the
  Brazil item; all three cleared with `dedup_distinct` on the first submit after a pre-draft `jq` scan of
  the trailing week by company+category, consistent with the standing prolific-actor pre-emption practice.
- 2026-12-14-G: `bun scripts/finalize-sweep.ts` rejected the first draft attempt on one tagline at 141
  chars (one over the limit); merged cleanly on the second attempt ("merged 8 new, 3 updated, 0 held"),
  1526 items up from 1518. Confirmed via a direct `jq` read of all eight new items' `snr`/`category`/
  `impact` fields (ICEYE and Planet/Brazil both SNR 5 first-party ceiling; the rest SNR 4 off
  `corroboration_2plus` or a `wire_pr` base) and all three updated items' grown `sources`/`updates` arrays
  (Rocket Lab/Iridium: 9 sources/5 updates; Boca Chica: 11 sources/7 updates; NASA/Italy: 5 sources/1
  update), plus a `jq empty` parse check on all seven touched data files (items, held, state,
  source_ledger, sources, candidates, registry-candidates); held was untouched (no held entries; none of
  the eight new items' companies had a registry profile with a like-for-like crossfeed metric this run).
  Signals pass covered 10 of 17 fetchable channels; discovery pass ran a 12-query matrix well beyond the
  8-query matrix requirement. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure
  update.

## Narrow re-check, ~9h19m gap, unfiltered full source list (2026-12-15)

- 2026-12-15-A: Before drafting an ESA Space Rider investigation-findings update sourced from Josef
  Aschbacher's Dec. 9-11 bluesky posts and a europeanspaceflight.com piece, a direct read of the standing
  `2026-10-20-esa-space-rider-drop-test-loss` item's own `updates[]` showed a prior sweep had already
  folded in the identical preliminary-findings facts (under-modeled parafoil loads, riser-line weakness, a
  2027 retest) on 2026-12-11, before this run's `lastSweep`. Caught only by reading the item's current copy
  before writing a patch, not by assuming a bluesky find restating a known program is automatically new;
  extends the standing diff-against-current-copy-not-just-updates-log practice (2026-11-14-M,
  2026-11-20-I) to a case where the fact was already fully captured, not just mis-filed.
- 2026-12-15-B: `eric-berger`'s bluesky handle (`sciguyspace.bsky.social`) resolved via the
  `getAuthorFeed` API to a feed of months-stale posts (newest indexed 2026-05-29) despite the handle
  itself being correct; the same intermittent misresolution pattern documented for `jfoust.bsky.social`
  (2026-12-07-A and peers) appears to affect other `fetchable` bluesky channels too, not just that one
  handle. Worth treating a suspiciously stale `getAuthorFeed` result as a possible API glitch rather than
  evidence the person has gone quiet, and retrying on a later sweep rather than writing them off.
- 2026-12-15-C: A Google-indexed Kubilius/SpaceX-dependency story (Anadolu Agency, Dec. 14, ahead of the
  Rome ESA ministerial) looked at first glance like a rehash of the standing Sept. 23
  `2026-09-23-eu-kubilius-ariane6-launch-rate-demand` item (same commissioner, same recycled Vega/Ariane
  cadence figures), but a direct fetch of the actual Dec. 14 AA.com.tr article (distinct URL/ID from the
  Sept. 23 one, which a WebSearch surfaced first) confirmed a genuinely new occasion: an ANSA interview
  ahead of a different conference, with new figures (70% of European satellites launch on SpaceX) and a
  new framing (tying the gap explicitly to SpaceX's own Starmind buildout). Drafted as a new item rather
  than an update, since the specific-event dedup window (7 days) was long past and this was a distinct
  statement, not a continuing single negotiation; needed two `dedup_distinct` entries (company SpaceX vs.
  the unrelated Space Force interceptor item, company ArianeGroup vs. the unrelated MaiaSpace contract
  item) purely on company+category overlap. A genuine `crawl: "found_none"` applied correctly even though
  several other outlets carried the same figures, because every one of them explicitly credited Anadolu
  Agency by name, consistent with the standing credits-the-original-outlet-by-name non-independence rule.
- 2026-12-15-D: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 4 new, 1
  updated, 0 held"), 1530 items up from 1526. Confirmed via a direct `jq` read of all four new items'
  `snr`/`category`/`impact` fields (Germany/BST/Reflex Aerospace: SNR 4, mainstream base plus
  `corroboration_2plus`; Katalyst/Space Force: SNR 4, trade base plus `corroboration_2plus`; Virgin
  Galactic/Abu Dhabi: SNR 5, official_record ceiling via the actual sec.gov 8-K, not a third-party filing
  mirror; Kubilius: SNR 2, mainstream base minus `corroboration_none`) and the Starship Flight 15 item's
  grown `sources` (21, up from 17) and `updates` (7, up from 6) arrays, plus a `jq empty` parse check on
  all seven touched data files (items, held, state, source_ledger, sources, candidates,
  registry-candidates); held was untouched (no held entries; none of the four new items' companies had a
  registry profile with a like-for-like crossfeed metric, confirmed by checking `src/data/registry` before
  attesting rather than after a rejection). Signals pass covered 12 of 17 fetchable channels; discovery
  pass ran a 7-query matrix covering the full required coverage. `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~2h14m gap, unfiltered full source list (2026-12-15, second)

- 2026-12-15-E: An 18-candidate near-total-junk queue (SpaceX stock-reaction/Goldman-Sachs-upside pieces, a
  Trump-Account stock-gift story, a Grok/xAI child-sexual-abuse-image MDL consolidation against "SpaceX
  Super Intelligence Corp" correctly left out as a terrestrial-AI legal matter rather than a space-business
  event, and several bot-shaped Bluesky posts) yielded nothing of its own; every lead traced to an
  already-published item (the Nov. 25 Starmind 1M-satellite FCC authorization, the Nov. 6 AST
  SpaceMobile/Firefly Blacklift deal, the standing Boca Chica park-sale saga) once chased past the headline.
  `www.spacex.com/launches/starship-flight-16/` still renders as a bare "SpaceX" JS shell on direct WebFetch,
  continuing the standing 2026-07-05-I dead pattern for spacex.com.
- 2026-12-15-F: SpacePolicyOnline's bluesky post citing "per its website" that SpaceX now targets Dec. 20 for
  Flight 16 (first double-catch attempt, 24 Starlink V3 satellites) gave a clean path to a `whitelist`/
  `observer` floor on the standing Pad 2 deluge item (SNR 1 to 4) without ever needing x.com or spacex.com
  to pass anti-spoof directly: Marcia Smith (signals.json whitelist "yes", verified_active bluesky) reporting
  a third party's on-the-record statement earns the observer floor on her own channel's URL, sidestepping
  the fact that x.com's host never matches a registry website and spacex.com itself won't render. A `rescore`
  that adds a whitelist-floor source must restate the item's FULL prior source list (not just the new
  attachments) since `rescore.sources` wholesale replaces `merged.sources`; built the list from the item's
  existing 3 sources plus 3 new ones (the whitelist bluesky post, Starlust, and the @SpaceX X post via the
  `cdn.syndication.twimg.com` endpoint, the latter two landing as plain `informal`) rather than only the new
  attachments.
- 2026-12-15-G: The open-web discovery pass (8-query full matrix) surfaced three genuine misses the queue
  never carried: X-Bow Launch Systems' $190.6 million (of a $340.6 million offering) SEC Form D, filed Dec.
  4 with a Nov. 20 first-sale date (chased and dated to the actual filing date per the standing
  predates-window rule, since a nine-figure raise clears the `major` bar); One Stop Systems' $32 million
  acquisition of Novi Space (SEC 8-K exhibit as lead, informal/mainstream secondary fetches both
  403'd/timed-out, landing an honest `crawl: "found_none"` at no penalty since the lead is official_record);
  and China's 31st Guowang/SatNet batch launch (Long March 12, Dec. 14, Xinhua plus Launch Library,
  routine-cadence `noise` per the standing never-discard-megaconstellation-cadence rule). All other
  discovery hits (Blue Origin's $10B round, Stoke Space, Kepler, KMI Space, Meridian/ESA, Planet/EU,
  Satellogic, MaiaSpace, the SpaceX/Tesla merger collapse, Rocket Lab's Dec. 14 "Insight In Shining Armor"
  Electron mission) all traced to already-published items on a direct `items.json` grep before drafting.
- 2026-12-15-H: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 3 new, 1
  updated, 0 held"), 1533 items up from 1530. Confirmed via a direct `jq` read of all three new items'
  `snr`/`category`/`impact` fields (X-Bow: SNR 5 official_record ceiling, financial/major; One Stop
  Systems/Novi Space: SNR 5 official_record ceiling, financial/notable; SatNet Group 31: SNR 4, aggregator
  base plus `corroboration_2plus`, launch/noise) and the Pad 2 item's rescore (SNR 1 to 4, 6 sources, 3
  updates), the sweep log's two same-domain `corroboration_collapses` entries (OSS's own two SEC exhibit
  pages; BASENOR's two blog posts), and a `jq empty` parse check on all seven touched data files (items,
  held, state, source_ledger, sources, candidates, registry-candidates); held was untouched (no held
  entries; none of the four touched items' companies had a registry profile with a like-for-like crossfeed
  metric, correctly noted rather than left silent for the Guowang item despite its registry entity existing).
  Signals pass covered 15 of 17 fetchable channels; discovery pass ran an 8-query matrix covering the full
  required coverage. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~9h12m gap, unfiltered full source list (2026-12-16)

- 2026-12-16-A: An 87-candidate queue was almost entirely SpaceX/Tesla-merger-termination rehash (the actual
  termination happened Dec. 7 and is already fully captured; today's "officially terminated" headlines were
  all investor-reaction pieces a week late), SpaceX data-center/Cochise County tax-abatement spam (out of
  scope per the standing 2026-11-18-A precedent), and dozens of bot-shaped Bluesky launch-alert posts; the
  one genuine new item (ISRO's two-stage Gaganyaan parachute test) came from a direct ISRO.gov.in fetch
  surfaced by a discovery-pass query, not the queue.
- 2026-12-16-B: A Skynopy/Airbus Defence and Space "Pléiades Neo ground segment" press release looked like a
  same-day product story (Google News queue entries, fresh-looking WebSearch synthesis citing "12 minutes,"
  "one hour gain," a new La Réunion ground station) but two independently, directly-fetched outlets
  (militaryaerospace.com, satelliteevolution.com) both carried their own bylines from January/February 2026,
  ten months stale, with none of the WebSearch synthesis's specific figures anywhere in either fetched page;
  left entirely undrafted. Extends the standing never-trust-a-synthesis-over-a-direct-fetch caution
  (2026-11-21 and many peers) to a case where the synthesis appears to have fabricated figures rather than
  merely conflating two real stories.
- 2026-12-16-C: Antares Nuclear's $465 million Series D (military/AI-data-center microreactors, $4B
  valuation) was left out of scope despite Antares having one prior item (a Sept. 11 Space Force orbital-
  reactor demo award): the round itself funds only the terrestrial military/AI-power reactor line, not the
  separate space-reactor program, the same product-category-decides-scope judgment as the HallTech
  (2026-11-19-F) and Karman Industries (2026-12-12-L) exclusions. A Rise Space acquisition of bankrupt
  Space Perspective's balloon assets was also left out: Space Perspective's "Spaceship Neptune" only reaches
  ~30km (100,000 ft), well under the Karman line, reading as stratospheric tourism rather than suborbital
  spaceflight.
- 2026-12-16-D: Two enrichments needed only an SEC exhibit or filing, not a new web search: Rocket Lab's and
  Iridium's separate Dec. 15 8-Ks disclosing the FCC's approval of the Iridium acquisition (closing expected
  Dec. 17) reused the standing SEC-exhibit-is-official_record pattern (2026-07-05-H and peers) cleanly on an
  already-SNR-5 item; Stoke Space's Series E turning out to have grown from the Sept.-reported $1 billion to
  $1.13 billion of a $1.3 billion target was confirmed directly from the Form D's own primary_doc.xml
  (official_record) rather than three paywalled/403'd press mirrors (GeekWire, FourWeekMBA, Raptor Group) of
  the same filing.
- 2026-12-16-E: Minnesota and Nebraska's BEAD model-agreement rejections are a direct continuation of the
  Dec. 7 NRECA letter asking Commerce to let states rebid SpaceX's no-cost BEAD locations: the states doing
  exactly that within the 7-day dedup window (Nebraska dropping Starlink from ~3,200 locations, reopening
  bidding spring 2027) folded in as an `attach`+`patch` update rather than a new item, since the resolution,
  not just the underlying policy, is the same ongoing event. `bun scripts/finalize-sweep.ts` rejected the
  first draft attempt (the lone new item's `scoring.crawl` attested `not_attempted` with budget plainly
  available for one event); running the crawl (ISRO's first-party lead found genuine, if likely
  PIB-sourced, independent pickup from Deccan Chronicle and Business Upturn) and setting `found_some` merged
  cleanly on the second attempt ("merged 1 new, 5 updated, 0 held"), 1537 items up from 1536. Confirmed via a
  direct `jq` read of the new ISRO item's `snr`/`snr_trace`/`category`/`impact` fields (SNR 5, first_party
  ceiling, human-spaceflight/noise) and all five updated items' grown `sources`/`updates` arrays (ESA
  ministerial: 8 sources/2 updates; Rocket Lab/Iridium: 12 sources/6 updates; Stoke Space: 6 sources/3
  updates; BEAD/NRECA: 4 sources/1 update, SNR held at 4; Blue Origin/PROMISE: 6 sources/2 updates), the
  sweep log's two unrelated persistence-bump `snr_movements` entries, and a `jq empty` parse check on all
  seven touched data files (items, held, state, source_ledger, sources, candidates, registry-candidates);
  held and registry-candidates were untouched (no held entries; the new item attested no crossfeed fact, and
  all five updates were enrichments with no new crossfeed-eligible claim). Signals pass covered 13 of 17
  fetchable channels (dropped the europeanspaceflight.com/spacepolicyonline.com bare-site legs as
  harvester-duplicate domains); discovery pass ran an 8-query matrix covering the full required coverage.

## Narrow re-check, ~2.4h gap, unfiltered full source list (2026-12-16, second)

- 2026-12-16-F: Two genuinely new items were continuations of old items well outside both the 7-day dedup
  and 30-day reinforcement windows (Boeing's Starliner-1 schedule, last touched Oct. 2; the Callisto
  demonstrator's slip, last touched Oct. 29): per the literal "known to MCC" rule, drafted both as NEW items
  rather than updates, cross-linking the earlier story via `secondary_urls`/prose rather than any update
  mechanism, consistent with the Jio (2026-11-16-A) and Aerospacelab-factory-style precedents. A SpaceX
  "small fire" at the Starbase Massey's test site (Reuters/Yahoo/wire pickups, extinguished, no injuries,
  explicitly "unrelated to the vehicle or test") was judged below the inclusion bar entirely and left
  undrafted: wide pickup alone doesn't clear the bar when the event itself is stated to be inconsequential.
- 2026-12-16-G: A GeekWire-break story (Blue Origin renaming Blue Ring to Raven) had every mirror trace back
  to the same two bylines (GeekWire's own Alan Boyle, also cross-posted to his personal cosmiclog.com under
  his own byline, which does not count as a second source); WESH (a different outlet/byline) and YNUKtv
  (independently written, no credit to GeekWire) gave the only two citable, independent sources once
  GeekWire itself 403'd on every direct-fetch attempt. Worth checking a breaking story's syndication map for
  a shared byline across "different" domains, not just a named credit line, before counting two mirrors as
  independent.
- 2026-12-16-H: Confirmed the standing JAXA/CNES story-ownership pattern once more: two further pickups of
  European Spaceflight's own Callisto-delay scoop (orbital-wire.com, behindtheblack.com) both explicitly
  credited "European Spaceflight" by name; used Andrew Parsonson's own matching Bluesky post (his own
  channel, not the europeanspaceflight.com article a second time) to earn the `whitelist`/`observer` floor
  instead, landing SNR 4 off a `crawl: "found_none"` with no independent pickup existing, the same
  floor-survives-found_none mechanic as the Greenland/Starlink (2026-11-20-R) and Zvezda (2026-10-26-E)
  cases.
- 2026-12-16-I: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 5 new, 0
  updated, 0 held"), 1542 items up from 1537. Confirmed via a direct `jq` read of all five new items'
  `snr`/`category`/`impact` fields (CAS Space/Kinetica 1: SNR 4, aggregator base plus mainstream
  corroboration; iSEE: SNR 4, trade base plus `corroboration_2plus`; Boeing/Starliner-1: SNR 5, first_party
  ceiling off NASA's own release plus the SpacePolicyOnline whitelist floor; Blue Origin/Raven: SNR 4,
  mainstream base plus informal corroboration; Callisto: SNR 4, whitelist `observer` floor surviving
  `found_none`), and a `jq empty` parse check on all seven touched data files (items, held, state,
  source_ledger, sources, candidates, registry-candidates); held (19 entries) and registry-candidates were
  both unchanged (no held entries; none of the five new items' companies, CAS Space/iSEE/United Launch
  Alliance/CNES/DLR, had a registry profile, and Boeing/NASA/Blue Origin/JAXA's existing profiles carried no
  organization-vitals or like-for-like field this schedule/product news touched). Signals pass covered 7 of
  17 fetchable channels; discovery pass ran an 8-query matrix covering the full required coverage. `bun run
  build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.
  `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~2.2h gap, unfiltered full source list (2026-12-16, third)

- 2026-12-16-J: A 137-candidate queue was almost entirely SpaceX/Tesla merger-termination stock chatter,
  Starship Flight 16 and USSF-491 launch-preview spam (both unflown), and a wall of already-published rehash
  (ISRO Gaganyaan parachute tests, the Syria Starlink license, the Dec. 16 CAS Space Kinetica-1 sea launch);
  it yielded zero drafts of its own. All seven new items and one update came from open-web discovery past
  thin or wire-syndicated headlines. Confirmed the credits-the-original-outlet-by-name non-independence rule
  (2026-12-15-C) on three separate same-day stories at once: orbital-wire.com explicitly credited SatNews for
  the arcsec/GMV ARGUS item, and International Business Times explicitly credited CNBC for the Liccardo
  SpaceX-funding-freeze-bill story, both landing honest `crawl: "found_none"` single-source SNR 2 despite a
  dozen-plus mirror domains each; a Reuters wire story (Eutelsat/IRIS2-Starshield) syndicated across at least
  eight outlet domains was treated the same way as one source.
- 2026-12-16-K: Two WebFetch attempts on `arstechnica.com` directly were blocked ("Claude Code is unable to
  fetch from arstechnica.com"); routing through `https://r.jina.ai/<url>` rendered the full article cleanly,
  continuing the standing jina-proxy workaround for 403/blocked domains (2026-12-12-F and peers) to a new
  outright-blocked case, not just 403s.
- 2026-12-16-L: A SpaceNews MoU press release (Seagate Space/LEAP offshore Bighorn integration) that
  SpaceWatch.GLOBAL, SpaceLaunchSchedule, and TheMorning.science all republished near-verbatim was correctly
  treated as ONE source (the press release) despite four domains, landing `crawl: "found_none"` at wire_pr
  tier; worth remembering PR-syndication is the same non-independence pattern as the credited-rewrite rule
  above, just without an explicit credit line, since the giveaway is identical boilerplate across domains
  rather than a named citation.
- 2026-12-16-M: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (an MDA/CLS update `attach`
  entry missing a `via` field, caught because the schema requires it on every source including the first
  attach in a multi-source patch, not just later corroboration entries); merged cleanly on the second attempt
  ("merged 7 new, 1 updated, 0 held"), 1549 items up from 1542. Confirmed via a direct `jq` read of all seven
  new items' `snr`/`category`/`impact` fields (Lore Space and VyomIC both SNR 4 off `corroboration_2plus`;
  Eutelsat/IRIS2, the Liccardo bill, and the GMV/arcsec item all SNR 2 off single-source `found_none`;
  Alcaraz SNR 2; Seagate/LEAP SNR 3 wire_pr) and the MDA/CLS item's grown `sources` (5, up from 3) and
  `updates` (2, up from 1) arrays, plus a direct parse check on all five touched data files (items, state,
  source_ledger, sources, candidates); held and registry-candidates were both unchanged (no held entries;
  none of the touched companies, MDA Space/Eutelsat/SpaceX among them, had a crossfeed-eligible organization-
  vitals fact stated by any source this run). Signals pass covered 13 of 17 fetchable channels; discovery
  pass ran a 12-query matrix covering the full required coverage.

## Narrow re-check, ~7h07m gap, unfiltered full source list (2026-12-17)

- 2026-12-17-A: A near-total-junk 98-candidate queue (SpaceX/Broadcom in-house AI chip reporting, dozens of
  SpaceX stock price-target/analyst pieces for 2027, Four-states-sue-AI-industry litigation, repetitive
  Bluesky launch-alert bot posts, stale Gaganyaan parachute-test rehash already published 2026-12-15)
  yielded zero drafts of its own; both Launch Library candidates (Amazon Leo LF-04, Ariane 62/Metop-SG B1)
  were still "Go for Launch" NET, not flown, confirming the standing 2026-12-14-A published_at-is-not-
  launch-time caution again. All four genuinely new items came from the NASASpaceflight queue entry chased
  past its thin excerpt, open-web discovery, and a direct Via Satellite fetch, not the bulk of the queue.
- 2026-12-17-B: The Google News "Falcon 9 Slowdown Tests Pentagon's Launch Backup Plans" (Aviation Week,
  via Vivienne Machi's own author-page leg) and a paywalled "public interest groups ask incoming Congress to
  overturn Starmind" SpaceNews piece (surfaced via Jeff Foust's bluesky, which again resolved to
  spacenewsinc.bsky.social's repost feed rather than his own posts, continuing the intermittent pattern since
  2026-12-07-A) both stayed undrafted: the Google News redirect rendered a blank "Google News" shell on
  WebFetch as usual, Aviation Week itself 404'd on every guessed URL, and the SpaceNews piece's own content
  was paywalled beyond its opening sentence on direct fetch. A WebSearch synthesis filled in plausible
  specifics for both (a named "launch acceleration initiative," a Congressional Review Act angle) that I
  could not confirm against any directly-fetched primary text; left both out per the standing never-draft-
  from-synthesis-of-an-unfetched-page rule rather than treat the synthesis as citable.
- 2026-12-17-C: A Motley Fool "Bernstein says SpaceX will generate $792 billion in revenue by 2031" piece,
  read in isolation, looked like a fresh same-day analyst call, but a WebSearch cross-check found the
  identical $268 price target and orbital-data-center narrative already circulating across multiple outlets
  from Dec. 3-4, strongly suggesting Fool's "what a $5,000 investment could be worth" framing recycles an
  older Bernstein note rather than reporting a new one; left undrafted as a likely stale-content-resurfacing
  case (extends 2026-12-13-A/2026-12-16-B) rather than publish a commentary item on an unconfirmed date.
- 2026-12-17-D: `investors.viasat.com` (hosted IR subdomain) matched Viasat's registry-recorded
  `www.viasat.com` on apex domain `viasat.com` and cleared as `first_party` on the first attempt, the same
  subdomain-shares-apex pattern as Planet's `investors.planet.com` (2026-12-14-D); by contrast
  `mda-en.investorroom.com` (a third-party-hosted IR platform, not a subdomain of MDA's own `mda.space`) did
  NOT pass and was correctly classed `wire_pr`. Worth checking whether an IR press-release host is a true
  subdomain of the registry apex (passes) versus a generic third-party IR-hosting domain like investorroom.com
  or prnewswire.com (does not), not just whether the word "investor" appears in the hostname.
- 2026-12-17-E: Josef Aschbacher's own bluesky post on the ESA IMM26 decision ("A historic day for Europe!
  Ministers have adopted the Resolution on Boosting European Space Exploration...") earned a `whitelist`/
  `self` floor, not `observer`: as ESA's Director General posting about ESA's own Council decision, he is
  the concerned party speaking about itself, the same self-floor logic as the Vast/Max Haot case
  (2026-11-18-I) extended from a corporate CEO to an institutional agency's director general.
- 2026-12-17-F: An IMM26-adjacent "ESA members to meet to discuss European space governance" SpaceNews
  repost (three major European space powers calling for a high-level ESA/European Commission governance
  meeting) and a Kazakhstan/China KazSat-3R satellite deal that actually closed back on Dec. 8 at the Zhuhai
  Airshow (found via a rotating non-US discovery query, not the queue) were each judged on their own
  distinctness from the main IMM26 story and each other; chased KazSat-3R to its Dec. 8 signing date per the
  standing predates-window exception for notable finds, landing a clean `corroboration_2plus` SNR 4 off two
  independent Central Asia outlets (Times of Central Asia, Eurasianet) with no shared byline or credit line.
- 2026-12-17-G: An OSHA $49,650 fine against a SpaceX construction contractor (Delta Fabrication & Machine)
  over a fatal scaffolding fall at Starbase was left out of scope: it is a workplace-safety citation against
  a construction subcontractor, not an orbital-safety incident or a fact about SpaceX's own space operations,
  extending the standing data-center-subject-matter-travels-with-the-exclusion reasoning (2026-11-18-A) to
  construction-labor citations at a launch site.
- 2026-12-17-H: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (`crossfeed.facts[].value`
  on the MDA Space `employees` field was attested as the string "more than 5,600" rather than a number);
  merged cleanly on the second attempt ("merged 4 new, 1 updated, 0 held"), 1553 items up from 1549.
  Confirmed via a direct `jq` read of all four new items' `snr`/`category`/`impact` fields (ESA IMM26: SNR 5
  off the Aschbacher self-floor; MDA/CLS: SNR 4, wire_pr base plus `corroboration_2plus`; Viasat/ELEOSYS: SNR
  5 first-party ceiling; KazSat-3R: SNR 4, mainstream base plus `corroboration_2plus`) and the Rocket
  Lab/Iridium item's grown `sources` (14, up from 12) and `updates` (7, up from 6) arrays, the sweep log's one
  unrelated persistence-bump `snr_movements` entry, the MDA employees fact landing correctly in
  `registry-candidates.json` as a `null_fill` pending entry, and a `jq empty` parse check on all seven touched
  data files (items, held, state, source_ledger, sources, candidates, registry-candidates); held (19 entries)
  was unchanged. Signals pass covered 11 of 17 fetchable channels; discovery pass ran an 8-query matrix
  covering the full required coverage. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md
  procedure update.

## Narrow re-check, ~4h23m gap, unfiltered full source list (2026-12-17, second)

- 2026-12-17-I: A ~100-candidate queue (SpaceX/Tesla merger-termination reaction a week-plus late, SpaceX/
  Broadcom in-house AI chip reporting denied same-day by Musk, Trump-Account share-lockup-waiver chatter, a
  four-states-sue-AI-industry suit naming SpaceX alongside OpenAI/Anthropic/Google/Meta as a terrestrial-AI
  legal matter) yielded zero drafts of its own; a Fox Weather "SpaceX to deorbit 1,000 Starlink satellites"
  piece and an FCC "orbital data centers" National Law Review recap both traced to already-published events
  (the Dec. 1 ground-contact-rule deorbit, the Nov. 25 Starmind FCC authorization) once fetched directly.
  Grepping `items.json` by headline keyword before drafting (not by the item's own `date` field, which stays
  at creation and doesn't move with later `updates[]`) caught a near-miss: a German DLR/BST/Reflex
  Aerospace inspector-effector-satellite contract read as a fresh signals-pass find via Caleb Henry's bluesky
  but was already published Dec. 10 under a differently-worded headline.
- 2026-12-17-J: The sweep's one new item came from a RussianSpaceWeb.com signals-pass fetch surfacing "Crew
  vehicle prototype lost in drop test" (Russia's Orel/PTK NP capsule, destroyed in a Dec. 7 unpiloted
  parachute drop test per defence24.com and other outlets): judged OUT of scope and left undrafted, extending
  the standing China Shenzhou/Tiangong precedent (2026-10-25-H, 2026-11-20-C) to a Russian government-only
  crew-vehicle program with no stated commercial-contractor angle. The actual new item, ISRO's U R Rao
  Satellite Centre Nov. 30 EOI to outsource Assembly, Integration and Testing of 30 spacecraft to Indian
  industry, came from a discovery-pass query and was chased to its real issue date per the predates-window
  exception; its only directly-fetched source (thepeoplesboard.com) isn't an established trade outlet, so it
  was classed `informal` rather than `trade`, landing an honest SNR 1 with no modifiers (the `found_none`
  corroboration penalty did not additionally lower it, since informal's base tier is already the floor).
- 2026-12-17-K: A genuine, well-sourced update (two official House records: the Republican Cloakroom's own
  vote sheet and Rep. Jennifer McClellan's `.house.gov` release) confirmed the NASA Authorization Act of 2026
  (H.R. 7273) passed the House 413-10 on Dec. 16, surfaced via Jeff Foust's bluesky resolving correctly to
  his own posts this run (not `spacenewsinc.bsky.social`'s repost feed, continuing the intermittent pattern
  from 2026-12-07-A and peers) and independently confirmed by Marcia Smith's bluesky in real time. Patched
  onto the standing Dec. 8 committee-deal item as a no-bump `attach`+`patch` enrichment (already at its
  official_record SNR 5 ceiling) rather than a new item, since it's the same legislative process continuing.
- 2026-12-17-L: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 1 new, 1
  updated, 0 held"), 1554 items up from 1553. Confirmed via a direct `jq` read of the new ISRO item's
  `snr`/`snr_trace`/`category`/`impact` fields and the NASA Authorization Act item's grown `sources` (6, up
  from 4) and `updates` (1) arrays, plus a `jq empty` parse check on all six touched data files (items, held,
  state, source_ledger, sources, candidates); held and registry-candidates were untouched (no held entries;
  the ISRO item's crossfeed note correctly stated no organization-vitals metric was touched despite ISRO
  having a registry profile). Signals pass covered 14 of 17 fetchable channels (dropped the two bare-site
  legs duplicating this run's own harvester feed fetches; `europeanspaceflight.substack.com` 403'd); no X
  searches were run, the fetchable leg alone covered the budget. Discovery pass ran a 12-query matrix well
  beyond the required coverage. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure
  update.

## Narrow re-check, ~8.3h gap, unfiltered full source list (2026-12-17, third)

- 2026-12-17-M: A Spire Global IR year-end "Closes 2026 With Multi-Year Contract Wins" press release read like a fresh
  roundup but every headline figure in it ($33.2M NOAA radio-occultation task order, the ~$28M TMATE hyperspectral-
  sounder award, the EUMETSAT >4M-euro renewal) traced exactly to already-published items (Sept 22, Aug 26, Aug 25
  respectively) once checked against `items.json`; left the whole release undrafted rather than publish a self-
  congratulatory digest of old facts. Worth the general reminder that a company's own year-end "wins" release is
  worth a `items.json` figure-by-figure check before drafting, not just a scope/novelty read of the headline.
- 2026-12-17-N: A Vantor/SATIM Sentry SAR-integration release (vantor.com, first_party) landed 9 days after Vantor's
  own Dec 8 Space Sentry launch item and a NASA MUSE "instrument assembly complete, spectrograph focused" NASA-blog
  post (dated, names SpaceX as launch provider) both got different calls on the same underlying question, whether a
  follow-on/incremental program update is a dateable "event" per CLAUDE.md's science/product scope: the Vantor one
  (a concrete new capability shipping January 2027) drafted as a new item with `dedup_distinct` against the Dec 8
  launch; the MUSE one was left undrafted as routine schedule-confirmation/assembly progress, not one of science's
  named event types (launch, arrival, landing, provider selection, anomaly). A NASA Terra "final image, ends 27
  years of Earth observation" piece was also left undrafted as a retrospective/evergreen feature with no commercial-
  operator angle stated in any source, extending the evergreen-explainer exclusion to a legacy government EO
  satellite's retirement coverage specifically.
- 2026-12-17-O: Checking `items.json` by company+keyword before drafting caught four duplicates this run (Blue
  Origin's $10B round, Planet's €450M EU defense deal, Satellogic's NewSat sale, MDA's CLS acquisition, and the
  EMSA/Airbus/EUSI contract all surfaced fresh-looking in discovery-pass searches but were already published), and
  a fifth near-miss (a Defense Post "IRIS2 could offer Starshield alternative" piece was the identical Eutelsat-CEO
  claim already published the day before under a different headline). `bun scripts/finalize-sweep.ts` rejected the
  first draft attempt (`draft.coverage` entries must be category names, not tags, e.g. "eo" is invalid; and a new
  SpaceX+launch item needs `dedup_distinct` against every same-company-plus-category item in the trailing 7 days,
  not just the most recent one: USSF-491 needed entries against both the Dec 13 USSF-321 AND the Dec 11 NROL-53
  launches); merged cleanly on the second attempt ("merged 5 new, 5 updated, 0 held"), 1559 items up from 1554.
  Confirmed via a direct `jq` read of all five new items' `snr`/`category`/`impact` fields and all five updated
  items' grown `sources`/`updates` arrays, plus a `jq empty` parse check on all seven touched data files (items,
  held, state, source_ledger, sources, candidates, registry-candidates); held (19 entries) and registry-candidates
  (3 entries) were both unchanged (no held entries; none of the five new items attested a crossfeed fact despite
  MDA Space, ESA, and Vantor all having registry profiles, since none of the sourced facts matched a crossfeed-
  eligible field). Signals pass covered 13 of 17 fetchable channels; discovery pass ran an 8-query matrix covering
  the full required coverage.

## Narrow re-check, ~3h12m gap, unfiltered full source list (2026-12-17, fourth)

- 2026-12-17-P: An Iridium 8-K (`Item 2.01`/`5.01`, filed same-day under the SEC EDGAR IRDM feed in the candidate
  queue, excerpt alone gave no financial figures) turned out to be the Rocket Lab/Iridium $8 billion merger's actual
  closing, not a routine filing: fetching the main 8-K document and its `ex9901` exhibit directly gave the full
  consummation terms ($27.00 cash + 0.4000 Rocket Lab shares per Iridium share, Nasdaq delisting, Form 15 planned).
  Folded into the standing June 29 seismic item as an `attach`-only update (already at its SNR 5 ceiling, so no
  `bump`/`rescore` needed) with a full headline and explainer rewrite from "agrees to acquire" to "completes
  acquisition", rather than a new item, continuing the pattern of treating an ongoing M&A saga's stages (signing,
  shareholder vote, financing, FCC approval, closing) as one item's `updates[]`, not separate items. Worth
  remembering that a bare SEC filing index with generic item-type codes (`2.01`, `5.01`, `3.01`) and no visible
  dollar figures can still be the day's biggest story; fetch the actual 8-K body and its exhibits, not just the
  index page, before judging a filing thin.
- 2026-12-17-Q: The Dec. 17 FCC open meeting (satellite reciprocity NPRM + light licensing R&O, both scheduled
  10:30am-12:30pm ET) could not be confirmed as adopted from any directly-fetched source during this run: every
  search result was pre-meeting "scheduled to vote" coverage, and a `docs.fcc.gov` PDF guessed from a search hit
  turned out to be an unrelated August 2026 NPRM (FCC 26-51, direct-to-device unlicensed spectrum) with a
  coincidentally similar subject. Left both items undrafted rather than assume the vote passed as scheduled; worth
  re-checking next sweep once the adopted order/NPRM is actually published. A Starlink "debris-producing satellite
  anomaly" story from a discovery-pass search also turned out to be dated December 17, **2025** (a year stale) once
  cross-checked against a second search; always confirm a search hit's year, not just its month/day, before
  treating it as current.
- 2026-12-17-R: Two same-company-plus-category dedup collisions required `dedup_distinct` on the first attempt's
  rejection: Planet/contract against both the Dec. 10 EU defense deal and the Dec. 14 Brazil Federal Police renewal
  (a new, unrelated U.S. Navy maritime contract), and SpaceX/regulatory against both the Dec. 15 Syria Starlink
  license and the Dec. 16 House Democrats funding-freeze bill (a new Starbase Louisiana permit-timeline story from
  Gwynne Shotwell's own Dec. 16 town hall remarks). `bun scripts/finalize-sweep.ts` merged cleanly on the second
  attempt ("merged 3 new, 3 updated, 0 held"), 1562 items up from 1559. Confirmed via a direct `jq` read of all
  three new items' `snr`/`impact`/`category` fields (Planet/Navy SNR 5 first-party ceiling; Starbase Louisiana and
  EU/GOVSATCOM both SNR 4 off `corroboration_2plus`) and the three updated items' grown `sources`/`updates` arrays
  (Rocket Lab/Iridium: 18 sources, 8 updates; BlackSky Gen-3-6 launch: 1 new source; EU sanctions: 1 new source),
  plus a `jq empty` parse check on all seven touched data files (items, held, state, source_ledger, sources,
  candidates, registry-candidates); held (19 entries) and registry-candidates were both unchanged (no held entries;
  none of the three new items' companies had a crossfeed-eligible organization-vitals metric stated, and the
  Rocket Lab/Iridium completion update has no crossfeed mechanism available on `updates[]` entries in the current
  schema despite CLAUDE.md's organization-self-population rule naming `parent_org` on deal close). Signals pass
  covered 13 of 17 fetchable channels; discovery pass ran an 8-query matrix covering the full required coverage.
  `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~5h gap, unfiltered full source list (2026-12-17, fifth)

- 2026-12-17-S: A near-total-junk 79-candidate queue (SpaceX/Tesla stock chatter, dozens of Bluesky launch-alert
  bot posts for the unflown Dec. 20-21 Kuaizhou 11/Long March 8A/Ariane 62 missions, Futurism/BBC/entertainment
  filler) yielded two genuinely new items via Via Satellite queue entries read past their thin excerpts (Airbus/
  OHB's German missile-warning satellite contract; the ArianeGroup/MaiaSpace CEO swap, found via Andrew
  Parsonson's own signals-pass bluesky post rather than the queue's europeanspaceflight.com entry, which was a
  harvester duplicate). The Airbus item's headline Via Satellite excerpt gave no dollar figure, but a direct
  WebSearch for the contract surfaced that Germany's Bundestag approved a 2.7 billion euro SBMD program budget the
  day before (Dec. 16); worth the general reminder to search past a thin trade-press contract headline for the
  budget/appropriations vote that usually accompanies a European defense satellite award, since that is where the
  stated value needed for a `major` impact call often lives.
- 2026-12-17-T: Confirmed the FCC's Dec. 17 open meeting agenda item from the standing 2026-12-17-Q "scheduled to
  vote" entry actually adopted (NPRM on satellite reciprocity opened for comment, FCC 26-89) via Via Satellite and
  Tech Times once the meeting itself happened; folded in as a no-bump attach+patch enrichment on the existing
  Nov. 24 item rather than a new item, since adopting the NPRM doesn't change any rule yet. The meeting's second,
  unrelated agenda item (a new Part 102 "light licensing" framework for shared spectrum, including satellite earth
  stations) was a genuinely separate, citable new item once confirmed via a second direct search
  ("FCC light licensing framework spectrum sharing satellite"), since the FCC's own agenda bundles unrelated
  dockets into one open meeting; worth treating each open-meeting agenda item as its own candidate rather than
  assuming one Via Satellite article covers one event.
- 2026-12-17-U: The signals pass (15 of 17 fetchable channels; europeanspaceflight.com and spacepolicyonline.com
  site legs dropped as harvester-duplicate domains, europeanspaceflight.substack.com 403'd) surfaced three finds
  that traced to copy already captured by the prior same-day sweep before any draft was written: Josef
  Aschbacher's ESA Warsaw-centre post (already in the 353rd Council budget item), and Jeff Foust's/
  SpacePolicyOnline's NASA Authorization Act House-passage posts (already folded into the Dec. 8 item's Dec. 17
  update, including the "Senate could act by unanimous consent" detail). Checking the targeted item's current
  `explainer`/`updates[]` content before drafting an attach, not just the headline topic match, avoided two
  redundant patches.
- 2026-12-17-V: A McKinley Acquisition Corp/Space-Eyes SPAC bridge-financing 8-K read like a fresh space-sector
  deal from the queue's SEC EDGAR entry, but Space-Eyes turned out to be a ground-based AI counter-drone/
  geospatial-intelligence systems integrator (radar, RF, EO/IR and satellite inputs fused via its own "CATE"
  engine), not a space operator or manufacturer; left out of scope on the same product-category-decides-scope
  judgment as HallTech (2026-11-19-F) and Antares Nuclear (2026-12-16-C), despite the SPAC's own name ("Space-
  Eyes") and satellite-data usage. A McDowell Jonathan's Space Report issue and an ESA EOGS/ICEYE-Leonardo
  contract-award release both surfaced in discovery but traced to September-dated original announcements;
  neither was drafted.
- 2026-12-17-W: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (one tagline at 157 chars and one
  ArianeGroup newsroom source misclassified `first_party`, since ArianeGroup's registry-recorded website is
  `ariane.group`, not `newsroom.arianespace.com`, reclassified to `wire_pr`); three more single-tagline-overlength
  rejections followed (141, 170, 154 chars, each caught one at a time since the gate reports only the first
  violation); merged cleanly on the fifth attempt ("merged 4 new, 5 updated, 0 held"), 1566 items up from 1562.
  Confirmed via a direct `jq` read of all four new items' `snr`/`category`/`impact` fields (FCC light licensing
  and York Space autonomy both SNR 4 trade-base plus `corroboration_2plus`; Airbus/OHB JEWEL SNR 4,
  contract/major; ArianeGroup/MaiaSpace SNR 4, launch/notable) and all five updated items' grown `sources`/
  `updates` arrays (Starmind: 17 sources/10 updates; FCC reciprocity NPRM: 6 sources/1 update; NRECA/BEAD letter:
  5 sources/2 updates; Starbase Louisiana: 3 sources/1 update; Cerberus/Republic Space: 4 sources/1 update), plus
  a `jq empty` parse check on all seven touched data files (items, held, state, source_ledger, sources,
  candidates, registry-candidates); held (19 entries) and registry-candidates (3 entries) were both unchanged (no
  held entries; none of the four new items' companies, including Airbus Defence and Space and ArianeGroup despite
  both having registry organization profiles, had a crossfeed-eligible org-vitals fact stated by any source this
  run). Signals pass covered 15 of 17 fetchable channels; discovery pass ran an 8-query matrix covering the full
  required coverage. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~6.5h gap, unfiltered full source list (2026-12-18)

- 2026-12-18-A: A Benzinga "Satellite Investments Hit $12.55B" year-end investment-roundup piece named GalaxySpace's
  "$2.17 billion Series C" and ICEYE's "$520.2 million Series F" as if current, but both traced on direct search to
  stale deals already published (GalaxySpace's Series C closed February 2026; ICEYE's Series F is the same June 9,
  2026 round already in the feed at a different reported figure). Extends the standing page-load-date-is-not-proof-
  of-age pattern to a new shape: an aggregate "state of the industry" roundup citing individual deals with no date
  attached to each one, which reads as a live news hit on a funding-round discovery query but is actually a
  retrospective. Worth checking each named deal's own original announcement date before drafting from this kind of
  roundup piece, not just the roundup's own (current) publish date.
- 2026-12-18-B: NASA's Dec. 17 exploration-architecture release lives under `nasa.gov/general/...`, not the usual
  `nasa.gov/news-release/...` pattern; worth trying both URL shapes when a NASA press release doesn't turn up under
  the expected path. BlackSky's own press-release URLs follow a guessable `blacksky.com/press-releases/<slugified-
  headline>/` pattern even when the site's `/company/news/` listing page gives only the headline and date, not a
  link; constructing the slug directly from the headline fetched the full first-party release.
- 2026-12-18-C: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 2 new, 4 updated, 0
  held"), 1568 items up from 1566. Confirmed via a direct `jq` read of both new items' `snr`/`snr_trace`/
  `category`/`impact` fields (NASA Moon Base architecture: SNR 5, first_party ceiling; GalaxySpace IPO tutoring:
  SNR 4, mainstream base plus `corroboration_2plus`, the gate correctly wire-rewrite-collapsing the Jiemian source
  against Sina Finance while BigGo Finance's independent pickup kept the corroboration count intact) and all four
  updated items' grown `sources`/`updates` arrays (Starliner-1: 4 sources/1 update; Booster 24: 7 sources/4 updates;
  Spire Global: 3 sources/1 update, SNR unchanged at its official-record/first-party ceiling of 5; BlackSky Gen-3-6:
  5 sources/2 updates), the sweep log's three unrelated persistence-bump `snr_movements` entries and one
  `corroboration_collapses` entry, and a `jq empty` parse check on all seven touched data files (items, held,
  state, source_ledger, sources, candidates, registry-candidates); held (19 entries) and registry-candidates (3
  entries) were both unchanged (no held entries; neither new item's company, NASA or GalaxySpace, had a
  crossfeed-eligible registry fact stated by any source this run). Signals pass covered 12 of 17 fetchable
  channels; discovery pass ran an 8-query matrix covering the full required coverage. `bun run build` was not
  attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~8h gap, unfiltered full source list (2026-12-18, fourth)

- 2026-12-18-D: An institutional account's own custom-domain Bluesky handle (ESA Operations,
  `operations.esa.int`, DNS-verified) still fails `first_party` anti-spoof: the gate checks the URL's
  actual host (`bsky.app`), not the handle, so a `bsky.app/profile/operations.esa.int/post/...` URL
  reclassifies to `informal`, the same `x.com`-never-matches-the-registry-domain shape as the Blue
  Origin case (2026-12-07-G) extended from a corporate X account to an institutional Bluesky one. The
  whitelisted signals person who reposted/quoted it (Andrew Jones, via his own `andrewjonesspace.
  bsky.social` post) still earns the `whitelist`/`observer` floor normally (base 1 to 4), landing a
  clean SNR 4 even though finalize-sweep's title-collapse logic merged both `bsky.app` URLs into one
  `same_domain` corroboration unit in the sweep log (both sources still recorded in `sources[]`, the
  collapse only affects the corroboration count, not which sources are kept).
- 2026-12-18-E: Andrew Jones's bluesky feed (`andrewjonesspace.bsky.social`, a fetchable signals
  channel) surfaced the sweep's one genuine find via a repost of ESA Operations' own corrective thread,
  not the harvested queue or discovery pass: BepiColombo's MOSIF sunshield separation, initially
  reported successful off Dec. 16 telemetry, was corrected Dec. 18 to still be attached. A WebSearch
  synthesis of the same story produced flatly contradictory one-line summaries across different
  queries (one claiming the shield "ultimately" separated successfully, another confirming the
  retraction); only a direct fetch of the actual ESA Operations Bluesky thread (via the public
  `getAuthorFeed` API, not a search snippet) settled it, extending the standing
  never-trust-a-synthesis-over-a-direct-fetch caution to a case where the synthesis itself flip-flopped
  between queries on the same fact.
- 2026-12-18-F: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the ESA Operations
  `bsky.app` host-mismatch above) and a second attempt on one tagline at 143 chars; merged cleanly on
  the third attempt ("merged 3 new, 1 updated, 0 held"), 1571 items up from 1568. Confirmed via a direct
  `jq` read of all three new items' `snr`/`category`/`impact` fields (BepiColombo: SNR 4 off the
  whitelist observer floor; ESA/Thales Alenia Gateway module: SNR 4, trade base plus
  `corroboration_2plus`; China space-security centers: SNR 4, mainstream base plus
  `corroboration_2plus`) and the MetOp-SG-B1 item's grown `sources` (2, up from 1) and new `updates`
  entry (a no-bump attach on an Ariane 62 ground-infrastructure scrub, already at its first-party SNR 5
  ceiling), the sweep log's `corroboration_collapses` entry, and a direct parse check on all five
  touched data files (items, state, source_ledger, sources, candidates); held was untouched (no held
  entries; none of the three new items' companies/entities had a like-for-like crossfeed metric this
  run). Signals pass covered 7 of 17 fetchable channels (dropped the three months-stale bluesky legs
  plus harvester-duplicate sites); discovery pass ran an 8-query matrix covering the full required
  coverage. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~3h40m gap, unfiltered full source list (2026-12-18, fifth)

- 2026-12-18-G: Non-US `.gov` official-record hosts without a literal `.gov` TLD fail
  `isOfficialHost` even for a state government's own release: `weare.sa.gov.au` (South
  Australia's government news site) was rejected as `official_record` since the anti-spoof
  check is `host.endsWith(".gov")` plus a fixed allowlist, neither of which covers `.gov.au`
  (or presumably other `.gov.<cc>` ccTLD governments); reclassifying to `trade` cleared it.
  Worth remembering for any non-US state/national government domain that isn't already on
  `FIXED_OFFICIAL_HOSTS`.
- 2026-12-18-H: A fifth near-total-junk queue (SpaceX/Tesla stock chatter, Musk's share-
  donation coverage, Starship Flight 16 launch-preview spam, ISRO 2026-recap listicles) still
  yielded two genuine queue leads chased past thin excerpts: the Office of Space Commerce's
  first-ever CRADA to ingest LeoLabs' commercial radar data into TraCSS's production system
  (NOAA CRSRA source), and South Australia's final native-vegetation-regulation approval for
  Southern Launch's Whalers Way spaceport (found via a bare Google News headline; the
  government's own `weare.sa.gov.au` release, an ABC-News-credited Kiosknews mirror, Capital
  Brief, and orbital-wire.com together gave a well-sourced SNR 4). Confirmed the standing
  stale-content trap a fourth time: a "Starlink debris-producing anomaly" discovery hit is the
  same year-old Dec. 2025 Starlink-35956 event already discarded three times
  (2026-12-09-C/2026-12-12-F/2026-12-13-C). A BlackSky Gen-3 first-light press release read
  like a fresh find but was already folded into the existing Dec. 14 Rocket Lab/BlackSky
  Gen-3-6 item by an earlier sweep the same day; grepping the item's own `updates[]` caught it
  before drafting a duplicate attach. China's Space Origin "$14.9M seed" queue headline traced
  to the same Dec. 1 round already published (`2026-12-01-space-origin-bluestar1-seed-funding`).
  A Russian Defense Minister Belousov statement vowing to triple Russia's "space cluster" by
  2030 was left undrafted as a forward-looking goal with no new dateable commercial fact beyond
  the already-covered Rassvet lag.
- 2026-12-18-I: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the
  `weare.sa.gov.au` official_record host mismatch above); merged cleanly on the second attempt
  ("merged 2 new, 1 updated, 0 held"), 1573 items up from 1571. Confirmed via a direct `jq` read
  of both new items' `snr`/`snr_trace`/`category`/`impact` fields (LeoLabs/OSC: SNR 5,
  official_record ceiling; Southern Launch: SNR 4, trade base plus `corroboration_2plus` from 4
  sources) and the ESA 353rd Council item's grown `sources` (4, up from 2) and new `updates`
  entry (EOGS's additional 177 million euros), plus a `jq` parse check on all six touched data
  files (items, held, state, source_ledger, sources, candidates); held (19 entries) was
  unchanged (no held entries; neither new item's company, LeoLabs or Southern Launch, had a
  registry profile with a like-for-like crossfeed metric). Signals pass covered 6 of 17
  fetchable channels; discovery pass ran an 8-query matrix covering the full required coverage.
  `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~5h gap, unfiltered full source list (2026-12-18, sixth)

- 2026-12-18-J: A BIS.gov press-release URL (`bis.gov/press-release/commerce-announces-series-rules-modernize-space-related-export-controls`)
  returned a completely stale cached page on WebFetch (dated Oct. 17, 2024, a different, earlier rule), while the
  `r.jina.ai` proxy on the same-topic `state.gov` URL correctly returned today's actual Dec. 18, 2026 release
  (a new ITAR interim final rule de-controlling satellite separation/docking/SSA/debris-mitigation hardware
  under the "90-Day ITAR Sprint"); a Wiley.law and a Legal500 "ITAR revisions" alert surfaced by the same search
  were also stale (Oct. 2024 and Nov. 2026 pieces about different USML categories). Worth the general reminder
  that a .gov press-release domain can itself serve a stale/wrong cached page on direct WebFetch even when a
  proxy on the identical URL returns the correct current content; cross-check a fetched government page's own
  stated date before trusting it, the same discipline already applied to search-engine snippets.
  A near-total-junk ~83-candidate queue (SpaceX/Tesla-merger stock chatter, unflown Starship Flight 16/Amazon
  Leo LF-04 launch previews, Trump-Account SpaceX-share coverage, a Terra-satellite "on this day" retrospective)
  still yielded two queue-sourced items via Via Satellite (Ovzon's largest-ever NATO terminal order, Swissto12's
  CDR for Astrum Space's NEASTAR-1) and two discovery-pass finds (Galactic Energy's Firebird-6/Huoniao-6 5 km
  VTVL hop test, chased to china-in-space.com/Global Times/China Times/Prensa Latina once the queue's bare
  Launch Library "Yaogan 50-05" entry and an unrelated Google redirect both turned out to be a different story;
  the State Dept ITAR rule above). A same-day Via Satellite "MDA Space Signs Multi-Year Chorus Contract" piece
  and a Gwara Media "Ukraine Govsatcom" piece both traced to stories an earlier sweep the same day had already
  published (the Dec. 17 MDA/India Chorus contract, the Dec. 17 EU/Govsatcom-Ukraine item); neither added a new
  fact so both were left unattached rather than patched for the sake of attaching something.
- 2026-12-18-K: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 4 new, 0 updated, 0
  held"), 1577 items up from 1573. Confirmed via a direct `jq` read of all four new items' `snr`/`category`/
  `impact` fields (State Dept ITAR rule: SNR 5, official_record ceiling, regulatory/major; Galactic Energy,
  Ovzon, and Swissto12/Astrum all SNR 4 off `corroboration_2plus`) and a `jq empty` parse check on all seven
  touched data files (items, held, state, source_ledger, sources, candidates, registry-candidates); held (19
  entries) and registry-candidates were both unchanged (no held entries; Galactic Energy has a registry profile
  but this item touched no crossfeed-eligible organization-vitals field, and Ovzon/Swissto12/Astrum Space have
  none). Signals pass covered 11 of 17 fetchable channels (dropped the three months-stale bluesky legs plus
  europeanspaceflight.com/.substack.com as harvester-duplicate domains); every signals find traced to items
  already published by this same day's earlier sweeps. Discovery pass ran a 10-query matrix covering the full
  required coverage. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~6.5h gap, unfiltered full source list (2026-12-19)

- 2026-12-19-A: A near-total 45-candidate queue (Amazon Leo LF-04 and Starship Flight 16 launch-preview
  Bluesky bots, stale Gaganyaan "two-stage reefing parachute" recirculation from four separate Indian
  outlets all restating the already-published Dec. 15 test, a stale ESA/ISRO cooperation-extension Google
  News hit of the already-published Sept. 10 item, a Liccardo SpaceX-funding-freeze-bill Bluesky repost of
  the already-published Dec. 16 item) yielded nothing of its own; the sweep's one genuine new item
  (Frequency Electronics' ~$19M proliferated-satellite award) came from the discovery pass's financial-round
  query, and both enrichments (NASA Authorization Act Senate passage; SpaceX's own on-record BEAD defense
  plus FCC Chair Carr's response to 13 Senate Democrats) came from the signals pass.
- 2026-12-19-B: A Vivienne Machi Aviation Week author-page headline ("USSF Taps SpaceX, ULA To Launch Five
  New Missions To GEO By 2029") read like a fresh NSSL award but the article itself 404'd on a guessed URL
  and every WebSearch query kept resolving to the stale Oct. 3, 2025 FY2026 Lane 2 assignment (five missions
  to SpaceX, two to ULA, $714M/$428M) rather than confirming a distinct Dec. 2026 GEO-specific batch; left
  undrafted per the standing never-draft-from-synthesis-of-an-unfetched-page rule rather than guess whether
  it's a new award or the old one restated with a "by 2029" framing.
- 2026-12-19-C: `cdn.syndication.twimg.com/tweet-result` 403'd on every attempt this run (SpaceX's own BEAD
  X post, Stoke Space's own SLC-14 wet-dress-rehearsal X post); used a secondary outlet's verbatim quote of
  the SpaceX post (TradingView) for the BEAD enrichment, and left the Stoke Space Nova integrated Stage 1
  test (Dec. 15, inert wet dress rehearsal, "nominal results" per the company's own X post text surfaced only
  in a WebSearch result title) undrafted rather than attach a fact sourced only to a search snippet.
- 2026-12-19-D: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 1 new, 2
  updated, 0 held"), 1578 items up from 1577. Confirmed via a direct `jq` read of the new item's `snr`/
  `snr_trace`/`category`/`impact` fields (SNR 4, `wire_pr` base, no bump) and both updated items' grown
  `sources`/`updates` arrays (NASA Authorization Act: 8 sources, 2 updates; NRECA/BEAD letter: 7 sources, 3
  updates), the sweep log's four unrelated persistence-bump `snr_movements` entries, and a `jq empty` parse
  check on all seven touched data files (items, held, state, source_ledger, sources, candidates,
  registry-candidates); held (19 entries) and registry-candidates were both unchanged (no held entries; the
  new item's crossfeed facts list was empty with a note, since Frequency Electronics has no registry profile
  and the undisclosed-customer contract isn't a like-for-like metric anyway). `bun run build` was not
  attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~4.3h gap, unfiltered full source list (2026-12-19, second)

- 2026-12-19-E: A 45-candidate queue was almost entirely unflown Starship Flight 16 preview spam (NET Dec.
  20) and the already-published Amazon Leo LF-04 launch recirculating across a dozen Bluesky/Google News
  posts; it yielded nothing of its own. Both genuine finds came from the discovery pass past thin headlines:
  an FCC Further Notice of Proposed Rulemaking (published Federal Register Dec. 10, found via federalregister.gov
  through the `r.jina.ai` proxy after the bare URL redirected to an unblock page) proposing 1,450 MHz of
  Ku-/Ka-band plus 138.25 GHz of D-band satellite spectrum, distinct from the already-published Dec. 17
  'light licensing' order and Nov. 24 reciprocity NPRM; and ESA's Dec. 16 contract with Munich's NeuralAgent
  to lead CASAS phase one (a Business Wire release, reclassified `wire_pr` since NeuralAgent has no registry
  profile), independently corroborated by Military Aerospace's own Dec. 11 writeup (itself predating the
  Business Wire release, still counted as independent since it names its own facts rather than crediting the
  release).
- 2026-12-19-F: A Space Epoch "XZH/XZY-H heavy rocket reveal" lead (Russian tech blogs ixbt.com/echo.msk.ru,
  Dec. 10) could not be safely drafted: a direct-language follow-up search for a Chinese source instead
  surfaced a different caiwennews.com piece describing Space Epoch's *existing* Ceres-1/Pallas-1 ("谷神星"/
  "智神星") lineup at the same Zhuhai Airshow, with no confirmation the XZH/XZY-H names in the Russian
  coverage actually belong to Space Epoch rather than a conflated/mistranslated company. Left entirely
  undrafted per the standing never-draft-from-synthesis-of-an-unfetched-page rule rather than guess which
  company the reveal belongs to.
- 2026-12-19-G: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 2 new, 1
  updated, 0 held"), 1582 items up from 1580. Confirmed via a direct `jq` read of both new items' `snr`/
  `category`/`impact` fields (FCC Spectrum Abundance FNPRM: SNR 5, official_record ceiling off
  federalregister.gov; ESA/NeuralAgent CASAS: SNR 4, `wire_pr` base plus `corroboration_2plus`) and the
  Dec. 18 ITAR export-control item's grown `sources` (3, up from 2), plus a `jq empty` parse check on all
  seven touched data files (items, held, state, source_ledger, sources, candidates, registry-candidates);
  held (19 entries) was unchanged. Signals pass covered 10 of 17 fetchable channels; discovery pass ran the
  full 8-query matrix. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~4.25h gap, unfiltered full source list (2026-12-19, third)

- 2026-12-19-H: A near-total-junk 47-candidate queue (Starship Flight 16 launch-preview spam across a dozen
  Bluesky bots and Google News hits, the already-published Amazon Leo LF-04 launch recirculating across
  WESH/Starlust/The News International, SpaceX stock-forecast/analyst-note chatter) yielded nothing of its
  own. Two candidates needed a direct fetch to rule out rather than drafted: "Berkshire Hathaway Owns $700
  Million of SpaceX" (Motley Fool) traced, once fetched via WebSearch-plus-direct-outlet, to a pure
  look-through calculation off Berkshire's Alphabet stake, not a disclosed Berkshire transaction or a named
  analyst's call, so it cleared no financial-event or commentary bar and was left out; a "GM carjacking
  patent" Futurism piece was off-topic entirely (terrestrial automotive, no space nexus) despite surfacing
  in the same Bluesky-search-sourced batch as genuine SpaceX items.
- 2026-12-19-I: The signals pass (16 of 17 fetchable channels; europeanspaceflight.com bare site dropped as
  a harvester RSS duplicate) surfaced five finds that all traced to facts an earlier sweep the same day had
  already folded in before any draft was written: SaxaVord's 35% UK-government stake (already attached to
  the Nov. 9 item as of today), ICEYE/Avio's CONSOB suspension (already in the item's Dec. 17 update),
  the Ariane 62 ground-infra scrub (already an update on the MetOp-SG-B1 item, including the next-attempt
  date), and ESA's Gateway-module habitation repurposing (already fully stated in the Dec. 17 item's own
  copy). Checking each candidate's CURRENT content (not just whether an item with a matching headline
  exists) before drafting an attach, per the standing diff-against-current-copy practice, caught all four
  without wasting a corroboration crawl. Vivienne Machi's Dec. 18 "USSF Taps SpaceX, ULA" byline resurfaced
  again and was left undrafted a second time per the 2026-12-19-B precedent from the same day's first sweep.
- 2026-12-19-J: The sweep's one new item, Starlink's 1 Gbps Aviation Performance Kit for business jets,
  came from the discovery pass's financial-round query, not the queue: `starlink.com` rendered its usual
  blank JS shell and `cdn.syndication.twimg.com` 403'd on Musk's own reply post (continuing 2026-12-19-C
  the same day), so no first-party or whitelist-adjacent source was reachable; led with a directly-fetched
  Yahoo Finance mainstream piece, corroborated by two more directly-fetched outlets (AVI-GO, a trade
  aviation-industry site, and Tesla North, an enthusiast blog classed `informal`), landing a clean SNR 4
  off `corroboration_2plus`. Deliberately left a third candidate corroboration source, basenor.com, out of
  the scoring sources entirely despite it also carrying consistent, directly-fetched facts: the standing
  2026-11-27-G precedent flags basenor.com as a low-quality content-farm domain to treat as unreliable by
  default, and two cleaner independent sources already cleared `corroboration_2plus` without it. Called
  `impact: "notable"` rather than `major` despite the literal "demonstrated first-of-kind capability offered
  on commercial terms" shape (1 Gbps doubling the prior 500 Mbps business-jet ceiling, explicit $20,000/
  $12,500-per-month pricing): no source stated this is the first gigabit-class aviation WiFi industry-wide,
  only that it doubles Starlink's own prior ceiling, so the lower-tier call applied per the standing
  when-torn-pick-the-lower-one rule. `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt
  ("merged 1 new, 0 updated, 0 held"), 1583 items up from 1582. Confirmed via a direct `jq` read of the new
  item's `snr`/`snr_trace`/`category`/`impact` fields (SNR 4, mainstream base plus `corroboration_2plus`,
  product/notable) and a `jq empty` parse check on all six touched data files (items, held, state,
  source_ledger, sources, candidates); held (19 entries) and registry-candidates were both unchanged (no
  held entries; the new item's crossfeed note correctly stated no registry-tracked metric was touched).
  Discovery pass ran an 8-query matrix covering the full required coverage. `bun run build` was not
  attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~7.5h gap, unfiltered full source list (2026-12-20)

- 2026-12-20-A: A near-total-junk ~45-candidate queue (unflown Starship Flight 16 preview spam across a
  dozen Bluesky bots ahead of today's launch, unflown Ariane 62/MetOp-SG-B1 preview, SpaceX/Tesla merger
  stock chatter, an already-covered Shiyan-33 ASAT commentary piece, a Telesat Canada quote already in the
  standing Nov. 20 item) yielded nothing of its own; all 17 fetchable signals channels and 14 discovery
  queries also traced only to facts already published by prior same-day sweeps. The sweep's one new item,
  Japan's Dec. 9 domestic-rocket government procurement policy, came from a plain discovery-pass query
  ("Japan space company satellite announcement December 2026") whose top hit was a Nikkei Asia headline the
  queue never surfaced; chased past the window via the standing predates-window exception. New Space
  Economy's own write-up linked the actual Japanese Cabinet Office task-force PDF
  (`www8.cao.go.jp/space/taskforce/yusou/r8_kettei.pdf`), which rendered as corrupted binary via WebFetch
  but read cleanly (in Japanese) via the Read-tool-on-auto-saved-local-copy workaround, confirming the
  Nikkei framing exactly (government satellites get the core rockets "preferentially"; publicly-funded
  tech-demo satellites need a domestic rocket AND domestic site "in principle," with named exceptions for
  orbit/payload/schedule/reliability gaps, clear uneconomy, or international-agreement rockets) without
  the unconfirmed "60 satellites"/"30 launches a year" figures that only appeared in secondary Japanese
  commentary, not the primary document itself; left those numbers out per the copied-not-paraphrased rule.
  cao.go.jp is not on `FIXED_OFFICIAL_HOSTS` and doesn't end in `.gov`, so the PDF was classed `trade`
  rather than `official_record`, same standing non-US-government-domain workaround as `weare.sa.gov.au`
  (2026-12-18-G) and `eso.org` (2026-11-27-F); led with Nikkei Asia (`mainstream`) instead.
- 2026-12-20-B: A discovery-pass Europe query surfaced that the MetOp-SG-B1 Ariane 6 launch (already a
  standing item with a Dec. 17 ground-infrastructure scrub logged) scrubbed a SECOND time on Dec. 19/20 for
  high-altitude winds and reset to Dec. 22; `spaceflightnow.com`'s own "live coverage" page rendered a
  stale, pre-scrub-two snapshot on direct WebFetch (still describing the Dec. 17 scrub with "no new date
  announced"), while ESA's own watch-live article and a direct Launch Library fetch both gave the current
  Dec. 22, 01:36 CET status; worth extending the standing "live coverage" pages can serve a stale cached
  snapshot caution (2026-12-13-G) to treating ESA's own mission page, not a wire live-blog, as the
  tie-breaker when a launch's status is actively changing mid-sweep.
- 2026-12-20-C: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the update's target id was
  guessed as `2026-10-16-esa-metop-sg-b1-arrives-french-guiana`; the actual id is
  `2026-10-16-metop-sg-b1-arrives-kourou`); merged cleanly on the second attempt ("merged 1 new, 1 updated,
  0 held"), 1584 items up from 1583. Confirmed via a direct read of the new item's `snr`/`snr_trace`/
  `category`/`impact` fields (SNR 4: mainstream base 3 plus `corroboration_2plus` from the Cabinet Office PDF
  and New Space Economy, both correctly resolved to the registered JAXA and Mitsubishi Heavy Industries
  organization entities) and the MetOp-SG-B1 item's grown `sources` (4, up from 2) and new `updates` entry,
  SNR correctly unchanged at its first-party ceiling of 5, plus the sweep log's three unrelated
  persistence-bump `snr_movements` entries and a `jq empty` parse check on all seven touched data files
  (items, held, state, source_ledger, sources, candidates, registry-candidates); held (19 entries) and
  registry-candidates were both unchanged (no held entries; the new item's crossfeed note correctly stated
  no registry-tracked organization-vitals field was touched by a government procurement policy). `bun run
  build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~7.5h gap, unfiltered full source list (2026-12-20, second)

- 2026-12-20-D: A 13-query discovery matrix (full launch/financial/incident/regulatory/non-US coverage)
  surfaced a genuine gap no prior sweep had drafted: Viasat and Space42 formally incorporated their Equatys
  direct-to-device venture on Dec. 9 and named Viasat prime contractor on a deal worth up to $2.6 billion for
  160 satellites plus ground segment, found via a plain "space company funding round December 2026" query, not
  the harvested queue. The Dec. 14 Rocket Lab item ($591M for the 160 satellite buses) never mentioned this
  parent contract or its $2.6B figure, and a company-name grep of `items.json` confirmed the Sept. 16 ($1B
  commitment) and Oct. 28 (Terrestar MoU) Equatys items were the only prior coverage; chased to its actual
  Dec. 9 date per the predates-window exception, led on Viasat's own press release (first_party, viasat.com
  matching the registry-recorded domain exactly), corroborated independently by SatNews and Via Satellite.
  Needed two `dedup_distinct` entries (the Dec. 8 Australia ground-station contract, the Dec. 14 Rocket Lab
  buses subcontract) for the standing same-company-plus-category-within-7-days heuristic.
- 2026-12-20-E: Several same-day queue/discovery leads traced to stale or already-published ground, worth
  noting as a batch: a Druckenmiller/Duquesne "SpaceX stake" CryptoBriefing piece restated a Nov. 16-filed
  Q3 13F already covered by other outlets back on Nov. 18, the same shape as the Millennium Management/Nvidia
  13F precedents (2026-11-29-B) but stale enough (over a month, a small $30.5M stake) to leave undrafted
  rather than chase; a "U-Space raises E24M Series A" lead (sesamers.com, 403'd directly) traced via
  WebSearch to a Nov. 12 original announcement, over a month stale and not large enough to clear the
  predates-window bar; and an Axios "Democrats target SpaceX" piece mentioning a SpaceX rebuttal letter
  "published Friday night" 403'd directly and on two mirrors (crayon.net, beloud.com), neither of which
  carried the letter's actual text, so it was left unattached per the standing
  never-draft-from-synthesis-of-an-unfetched-page rule rather than guess at an unverified on-record quote.
  LOXSAT 1 (Eta Space's NASA-backed cryogenic depot demo on a Rocket Lab Photon) is NET Dec. 21-31 depending
  on the source; left unpublished as not yet flown, same as the day's unflown Starship Flight 16 and Falcon 9
  Starlink 15-21 (both still inside their FAA launch windows at sweep time, 12:55 UTC, with the Flight 16
  window not opening until 20:45 UTC).
- 2026-12-20-F: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 1 new, 0
  updated, 0 held"), 1585 items up from 1584. Confirmed via a direct `jq` read of the new item's `snr`/
  `snr_trace`/`category`/`impact` fields (SNR 5, first_party ceiling off viasat.com) and a `jq` parse check
  on all six touched data files (items, held, state, source_ledger, sources, candidates); held (19 entries)
  and registry-candidates (3 entries) were both unchanged (no held entries; the new item's crossfeed note
  correctly stated this is a contract/incorporation event, not a funding round, M&A, status change, or
  headcount/valuation disclosure for Viasat, and Space42 has no registry profile). Signals pass covered 13 of
  17 fetchable channels (dropped the three months-stale bluesky legs plus the europeanspaceflight.com bare
  site as a harvester duplicate); discovery pass ran a 13-query matrix well beyond the required coverage.
  `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~4h gap, unfiltered full source list (2026-12-20, third)

- 2026-12-20-G: A per-channel whitelist-floor check, not just per-person: Jonathan McDowell's signals.json
  Bluesky channel (`planet4589.bsky.social`) is recorded `status: "exists_activity_unverified"`, not
  `verified_active`, unlike his X channel and his personal site. `matchWhitelistChannel` in
  `scripts/finalize-sweep.ts` only credits sources living under a verified-active channel URL, so a
  genuine McDowell Bluesky post (flagging odd orbit-lowering in an Amazon Leo LE-04 satellite batch, "too
  early to conclude a problem") had to be classed `informal`, not `whitelist`, landing a bare SNR 1 rather
  than the observer floor of 4; attaching it as `whitelist` would have been rejected at finalize. Worth
  checking a specific channel's own status field, not just the person's `whitelist: "yes"` flag, before
  classing any signals-pass source, especially for people (like McDowell) ingested across multiple channel
  types with different verification states.
- 2026-12-20-H: A near-total-junk ~59-candidate queue (entirely unflown Starship Flight 16 launch-preview
  spam across a dozen Bluesky bots and Google News hits ahead of today's catch attempt, SpaceX/Tesla stock
  and Trump-Account-share chatter, off-topic Futurism filler, an ISRO 2026-recap listicle) yielded nothing
  of its own; both of the sweep's new items came from outside the harvested queue entirely. The signals
  pass's one genuine find (the McDowell Amazon Leo anomaly above) needed the public `getAuthorFeed` API
  under his real handle, `planet4589.bsky.social`; a bare `planet4589` actor query 400'd, and the bsky.app
  web page itself renders only the handle with no post content on direct WebFetch (standing pattern). The
  discovery pass's one genuine find, a Xi'an Jiaotong University study that China's Yaogan-50 02
  reconnaissance satellite survived an August micrometeoroid/debris strike (75 debris pieces per US Space
  Force, 62 per the study, satellite kept working), needed three fetch attempts to source cleanly: the SCMP
  original 403'd directly but rendered fully via the `r.jina.ai` proxy (same standing workaround as the
  2026-12-18-J State Dept case, now extended from stale-cache pages to outright 403s), and the underlying
  arXiv preprint (arXiv:2612.16610) was findable by title-search and citable directly as a second, genuinely
  independent corroboration source distinct from SCMP's several syndicated mirrors (kiosknews.app, ua.news,
  successstories.news, matrixnews.in all explicitly credited SCMP and were left off the scoring sources as
  likely title-collapse duplicates rather than padding the source list). A GalaxySpace/ICEYE Benzinga-style
  funding roundup, a Dec. 7 Blue Origin financing mention, and an ESA/JAXA Dec. 2 cooperation framework all
  traced to stories already published by earlier sweeps.
- 2026-12-20-I: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (`draft.coverage` listed
  tag-tier strings `"connectivity"`/`"eo"` instead of category names; `coverage` must be drawn from
  `CATEGORIES`, not `tags`); merged cleanly on the second attempt ("merged 2 new, 0 updated, 0 held"), 1587
  items up from 1585. Confirmed via a direct `jq` read of both new items' `snr`/`snr_trace`/`category`/
  `impact` fields (Amazon Leo anomaly: SNR 1, `informal` base, no modifiers, incident/noise; Yaogan-50 02
  debris: SNR 4, `mainstream` base plus `corroboration_2plus`, incident/notable) and a `jq empty` parse
  check on all seven touched data files (items, held, state, source_ledger, sources, candidates,
  registry-candidates); held (19 entries) and registry-candidates (0 entries) were both unchanged (no held
  entries; neither new item's companies, Amazon Leo or none for the state-satellite item, had a
  crossfeed-eligible registry metric stated by any source this run). Signals pass covered 15 of 17
  fetchable channels; discovery pass ran an 11-query matrix covering the full required coverage plus two
  topic-specific follow-ups. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure
  update.

## Narrow re-check, ~4.5h gap, unfiltered full source list (2026-12-20, fourth)

- 2026-12-20-J: A near-total-junk 62-candidate queue was entirely Starship Flight 16 scrub coverage (SpaceX
  stood down for a ground-side propellant leak with Monday as the next attempt) across a dozen Bluesky bots
  and Google News hits, plus SpaceX/Tesla/Trump-Account stock chatter and two off-topic Futurism/BBC
  entries; it yielded nothing of its own, including two leads that traced to stale resurfacings once
  checked against `items.json`: a Yahoo "USSF-481 Mission Lifts Off" video actually covers the already-
  published Oct. 16 launch, and a Google News "ISRO Gaganyaan G1 CMUS" hit is the already-published July 12
  crew-module-uprighting qualification test, both indexed today with no new fact. An EO2DigitalTwin Google
  News entry (an EU-funded municipal digital-twin training project's Dec. 10 closing event, Marmara
  Municipalities Union) was out of scope entirely: no tracked commercial EO operator, an academic/training
  program rather than a dateable industry event.
- 2026-12-20-K: All three mandatory HTML sources (Planet Labs, BlackSky, EUSPA procurement) and 16 of 17
  fetchable signals channels (`europeanspaceflight.com` dropped as a harvester RSS duplicate,
  `.substack.com` 403'd) traced only to content predating `lastSweep`; Jeff Foust's bluesky surfaced one
  post inside the window (Robert Steinau's Senate-confirmed NASA IG nomination) but it was left undrafted
  as a routine personnel confirmation below the inclusion bar, not a commercial-space fact.
- 2026-12-20-L: Both of the sweep's items came from the discovery pass, not the queue or signals legs: a
  Gravitics/Axiom Space $270M Axiom Station cargo-deal expansion (axiomspace.com first-party release,
  independently corroborated by SpaceWatch.GLOBAL's own stated facts rather than a credited rewrite), and
  Australia's final confirmation it could not fund ESA's EPIC seat or accept either of two Vast Space
  alternatives for astronaut Katherine Bennell-Pegg. The Bennell-Pegg story is the resolution of the
  standing Oct. 23 counteroffer item two months later; patched as a living-document `update` with a full
  headline/explainer rewrite (the same ongoing-saga pattern as Rocket Lab/Iridium's stages) rather than a
  new item, since it is the same negotiation reaching its outcome, not a new event.
- 2026-12-20-M: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the new item's tagline at
  145 chars) and a second attempt (the update's patched tagline at 143 chars), both caught one at a time
  since the gate reports only the first violation; merged cleanly on the third attempt ("merged 1 new, 1
  updated, 0 held"), 1588 items up from 1587. Confirmed via a direct `jq` read of the new item's `snr`/
  `snr_trace`/`category`/`impact` fields (SNR 5, `first_party` ceiling off axiomspace.com, contract/notable)
  and the Bennell-Pegg item's grown `sources` (4, up from 2) and `updates` (1) arrays, SNR unchanged at its
  standing `corroboration_2plus` 4, plus a `jq empty` parse check on all seven touched data files (items,
  held, state, source_ledger, sources, candidates, registry-candidates); held (19 entries) and
  registry-candidates were both unchanged (no held entries; the new item's crossfeed note correctly stated
  a cargo-services contract value is not an organization-vitals metric for Axiom Space, and Gravitics has no
  registry profile). Signals pass covered 16 of 17 fetchable channels; discovery pass ran an 11-query
  matrix covering the full required coverage. `bun run build` was not attempted, per the 2026-09-09
  CLAUDE.md procedure update.

## Narrow re-check, ~7h gap, unfiltered full source list (2026-12-21)

- 2026-12-21-A: GAO's own decision pages are reachable directly at `https://www.gao.gov/docket/b-<number>.<n>`
  (gao.gov passes the anti-spoof `official_record` check automatically via the `*.gov` rule) even before the
  full redacted decision text is public; the docket page alone gives decision date, protester, outcome
  ("Denied"), and the solicitation number. Found the exact case number only via a whitelisted signals
  channel's own post (Marcia Smith/SpacePolicyOnline's bluesky linked a truncated `gao.gov/docket/b-424...`
  URL; the public `getAuthorFeed` API response carries the untruncated link text) rather than any search
  result, which only ever surfaced secondary write-ups repeating the September filing. Worth checking a
  whitelisted policy-tracker's own bluesky/site post for the primary docket link before accepting a
  secondary outlet's paraphrase as the best available source on a GAO protest resolution.
- 2026-12-21-B: A draft SpacePolicyOnline bluesky post ("Senate Clears NASA Authorization, Now To The
  President," surfaced fresh via the signals pass) turned out to already be captured verbatim in the
  standing Dec. 8 NASA Authorization Act item's own `updates[]` (added by an earlier sweep the same day,
  dated 2026-12-19); reading the item's current `updates[]` log before drafting an attach caught the
  duplicate before it was added to the draft, the same diff-against-current-copy discipline as
  2026-12-15-A/2026-12-19-I.
- 2026-12-21-C: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 4 new, 1
  updated, 0 held"), 1592 items up from 1588. Confirmed via a direct `jq` read of all four new items'
  `snr`/`category`/`impact` fields (SKY Perfect JSAT Penguin, Rocket Lab Electron reentry fireballs, SatNet
  Guowang group 32, LeoLabs two debris events: all SNR 4 off `corroboration_2plus`) and the Rocket Lab/GAO
  protest item's switched `source_url` (to the gao.gov docket, via the upgrade path; `snr` stayed pinned at
  4 since `snr_trace.base` stays keyed to the original mainstream lead per the standing 2026-12-05-N/
  2026-12-07-G upgrade-is-cosmetic precedent) and grown `sources` (6, up from 3) and `updates` (2, up from
  1) arrays, plus a `jq empty` parse check on all seven touched data files (items, held, state,
  source_ledger, sources, candidates, registry-candidates); held (19 entries) and registry-candidates (3
  entries) were both unchanged (no held entries; none of the four new items touched a crossfeed-eligible
  registry metric, each correctly noted rather than left silent). Signals pass covered 7 of 17 fetchable
  channels; discovery pass ran the full 8-query matrix. `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~10h50m gap, unfiltered full source list (2026-12-21, second)

- 2026-12-21-D: A near-total-junk ~110-candidate queue (Starship Flight 16 scrub coverage across a dozen
  Bluesky bots and Google News hits, SpaceX/Tesla stock and Trump-Account-share chatter, stale ISRO/PIB
  "space sovereignty" recirculation) yielded zero drafts of its own; all four new items and two enrichments
  came from the signals pass or open-web discovery past thin or missing queue headlines, confirming the
  standing pattern that a junk-heavy queue still rewards checking the reliable legs.
- 2026-12-21-E: SpacePolicyOnline's bluesky post on GAO denying Rocket Lab's Mars-telecom protest read as a
  fresh signals-pass find, but a direct read of the standing Sept. 11 item's own copy showed the prior
  same-day sweep (2026-12-21-A/B/C) had already folded in the identical denial via the upgrade path to the
  gao.gov docket; left unpatched. Diffing a candidate against the target item's CURRENT content, not just
  its headline or a Bluesky repost's apparent novelty, caught this before wasting a draft slot.
- 2026-12-21-F: A Data Center Dynamics piece on Space Command nominee Lt. Gen. David Miller's Senate
  testimony that the Pentagon, not SpaceX, controls the Starshield/Space Data Network constellation traced
  to a Dec. 10 confirmation hearing no prior sweep had drafted, even though DefenseScoop, SatNews, and the
  Washington Examiner all covered it within days. Chased to the actual Dec. 10 hearing date per the
  standing notable-gap rule rather than dated on today's recirculation.
- 2026-12-21-G: The AT&T/T-Mobile/Verizon direct-to-device joint venture (formed Oct. 2) named AST
  SpaceMobile its first strategic satellite partner, a genuinely new vendor-selection event found via the
  discovery pass's funding-round query, not the queue; needed `dedup_distinct` against both the Oct. 2
  JV-formation item and the Dec. 14 AST/AT&T voice-handoff item despite the latter sharing a different
  category.
- 2026-12-21-H: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 4 new, 2
  updated, 0 held"), 1596 items up from 1592. Confirmed via a direct `jq` read of all four new items'
  `snr`/`category`/`impact` fields (ISRO/CMUS: SNR 5 first-party ceiling; AST/carrier-JV and Space
  Command/Miller: SNR 4 off `corroboration_2plus`; Tamil Nadu Space Tech Fund: SNR 4) and both updated
  items' grown `sources`/`updates` arrays (ESA IMM26 crew-capsule call: 6 sources/2 updates, SNR unchanged
  at its first-party self-floor ceiling of 5; NRECA/BEAD letter: 8 sources/4 updates, SNR unchanged at 4),
  plus a `jq empty` parse check on all seven touched data files (items, held, state, source_ledger,
  sources, candidates, registry-candidates); held (19 entries) was unchanged (no held entries; none of the
  four new items' companies had a registry profile with a like-for-like crossfeed metric this run, Agnikul
  Cosmos's registry profile included, since the Tamil Nadu grant is a shared disbursement, not an
  individually-stated funding round). Signals pass covered 10 of 17 fetchable channels; discovery pass ran
  an 8-query matrix covering the full required coverage. `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~47min gap, unfiltered full source list (2026-12-21, third)

- 2026-12-21-I: A near-total-junk 28-candidate queue (Starship Flight 16 launch-preview coverage, a dozen
  Google News SpaceX/Trump-Account stock-chatter hits, an off-topic Mars-face explainer, a NASA NIAC
  speculative-tech grant video, a stale Indian Express recap of the already-published Dec. 18 Gaganyaan
  CMUS test) yielded one genuine find: a Google News "Mexico seeks to make SpaceX pay for rocket debris
  cleanup in Gulf" (UPI) lead traced to a Dec. 7 document submitted to the FAA by seven Mexican agencies
  (Navy Secretariat warning of up to 50 debris pieces/year as Starship scales from 25 to 456 annual
  launches and 912 landings, up to 2,000 hours/year of maritime restrictions), independently corroborated
  by Infobae (citing Fabrica de Periodismo's reporting on the 16-page filing); folded as a `copy` update
  onto the standing Dec. 2 Mexico/Profepa protocol item (new facts, same ongoing dispute) rather than a new
  item, 2 sources up from 2 to 4, SNR unchanged at its capped `corroboration_2plus` 4. A same-day
  broadbandbreakfast.com "SpaceX Urges Congress to Cancel the BEAD Program" Google News lead and an ISRO
  "Gaganyaan splashdown systems" lead both turned out to already be folded into standing items by the SAME
  DAY's two earlier sweeps (16:31 and before) once checked against each item's current `updates[]` and a
  companion WebSearch for the underlying test date, extending the standing diff-against-current-copy
  discipline (2026-12-21-B/E) to same-day, not just cross-day, re-checks.
- 2026-12-21-J: An 8-query discovery matrix (launch/vehicle, funding, incident/regulatory, China/India/
  Europe, M&A, EO-contract) surfaced zero genuinely new candidates in this narrow window; every hit traced
  to an item a prior sweep had already published within the last two weeks (Blue Origin's $10B round, MDA/
  CLS close, MaiaSpace's ESA contract, EMSA/Airbus, Rocket Lab's Iridium close, GuoWang batch 32),
  confirming that on a sub-hour gap the discovery pass mostly serves as a negative-coverage check rather
  than a find generator.
- 2026-12-21-K: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new, 1
  updated, 0 held"), 1596 items unchanged in count. Confirmed via a direct `jq` read of the Mexico/debris
  item's grown `sources` (4, up from 2) and new `updates` entry, SNR unchanged at 4, plus a `jq empty`
  parse check on all seven touched data files (items, held, state, source_ledger, sources, candidates,
  registry-candidates); held (0 entries, confirmed against `state.json`'s own sweep-log `held: 0`) was
  unchanged. Signals pass covered 14 of 17 fetchable channels (dropped Marcia Smith's and Anatoly Zak's
  duplicate bluesky legs, and Andrew Parsonson's bare site as a standing harvester duplicate); Andrew
  Parsonson's bluesky profile 403'd via the public `getAuthorFeed` API on this run, unlike prior sweeps.
  `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~4h gap, unfiltered full source list (2026-12-22)

- 2026-12-22-A: A near-total-junk ~40-candidate queue (Starship Flight 16 booster-catch coverage across a
  dozen Google News/Bluesky hits, SpaceX/Trump-Account stock-gift chatter, two Go-for-Launch/TBC future
  scheduling notices for Smart Dragon 3's Geely Constellation Group 07, Dec. 27, and Rocket Lab's BlackSky
  Gen-3 7, Dec. 26) yielded nothing of its own; the standing Starship Flight 16 item (published by the
  immediately prior same-day sweep, disputed via a registry crossfeed tie already queued) needed no update,
  since the scheduled ship-catch attempt (~19:45 UTC Dec. 22) was still ~14 hours out at sweep time.
  BlackSky's Dec. 17 "first-light within 36 hours" press release, surfaced fresh via the HTML fetch of
  blacksky.com, turned out to already be fully folded into the Dec. 14 Gen-3 6 launch item's own copy and
  `updates[]` by an earlier sweep; diffing against the item's current content before drafting an attach
  caught the duplicate.
- 2026-12-22-B: A Google News "Kinetica-1/Starlink near-collision" lead (Michael Nicolls quoted on
  ephemeris-sharing risk, CAS Space's response) read as a fresh incident candidate, but Gizmodo's own
  article dated the encounter and its report to December 2025, and Wikipedia's Kinetica 1 launch log
  confirmed the underlying mission (Flight 11, Dec. 10, 2025, Jiuquan) is over a year old; several
  low-quality blogs (dailygalaxy, gagadget, pottingshed, tallwire) were recirculating it under 2026-dated
  headlines with no new development. Checking the primary launch-log date before drafting caught a stale
  resurfacing that would otherwise have published as a false "new" incident.
- 2026-12-22-C: An 8-query discovery matrix (launch, financial, incident/regulatory, China, India, Europe,
  EO-contract, plus a Morgan Stanley follow-up) surfaced one genuine gap: Morgan Stanley's Adam Jonas-led
  team set a $300 SpaceX price target (Overweight) on a 2027 Starship-cadence forecast (launch frequency
  "more than once every five days" by end-2027), covered by Seeking Alpha and Yahoo Finance around Dec. 21;
  every other lead (Blue Origin's $10B round, Planet's EU deal, ESA's crew-transport mandate, NeuralAgent
  CASAS, the FCC reciprocity vote, Airbus/OHB's German missile-warning deal, Satellogic's NewSat sale)
  traced to stories already published earlier that same day. A parallel BigGo Finance write-up bundled a
  same-week Morgan Stanley space-sector note (Firefly cut to $26, Rocket Lab trimmed to $103, a
  sector-wide launch-capacity-crunch figure) under the same headline; since the two notes' analysts and
  exact dates could not be cleanly disentangled from secondary sources alone, only the figures directly
  confirmed via Yahoo Finance and Seeking Alpha (both naming Adam Jonas) were used in the item's copy,
  leaving the Firefly/Rocket Lab figures out rather than risk misattributing them to the wrong analyst/note.
  ESA's own live-launch page and a Launch Library fetch also confirmed a fourth MetOp-SG-B1 scrub (Dec. 22
  pushed to Dec. 23, 01:36 CET, high-altitude winds), patched onto the standing Oct. 16 item as a copy
  update since the same two source URLs were already attached from the prior scrub.
- 2026-12-22-D: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 1 new, 1
  updated, 0 held"), 1602 items up from 1601. Confirmed via a direct `jq` read of the new item's `snr`/
  `snr_trace`/`category`/`impact`/`kind` fields (SNR 4, mainstream base off Yahoo Finance plus
  `corroboration_2plus` from Seeking Alpha and BigGo Finance, financial/notable/commentary) and the
  MetOp-SG-B1 item's `updates` (3, up from 2) with `snr` unchanged at its first-party ceiling of 5, plus a
  `jq empty` parse check on all seven touched data files (items, held, state, source_ledger, sources,
  candidates, registry-candidates); held (20 entries) and registry-candidates were both unchanged (no held
  entries; the commentary item correctly omitted the crossfeed block entirely per the commentary-exemption
  rule). Signals pass covered 5 of 17 fetchable channels (narrow gap, prior same-day sweep already thin);
  discovery pass ran the full 8-query matrix. `bun run build` was not attempted, per the 2026-09-09
  CLAUDE.md procedure update.

## Narrow re-check, ~9h12m gap, unfiltered full source list (2026-12-22, second)

- 2026-12-22-E: A near-total-junk ~40-candidate queue (Starship Flight 16 double-catch-attempt
  coverage across a dozen Bluesky/Google News hits, the Trump-Account SpaceX-share-donation saga
  recirculating at a new dollar figure, out of scope per the standing personal-philanthropy
  precedent) still yielded two genuine queue-sourced items read past thin excerpts: NASA's own
  Dec. 21 blog post on the ISS losing cooling Loop B to a pump fault (surfaced in the queue via
  NASASpaceflight's independent writeup, confirmed first-party via a direct nasa.gov fetch), and
  a Payload exclusive on Xona losing its PTS-02 test satellite and retiring Pulsar-0. The signals
  pass's SpacePolicyOnline bluesky leg independently corroborated the ISS story hours before the
  queue's NASASpaceflight entry, and Andrew Parsonson's own bluesky (distinct from the
  europeanspaceflight.com article the queue already carried) gave the UK/IRIS2 item its whitelist
  observer floor.
- 2026-12-22-F: Matrix News's rewrite of the Xona/Pulsar-0 story used a differently-worded headline
  from Payload's own ("Xona loses contact with test satellite..." vs. Payload's "Exclusive: Xona
  Loses Test Sat..."), which read as possibly independent on the headline alone, but a direct fetch
  found an explicit "Payload · 54 mins ago" credit line in a "Follow Satellite Navigation" footer
  plus a payloadspace.com-hosted image URL; correctly scored `crawl: "found_none"` at Payload's lone
  trade tier. Extends the standing outlet-credits-another-outlet-in-a-footer-not-just-body-text
  non-independence check (2026-11-03-G, 2026-11-30-I) to a new aggregator domain.
- 2026-12-22-G: China Daily's own writeup of the Fengyun-3H operational-service announcement shared
  the CGTN/CMA source facts but used different concrete examples (Sichuan earthquake monitoring,
  Heilongjiang wildfires) not in the CGTN piece, read as independently reported from the same CMA
  statement rather than a wire rewrite despite both ultimately citing the same government source;
  scored `corroboration_2plus` off two distinct mainstream/state-media outlets per the standing
  state-media-facts-of-record precedent (classed `mainstream`, not `official_record`).
- 2026-12-22-H: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 4 new,
  0 updated, 0 held"), 1606 items up from 1602. Confirmed via a direct `jq` read of all four new
  items' `snr`/`category`/`impact` fields (ISS Loop B: SNR 5, first_party ceiling off nasa.gov,
  incident/notable; UK/IRIS2: SNR 4, trade base plus the whitelist observer floor surviving
  `found_none`, regulatory/notable; Xona/Pulsar-0: SNR 2, trade base minus `corroboration_none`,
  incident/noise; Fengyun-3H: SNR 4, mainstream base plus `corroboration_2plus`, constellation/noise)
  and a `jq empty` parse check on all seven touched data files (items, held, state, source_ledger,
  sources, candidates, registry-candidates); held (20 entries) and registry-candidates were both
  unchanged (no held entries; none of the four new items' companies/entities, NASA, ESA, Xona Space
  Systems, or the China Meteorological Administration, had a registry profile with a like-for-like
  crossfeed metric this run). Signals pass covered 10 of 17 fetchable channels; discovery pass ran a
  7-query matrix covering the full required coverage. `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~2.5h gap, unfiltered full source list (2026-12-22, third)

- 2026-12-22-I: A GazeWire/Briev/Archyde/shattered.io/khanlist cluster of low-tier aggregator sites all
  claimed the enacted NASA Authorization Act of 2026 dropped a dedicated "Reaffirmation of the Space
  Launch System" section, but all of them appeared to be paraphrases of a single unfetchable Ars
  Technica piece (direct WebFetch and the `r.jina.ai` proxy both failed on arstechnica.com). Rather than
  drafting from that synthesis, directly diffed the actual bill text on congress.gov: the introduced
  House version (`BILLS-119hr7273ih.htm`) confirmed Sec. 203 was titled "Reaffirmation of the Space
  Launch System," while the signed enrolled text (`BILLS-119hr7273eh.pdf`, read via the auto-saved
  local-copy workaround) shows Sec. 203 is now "Rocket propulsion testing" with no SLS-reaffirmation
  section anywhere in Title II. This is a reusable technique for a claim about what legislative text was
  added or dropped: when the only coverage is unfetchable or low-tier, compare the actual introduced vs.
  enrolled bill text directly on congress.gov rather than trusting secondary synthesis, and cite the
  primary diff (official_record) instead of the inaccessible original report. Folded into the standing
  Dec. 8 NASA Authorization Act item as a no-bump update (already at its official_record SNR 5 ceiling).
- 2026-12-22-J: Two genuinely new items both collided with existing same-company-plus-category items in
  the window despite being obviously distinct on their face: an Airbus Netherlands Sparkwing GEO
  solar-array milestone for SWISSto12's HummingSat (found via the harvested SpaceNews queue entry)
  collided with the Dec. 18 SWISSto12/Astrum NEASTAR-1 CDR item on company SWISSto12 + category product;
  and a NASA plan to centralize Moon Base mission control, from a Dec. 21 JSC fireside chat with Gene
  Kranz and Administrator Jared Isaacman (found via Jeff Foust's bluesky reaction thread, chased to NASA's
  own first-party release plus independent Houston Public Media quotes), collided with the Dec. 16
  Boeing/Starliner-1 Atlas V stacking item on company NASA + category human-spaceflight. Both cleared with
  `dedup_distinct` on the first rejection. `bun scripts/finalize-sweep.ts` merged cleanly on the second
  attempt ("merged 2 new, 1 updated, 0 held"), 1608 items up from 1606. Confirmed via a direct `jq`/grep
  read of both new items' `snr`/`category`/`impact` fields (Sparkwing: SNR 2, trade base minus
  `corroboration_none` since the only pickup, orbital-wire.com, explicitly credited SpaceNews; NASA Moon
  Base mission control: SNR 5, first-party ceiling off nasa.gov) and the NASA Authorization Act item's
  patched `what_happened` and new `updates` entry with `snr` unchanged at 5. Signals pass covered 4 of 17
  fetchable channels given the narrow ~2.5h gap on this second sweep of the day; discovery pass ran the
  full 8-query matrix, every hit already published. `bun run build` was not attempted, per the 2026-09-09
  CLAUDE.md procedure update.

## Narrow re-check, ~11.5h gap, unfiltered full source list (2026-12-23)

- 2026-12-23-A: SpaceX's full Flight 16 double catch (ship caught ~22.5h after the standing item's
  booster-catch-only draft) needed a `rescore`, not a plain `attach`: a bare `attach` on an update leaves
  `snr`/`snr_trace` untouched entirely (checked the finalize-sweep source), so widening an existing item's
  source list only moves the score if the draft also attests `bump` or `rescore`. Used `rescore` with the
  full 8-source list rather than guessing a `bump` type, since the per-rule corroboration thresholds
  (2nd/4th source, mainstream pickup beyond the lead) aren't independently inferable from a trace that only
  ever shows one corroboration modifier regardless of source count; the standing `dispute` penalty carried
  through the rescore unprompted, as documented. Impact raised notable -> major to match the Flight 15
  half-success precedent (also major), since completing both catches clears a higher bar than either half.
- 2026-12-23-B: Arianespace has no registry organization profile, so no domain can ever classify as
  `first_party` for it regardless of which Arianespace-owned subdomain is cited; newsroom.arianespace.com's
  own launch-update post reclassified to `wire_pr`. Distinct from the registry-domain-mismatch case
  (SWEEP_MEMORY precedent for registered actors whose press lives on a different subdomain than the
  registry record): here the actor itself isn't registered at all, so `wire_pr` is correct, not a domain fix.
- 2026-12-23-C: A new item on a NASA Artemis III hardware-test schedule collided with THREE standing
  NASA/human-spaceflight items inside the 7-day window on the first finalize attempt (Moon Base mission
  control, Boeing Starliner-1 stacking, Moon Base exploration architecture), not just one; the gate lists
  every same-company/same-category collision at once, so pre-empting all of them in one `dedup_distinct`
  pass before resubmitting (rather than fixing one and resubmitting into the next) saves a finalize round
  trip when NASA human-spaceflight news is dense in the window.
- 2026-12-23-D: `bun scripts/finalize-sweep.ts` merged on the second attempt ("merged 1 new, 3 updated, 0
  held"), 1609 items up from 1608. Confirmed via a direct `jq` read of the new Artemis III item (SNR 5,
  first-party ceiling, human-spaceflight/notable) and the three updated items' `snr`/`impact`/`updates`
  fields (Starship: SNR 3 unchanged under the rescore since the dispute penalty reapplied, impact now
  major; ISS Loop B and MetOp-SG-B1: SNR unchanged at their first-party ceiling of 5) plus a `jq empty`
  parse check on all seven touched data files; held (0 entries) and registry-candidates were both
  unchanged. Signals pass covered 13 of 17 fetchable channels (one bluesky `getAuthorFeed` public-API
  fetch per channel, since WebFetch never renders bsky.app's JS shell directly); discovery pass ran the
  full 8-query matrix, every hit already published. `bun run build` was not attempted, per the 2026-09-09
  CLAUDE.md procedure update.

## Narrow re-check, ~9h gap, unfiltered full source list (2026-12-23, second)

- 2026-12-23-E: A near-total-junk ~127-candidate queue (Starship Flight 16 double-catch reaction across a
  dozen Bluesky bots and Google News hits, a dense SpaceX analyst-price-target/Nvidia-chip-deal/Tesla-
  merger stock-chatter cluster, a stale Pakistani-astronaut-in-China documentary recirculation, supermoon
  and Tesla-Autopilot-lawsuit filler) yielded nothing of its own; both of this sweep's new China/launch-
  adjacent finds (SpaceTY's Tianyi daily-monitoring claim, PLD Space's hot-fire/WDR test) came from the
  queue as direct CGTN/European Spaceflight feed entries but landed as `updates` on standing items, not new
  ones, once checked against `items.json`.
- 2026-12-23-F: The discovery pass's funding-round query surfaced a two-week-old gap: Tesla and SpaceX
  each filed an 8-K on Dec. 7 ending their merger talks ("unable to reach agreement on price and other
  terms"), a story this site had tracked heavily via bank price-target models (Barclays, RBC, ARK, BofA,
  Gary Black) but never itself published. Chased per the predates-window exception, dated on the actual
  Dec. 7 filing date, led on SpaceX's own 8-K. Worth flagging: both companies' 8-Ks live on sec.gov, and
  the corroboration-collapse code's `same_domain` rule folded them into ONE unit regardless of being two
  distinct filers' distinct documents (it collapses by registrable domain, not by filer); the item still
  scored correctly at the official_record ceiling of 5 off the surviving SEC source plus Fox Business
  corroboration, but a two-8-K SEC story will never get credit for "two SEC sources" under this rule, only
  one. Also found via the same pass: Dan Ives (now at "Yorkville Ives" in this timeline, not Wedbush)
  raised his SpaceX target to $250 from $225, citing the Starship double catch and still modeling the
  now-dead Tesla merger "just not at the price the committees could not agree on" — drafted as commentary
  distinct from the Dec. 21 Morgan Stanley note already on file.
- 2026-12-23-G: A signals-pass bluesky repost (ESA Space Transport, surfaced via Jeff Foust's own feed)
  flagged Ariane 6 VA272's reschedule to January 2027 and SpacePolicyOnline's feed flagged the Artemis III
  short-stack rollout; both read as fresh finds but were already folded into standing items by an earlier
  same-day sweep. Checking `items.json` before drafting caught both before they became wasted attach
  attempts.
- 2026-12-23-H: Two genuinely new items survived dedup only after `dedup_distinct`: the Tesla/SpaceX
  merger-talks item collided with the unrelated Nov. 30 SpaceX/Bloom Energy data-center item (same
  company, same `financial` category, inside 7 days of the Dec. 7 dated item), and the El Salvador
  Starlink D2D concession collided with THREE standing SpaceX `regulatory` items inside 7 days (Syria's
  license, the House Dems BEAD bill, the Starbase Louisiana permit timeline) — none related. Pre-empting
  all three in one `dedup_distinct` list, same as the 2026-12-23-C NASA/human-spaceflight case, saved a
  round trip.
- 2026-12-23-I: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (a `signalsPass.checked`
  entry used the substack `/feed` RSS URL instead of the exact fetchable-channel URL from
  `signals-context`, even though the underlying fetch 403'd) and a second attempt (the Tesla/SpaceX merger
  item's dedup collision above); merged cleanly on the third attempt ("merged 4 new, 2 updated, 0 held"),
  1613 items up from 1609. Confirmed via a direct `jq` read of all four new items' `snr`/`category`/
  `impact` fields (merger-talks-end: SNR 5 official_record ceiling; El Salvador D2D and LOXSAT 1 and Dan
  Ives commentary: all SNR 4 off `corroboration_2plus`) and both updated items' grown `sources`/`updates`
  arrays with `snr` unchanged, plus a `jq empty` parse check on all seven touched data files; held (20
  entries) was unchanged, and the registry-candidates queue picked up two `flag_refresh` proposals for
  Electron's `flights_total`/`flights_successful` (103/99) off the LOXSAT launch. Signals pass covered 7
  of 17 fetchable channels; discovery pass ran a 8-query matrix covering the full required coverage plus
  two financial follow-ups chasing the merger-talks lead. `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~5.5h gap, unfiltered full source list (2026-12-24)

- 2026-12-24-A: Three separate Google-News leads that looked like fresh finds all turned out to be
  stale resurfacings of stories this site already published verbatim: (1) "Gaganyaan Mission: Rs 6,709
  Crore Spent, ISRO Targets 2028" (News18) and an orbital-wire.com rewrite citing Mathrubhumi both just
  repeat Jitendra Singh's Dec. 23 Lok Sabha reply that a same-day earlier sweep had already folded into
  the standing 2026-11-20 G1-delay item's copy; (2) PEER's "Groups Call on FCC to Reconsider Approval for
  SpaceX to Launch One Million Data Centers" is the same July 8, 2026 Earthjustice/PEER/DarkSky/Environment
  America PEIS petition already published as `2026-07-08-earthjustice-fcc-orbital-data-center-peis`,
  recirculating under a new headline; (3) a Bluesky post citing a "LeoLabs briefing" on Resurs-P3/
  Cosmos-2562 maneuvers was reposting 2023-era LeoLabs/SpaceNews reporting with no 2026 development.
  Checking each one's actual dated content (Lok Sabha reply date, PEER petition date, the underlying
  LeoLabs tweet date) before drafting caught all three before they became duplicate or anachronistic items.
- 2026-12-24-B: A Rajya Sabha Standing Committee recommendation that ISRO build a round-the-clock
  farm-fire-monitoring satellite was left out as a non-binding policy suggestion, not a procurement
  decision or program milestone; no satellite has been ordered or committed to.
- 2026-12-24-C: A Motley Fool contributor's (Daniel Sparks, named author, byline confirmed) back-of-
  envelope SpaceX per-share valuation off the Starship double-catch savings was left out as the kind of
  individual-contributor stock-speculation piece prior sweeps have flagged as clickbait rather than
  commentary-worthy, distinct from an institutional analyst's published price target (Dan Ives, Morgan
  Stanley) which this site does treat as commentary.
- 2026-12-24-D: A "Bank of America resets SpaceX stock forecast" TheStreet headline (URL slug said
  "lowers", conflicting with the "resets" headline) 403'd directly and via the r.jina.ai proxy; the only
  verifiable BofA figure findable elsewhere was a stale Oct. 22 $235->$275 note already superseded by
  later targets. Left unpublished per the never-draft-from-synthesis-of-an-unfetched-page rule rather
  than guess which direction "resets" meant.
- 2026-12-24-E: The SpaceX/Nvidia "$250 billion of 2027 chips" NYT report (itself paywalled and
  unfetchable) was sourced via two independent syndications that both named and quoted the NYT report
  directly (Forbes via Yahoo Finance, Seeking Alpha), rather than treating either as first-party for
  SpaceX or Nvidia; scored mainstream base tier 3, `corroboration_2plus` to 4. Collided on first finalize
  attempt with two unrelated analyst-price-target items (Morgan Stanley, Dan Ives) on shared
  company+category+window; `dedup_distinct` cleared it since a reported commercial purchase plan and a
  stock price opinion are different underlying events even when both are about SpaceX's valuation story.
- 2026-12-24-F: A signals-pass substack URL must be the bare fetchable-channel URL from `signals-context`
  (`https://europeanspaceflight.substack.com`), not the `/feed` RSS variant, even when the underlying
  fetch is identical; reconfirms 2026-12-23-I's finding on a different channel.
- 2026-12-24-G: `bun scripts/finalize-sweep.ts` rejected the first attempt (the substack `/feed` URL
  above) and the second (the Nvidia item's two dedup collisions); merged cleanly on the third attempt
  ("merged 1 new, 2 updated, 0 held"), 1616 items up from 1615. Confirmed via a direct `jq` read of the
  new item's `snr`/`category`/`impact` fields (SpaceX/Nvidia: SNR 4, mainstream base plus
  `corroboration_2plus`, financial/major) and both updated items' grown `sources`/`updates` arrays with
  `snr` unchanged at each item's first-party ceiling of 5 (Starlink/Ukraine: Ukraine's on-record pushback
  via RFE/RL plus Sen. Blumenthal's Senate inquiry via CleanTechnica; ISS Loop B: Spaceflight Now's root
  cause and EVA-complexity detail), plus a `jq empty` parse check on all seven touched data files (items,
  held, state, source_ledger, sources, candidates, registry-candidates); held (0 entries) and
  registry-candidates were both unchanged (no held entries; the Nvidia item's crossfeed note correctly
  stated a chip-purchase report is not a funding/M&A/status/headcount fact for SpaceX's org profile).
  Signals pass covered 8 of 17 fetchable channels; discovery pass ran a 13-query matrix well beyond the
  required coverage. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~9h gap, unfiltered full source list (2026-12-24, second)

- 2026-12-24-H: An ~91-candidate queue was almost entirely SpaceX's own Starlink-Ukraine throttling
  admission recirculating across a dozen Google News mirrors (CNBC, Fortune, Aviation Week, Engadget,
  France 24, AeroTime, The Next Web, Barron's, TheStreet) plus Starship Flight 16 double-catch reaction
  bots; every mirror checked restated facts the standing Dec. 23 item already carried (the 80 mph cap,
  SpaceX's admission, Blumenthal's inquiry, Sienik's rebuttal), so none needed even a no-bump attach.
  Three genuine finds came from the signals pass and open-web discovery instead: a State Department FMS
  clearance for a $12 billion Saudi Arabia missile-warning/satcom system (state.gov itself passes the
  `official_record` anti-spoof check automatically as a `*.gov` domain, confirming the 2026-12-21-A
  pattern generalizes beyond gao.gov); a BofA analyst note on launch-capacity pricing power, sourced via
  a TradingView mirror that literally embeds the Seeking Alpha article ID in its URL (`tradingview.com/
  news/seekingalpha:<id>`, treat as the same source, not independent) plus a KuCoin "news flash" mirror
  crediting a different wire (Zhitong Finance, not Seeking Alpha) for genuine `corroboration_2plus`; and
  a Dec. 15 ISRO-KASA Joint Working Group first meeting on lunar/navigation cooperation, found via India
  Strategic and Indian Masterminds, chased past the window on the predates-window convention.
- 2026-12-24-I: Two single-mirror checks caught non-independent corroboration before it was drafted: an
  oninvest.com BofA rewrite explicitly said "according to Seeking Alpha," unlike the KuCoin mirror; and a
  Longbridge/state.gov pair both 403'd directly but opened cleanly via the `r.jina.ai/<url>` proxy,
  confirming the proxy workaround still generalizes to `state.gov` press pages, not just Federal
  Register/congress.gov documents as in prior entries.
- 2026-12-24-J: Andrew Parsonson's own bluesky (not his europeanspaceflight.com site, already covered by
  the harvester queue) carried French Space Minister Philippe Baptiste's on-record surprise at
  MaiaSpace's CEO swap, a genuine ministerial-reaction follow-up to the Dec. 17 item; folded in as a
  no-bump copy update (already at European Spaceflight's trade ceiling of 4). Separately, the State
  Department's own Dec. 21 ITAR fact sheet, re-read for a different fact than the original draft used,
  showed the same rule also creates dedicated paragraphs for loitering munitions and hypersonic glide
  vehicles, tightening weapons-system language even as it loosens civil satellite controls; worth
  re-reading a first-party fact sheet already on file for facts the first draft didn't extract, not just
  treating it as fully mined after the initial pass.
- 2026-12-24-K: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 3 new, 2
  updated, 0 held"), 1619 items up from 1616. Confirmed via a direct `jq` read of all three new items'
  `snr`/`category`/`impact`/`kind` fields (Saudi Arabia FMS: SNR 5 official_record ceiling,
  procurement/notable; BofA commentary: SNR 4 trade base plus `corroboration_2plus`, financial/notable;
  ISRO-KASA: SNR 4 trade base plus `corroboration_2plus`, partnership/notable) and both updated items'
  patched `explainer` fields with `snr` unchanged at each item's ceiling (MaiaSpace: 4; ITAR: 5), plus a
  `jq empty` parse check on all five touched data files (items, state, source_ledger, sources,
  candidates); held (0 entries) and registry-candidates were both unchanged (no held entries; all three
  new items' crossfeed facts lists were empty with notes, since none stated a country/founded/focus/
  status/website/funding/headcount fact for a registry-profiled organization). Signals pass covered 12 of
  17 fetchable channels, continuing to skip the three chronically stale bluesky accounts (chenryspace,
  tmfassociates, sciguyspace, now stale for 8+ consecutive sweeps) and the europeanspaceflight.com/
  substack legs as harvester duplicates; discovery pass ran the full 8-query matrix. `bun run build` was
  not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~2h39m gap, unfiltered full source list (2026-12-24, third)

- 2026-12-24-L: An ~91-candidate queue (Starship Flight 16 double-catch reaction, SpaceX/Tesla stock
  chatter, a dozen mirrors of SpaceX's own Starlink/Ukraine drone-warfare admission already fully captured
  by the standing Dec. 23 item) yielded nothing of its own; both new items came from the reliable legs
  instead. Vivienne Machi's Dec. 24 Aviation Week piece, "Space Force, Industry See Upswing For Orbital
  Maneuvering In 2027," is a year-ahead trend roundup (the only readable text, via the `r.jina.ai` proxy,
  was its lede comparing 2023 vs. current Senate testimony); left undrafted per the standing
  never-draft-from-synthesis-of-an-unfetched-page rule rather than draft from a WebSearch-synthesized list
  of programs (Firefly/DIU Elytra, Astroscale Provisioner/Tetra-5, a GEO satcom RFQ) the article itself was
  never actually read stating.
- 2026-12-24-M: A Google News "FTAI Aviation Stock Jumps 5% as Jefferies Spots SpaceX in a Texas Permit"
  lead traced to a genuine, if explicitly circumstantial, Jefferies analyst note (Sheila Kahyaoglu): a Nov.
  9 Texas air-permit application filed by an LLC described as SpaceX-linked lists 50 FTAI Aviation Mod-1
  turbines (1.2 GW of a 3.5 GW project), which Jefferies ties to FTAI's own $1.465B July master supply deal
  with J&F Power Systems. SpaceX is named in neither the permit nor either company's own disclosures, so
  this drafted as commentary (the attribution is "Jefferies says," not a confirmed fact) rather than an
  event, following the analyst-research-note precedent; needed `dedup_distinct` against all four existing
  SpaceX-financial items in the trailing week (Morgan Stanley, Dan Ives, the Nvidia chip report, BofA) on
  the gate's first rejection, none actually related.
- 2026-12-24-N: A discovery-pass Europe query surfaced ESA's own Dec. 17 contract with Thales Alenia Space
  to run the first study phase of HERAS, a proposed highly-elliptical-orbit satellite system for secure
  Arctic/polar communications; chased past the window on the predates-window exception since a five-month
  ESA study-contract award is a genuine, if modest, new program. `resilience.esa.int` (a subdomain of the
  registry-recorded `esa.int`) passed the `first_party` anti-spoof check cleanly. Needed `dedup_distinct`
  against the same-day Dec. 17 ESA/Thales Alenia Space Gateway-refuelling-module item (different contract
  entirely) and the Dec. 10 ESA/MaiaSpace Launcher Challenge item (same actor ESA, same `procurement`
  category, unrelated program) on the gate's first rejection.
- 2026-12-24-O: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the five dedup collisions
  above, across both new items); merged cleanly on the second attempt ("merged 2 new, 0 updated, 0 held"),
  1621 items up from 1619. Confirmed via a direct `jq` read of both new items' `snr`/`snr_trace`/`category`/
  `impact`/`kind` fields (HERAS: SNR 5, `first_party` ceiling off resilience.esa.int, procurement/notable;
  Jefferies/FTAI: SNR 4, mainstream base plus `corroboration_2plus` off three distinct outlets,
  financial/notable/commentary) and a `jq empty` parse check on all seven touched data files (items, held,
  state, source_ledger, sources, candidates, registry-candidates); held (20 entries) and registry-
  candidates (3 entries) were both unchanged (no held entries; neither new item's crossfeed facts list
  touched a registry-eligible field, both correctly noted rather than left silent). Signals pass covered 12
  of 17 fetchable channels; discovery pass ran the full 8-query matrix. `bun run build` was not attempted,
  per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~5h52m gap, unfiltered full source list (2026-12-24, fourth)

- 2026-12-24-P: A near-total-junk ~70-candidate queue (SpaceX/Tesla-merger stock chatter, Trump-Account
  philanthropy recirculation out of scope per the standing personal-philanthropy precedent, a dozen
  already-published Starship Flight 16 and Starlink/Ukraine mirrors) yielded one genuine queue-sourced item
  (a Long March 2C Yaogan 51-01/02/03 launch) and one signals-pass find: Andrew Jones's own bluesky surfaced
  CMSA's Dec. 24 announcement of China's full 2027 mission manifest (first Mengzhou and Lanyue uncrewed test
  flights), which the queue never carried at all. CMSA has no registry organization profile, extending the
  standing no-registry-entity-means-no-first_party pattern (Ford, NVIDIA, York Space) to a Chinese government
  agency: led on FlightGlobal (independent trade reporting, no Xinhua/CCTV credit line) rather than the
  Chinese-language wire copies, which all explicitly credited CCTV News and would not have counted as
  independent corroboration.
- 2026-12-24-Q: BehindTheBlack's own launch tally directly stated China's Dec. 24 Yaogan-51 launch was its
  91st successful orbital launch of 2026, breaking its 2025 record of 90; worth remembering a space-industry
  tracker's own stated tally (not a search-engine synthesis) satisfies the copied-not-paraphrased rule for a
  record figure even when the originating state-media report (Xinhua) doesn't itself state the record.
- 2026-12-24-R: A musknewsdesk.bsky.social bot posted (Dec. 24, 21:57-58 UTC) that "SpaceX postponed
  Starship's 16th test flight after a significant leak," more than 48 hours after Flight 16's own booster
  catch (Dec. 21) and full double-catch rescore (Dec. 23) had already published; treated as stale bot
  content recycling a pre-flight scrub attempt rather than a new development, since it directly contradicts
  the standing item's own confirmed outcome. A PhoneArena "Starlink 100x data density" piece citing a V2
  satellite spec traced to a March 2026 Starlink Mobile announcement, the same stale-resurfacing shape as
  2026-11-24-N/2026-11-27-E, just via a direct search rather than a search-engine synthesis this time.
- 2026-12-24-S: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 2 new, 1
  updated, 0 held"), 1623 items up from 1621. Confirmed via a direct `jq` read of both new items' `snr`/
  `snr_trace`/`category`/`impact` fields (Yaogan 51-01/02/03: SNR 4, mainstream base off Xinhua plus
  `corroboration_2plus`, the chinanews.com.cn mirror correctly wire-rewrite-collapsed against Xinhua at
  finalize despite being a different domain; CMSA 2027 manifest: SNR 4, trade base off FlightGlobal plus
  `corroboration_2plus`) and the ISS Loop B item's grown `sources` (8, up from 6) and `updates` (3, up from
  2) arrays with `snr` unchanged at its first-party ceiling of 5, plus a `jq` parse check on items, held,
  state, source_ledger, sources, and candidates. Held (20 entries) and registry-candidates were both
  unchanged (no held entries; neither new item's crossfeed facts list touched a registry-eligible field for
  CASC or CMSA, both correctly noted). Signals pass covered 7 of 17 fetchable channels (skipped the three
  chronically stale bluesky accounts, the europeanspaceflight substack/site harvester duplicates, and three
  unfetched channels given the narrow gap); discovery pass ran a 12-query matrix. `bun run build` was not
  attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~6h gap, unfiltered full source list (2026-12-25)

- 2026-12-25-A: A near-total-junk ~34-candidate queue (a dozen off-topic/joke/ad Bluesky "spacex launch"
  search hits, Musk/Trump-Account philanthropy recirculation out of scope per the standing
  personal-philanthropy precedent, a stale NASASpaceflight writeup of the already-published Dec. 17 Moon
  Base architecture release, a routine Starlink 15-21 scrub) yielded zero new items; all four genuine finds
  were enrichments to standing items, surfaced via a Google News lead (Musk/Panetta), open-web search off a
  thin bluesky excerpt (the KVOA data-center-appeal lead, which traced to two distinct stories: a terrestrial
  Cochise County, AZ land-use appeal against a SpaceX-linked "Colossus 3 Data Center," left out of scope as a
  non-space zoning matter, and a genuine FCC reconsideration petition against the Nov. 25 Starmind grant), a
  realteslanorth.bsky.social lead chased to its primary FAA-planning-document fact, and the signals pass's
  jfoust/spacepolicyonline bluesky legs.
- 2026-12-25-B: A SpaceX data center story thread needed disambiguating by its actual subject before
  drafting: KVOA's "SpaceX data center approval faces appeal from environmental groups" headline reads as
  the orbital Starmind fight, but the article itself is about a terrestrial 1,300-acre AI data center
  (Cochise County, AZ, Special Use Authorization SU26-22, Tombstone Resources LLC and SpaceX) with no
  satellite or launch nexus; left undrafted as a routine zoning appeal outside CLAUDE.md scope, distinct from
  the separate, genuine DarkSky/Environment America/PEER Dec. 23 petition for FCC reconsideration of the
  Starmind grant itself (Earthjustice's own filing PDF rendered as binary via WebFetch with no local
  pdftoppm available to re-read it, same shape as the standing PDF-local-copy workaround but this time a dead
  end; sourced instead to a successfully-fetched finance.biggo.com writeup plus a WebSearch synthesis of
  Earthjustice's and PEER's own press-release titles for the filer/date facts).
- 2026-12-25-C: Two bsky.app profile pages (`josefaschbacher.esa.int`, `marcolangbroek.bsky.social`,
  `jfoust.bsky.social`, `anatolyzak.bsky.social`, `andrewjonesspace.bsky.social`,
  `andrewparsonson.bsky.social`) all rendered blank JS shells on direct WebFetch as usual; the
  `public.api.bsky.app/xrpc/app.bsky.feed.getAuthorFeed?actor=<handle>&limit=N` endpoint worked cleanly for
  all six. A follow-up fetch of the same endpoint with a tight `limit` can also be asked directly for a
  specific post's raw `uri`/`cid` fields, letting the standard `at://did:.../app.bsky.feed.post/<rkey>` to
  `https://bsky.app/profile/<handle>/post/<rkey>` mapping construct a real, fetchable permalink for an attach
  entry when only the aggregate feed (not a numbered post list) is returned by a summarizing fetch.
- 2026-12-25-D: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new, 4
  updated, 0 held"), 1623 items unchanged in count. Confirmed via a direct `jq` read of all four updated
  items' unchanged `snr` (Starlink/Ukraine: 5, first-party ceiling; Starmind: 4, indirect-sourcing ceiling;
  Starship/Florida: 4; ISS Loop B: 5, first-party ceiling) and grown `sources`/`updates` arrays, plus the
  sweep log's six unrelated persistence-bump `snr_movements` entries and a `jq empty` parse check on all
  seven touched data files (items, state, held, source_ledger, sources, candidates, registry-candidates);
  held (0 entries) and registry-candidates were both unchanged (no new items, so no crossfeed attestations
  were required). Signals pass covered 11 of 17 fetchable channels (skipped the three chronically-stale
  bluesky accounts and the europeanspaceflight.com/substack harvester duplicates); discovery pass ran an
  11-query matrix covering the full required coverage. `bun run build` was not attempted, per the 2026-09-09
  CLAUDE.md procedure update.

## Narrow re-check, ~9h gap, unfiltered full source list (2026-12-25, second)

- 2026-12-25-E: Three "fresh-looking" Google News/discovery leads were confirmed stale recirculation on direct
  fetch, worth logging as a batch: the Rocket Lab "$3.57B order book" stock-blog pieces (shattered.io, 24/7
  Wall St.) just recycle the Nov. 9 Q3-earnings backlog figure already in the standing item's own headline;
  Russia's "Rassvet to finish by 2028" Defence Blog piece traces to a techradar.com article dated July 16,
  2026 (confirmed via direct fetch of its own byline), the exact same 156/2026-292/2027-318/2028 background
  figure set recirculating five months later under a current Google News date; ESA's "Moving space debris out
  of the way with OMLET" page is its own Feb. 2026 ESA TV item, not a Dec. 2026 development. A fourth,
  "NASA invites ISRO to join its Moon Base programme" (DD News), traced on a direct WebSearch to an August
  2026 announcement. Worth the general reminder that a Google-News-fresh date on even an aggregator-free,
  single-outlet result is not proof of age; check the actual article's own byline/dateline before drafting,
  especially for stock-blog "opportunity" pieces and institutional press pages that get periodically
  re-indexed.
- 2026-12-25-F: A CAST "Dongfanghong satellite supermarket upgrades to 2.0" Xinhua story (Zhuhai Airshow,
  Dec. 10, first rocket-purchase-intention listed alongside satellite components) was a genuine 15-day-stale
  gap no prior sweep had drafted, found via a plain "China commercial space launch contract" discovery query;
  chased per the predates-window exception and dated on the actual Dec. 10 unveiling. People's Daily Online's
  and a second Xinhua mirror's text was identical to the original (one wire dispatch); China Daily HK's own
  piece, differently worded, gave the genuine second corroboration leg.
- 2026-12-25-G: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 3 new, 1
  updated, 0 held"), 1626 items up from 1623. Confirmed via a direct `jq` read of all three new items'
  `snr`/`category`/`impact` fields (ANA/Starlink: SNR 4, trade base plus informal corroboration,
  partnership/notable; Hanwha/Jeju: SNR 4, trade base plus `corroboration_2plus`, financial/major; CAST
  satellite supermarket: SNR 4, mainstream base plus `corroboration_2plus`, product/notable) and the Morgan
  Stanley SpaceX item's grown `sources` (4, up from 3) and `updates` (1) arrays with `snr` unchanged at its
  non-first-party ceiling of 4, plus a `jq empty` parse check on all six touched data files (items, state,
  source_ledger, sources, candidates, held; registry-candidates and held both unchanged, no held entries, no
  crossfeed facts attested on any of the three new items since none of their companies, SpaceX/Viasat/Hanwha
  Systems/CASC, had a stated org-vitals fact touched). Signals pass covered 12 of 17 fetchable channels, no
  X-handle searches run (fetchable legs plus an 11-query discovery matrix covered the window). `bun run
  build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~2h47m gap, unfiltered full source list (2026-12-25, third)

- 2026-12-25-H: A Christmas Day near-total-junk ~22-candidate queue (SpaceX/Trump-Account stock-pledge
  chatter, Space.com holiday filler, stale GSLV-F18/NVS-03 and Russia/Rassvet-by-2028 re-indexing) and an
  8-query discovery matrix both yielded nothing: every genuine-looking lead (Blue Origin's $10B round, the
  FCC light-licensing order, Planet's EUR450M European defense contract, ESA's EUR260M crew resolution,
  CAS Space's Dec. 1 sea launch) was already published. A KBR/USGS $350M Earth-observation contract traced
  to a Jan. 5, 2026 announcement re-indexed under a current date; worth flagging alongside the standing
  stale-resurfacing precedents.
- 2026-12-25-I: A cluster of low-tier content-farm sites (pottingshed.org, paleon.org, ts2.tech,
  tallwire.com, greatlakesdaily.com, seaandjob.com, theridgewoodblog.net, none seen in this file before)
  recirculated a "Starlink debris anomaly" and a "Kinetica-1/Starlink near-miss" under current-sounding
  headlines and framing; both events actually occurred in December **2025**, a full year stale, confirmed
  by checking the underlying dates in each search result (the Register's own piece was dated 2025-12-23).
  Worth the general reminder that a wave of same-week pickups from previously-unseen low-quality blogs is
  itself a signal to check the underlying date before treating a story as fresh, extending the
  2026-11-27-E/2026-11-27-G stale-synthesis pattern to an entire cluster of copycat sites rather than one
  article or one unfetched source.
- 2026-12-25-J: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new, 0
  updated, 0 held"), 1626 items unchanged. Confirmed via `jq empty` parse checks on all four touched data
  files (candidates, source_ledger, sources, state); items, held and registry-candidates were all
  untouched (no new or updated items, so no crossfeed attestations were required). Signals pass covered 6
  of 17 fetchable channels given the ~2h47m narrow gap (rotating past the three chronically-stale bluesky
  accounts); discovery pass ran the full 8-query required matrix. `bun run build` was not attempted, per
  the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~6h gap, unfiltered full source list (2026-12-25, fourth)

- 2026-12-25-K: Two separate discovery-pass leads looked like genuine finds but were both confirmed
  year-stale on direct fetch, worth logging alongside the 2026-12-25-I cluster: a "LandSpace IPO
  application accepted" summary (newspaceeconomy.ca) traced to the Shanghai exchange's actual acceptance
  date of Dec. 31, **2025**, confirmed via chinabizinsider.com's own byline/publication-date fetch; and a
  "SpaceX lost contact with a Starlink satellite (35956), likely exploded" story (Techmeme/finance.biggo.com)
  traced to a finance.biggo.com page whose own stated publication date was **2025-12-22**, a full year
  before this sweep, despite reading as fresh in both the search snippet and a Techmeme aggregation. Always
  check an aggregator/analysis page's own stated publish date, not just whether the described event sounds
  current, before chasing a predates-window exception.
  Both the SBU item and the patent item needed one `dedup_distinct` each on the first attempt's dry run
  (same company SpaceX, same category, inside 7 days, against the Dec. 23 Starlink/Ukraine speed-cap item
  and the Dec. 19 Starlink Aviation Performance Kit item respectively); pre-empting both in the draft
  avoided a round trip.
- 2026-12-25-L: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 2 new, 1
  updated, 0 held"), 1628 items up from 1626. Confirmed via a direct `jq` read of both new items' `snr`/
  `category`/`impact` fields (SBU/Starlink-terminal-FSB: SNR 4, mainstream base plus `corroboration_2plus`,
  geopolitical/noise; SpaceX backhaul patent: SNR 4, `aggregator` base off Google Patents' USPTO mirror,
  product/noise) and the State Dept ITAR item's grown `sources` (6, up from 5) and `updates` (2, up from 1)
  arrays with `snr` unchanged at its official_record ceiling of 5, plus a `jq empty` parse check on all
  seven touched data files (items, held, state, source_ledger, sources, candidates, registry-candidates);
  held (0 entries) and registry-candidates were both unchanged (no held entries; neither new item's
  crossfeed facts list touched a registry-eligible field for SpaceX's org profile, both correctly noted
  rather than left silent). Signals pass covered 13 of 17 fetchable channels, continuing to skip the three
  chronically-stale bluesky accounts and the europeanspaceflight.com/substack duplicate; discovery pass ran
  a 10-query matrix covering the full required coverage. `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~6h gap, unfiltered full source list (2026-12-26)

- 2026-12-26-A: Zhu Yangzhu's 216-day Chinese crewed-endurance record (Shenzhou-23, surpassing the prior
  210-day mark) was judged out of scope on the same personnel/duration-record test as Lori Glaze's
  retirement (2026-12-06-B) and the Pakistani-astronaut precedent (2026-12-12): a government crewed-program
  milestone with no stated commercial-prime contract or market-access angle. Flag for Florian if Chinese
  crewed-endurance records specifically should read differently from the Western routine-personnel
  exclusions they're being matched against.
- 2026-12-26-B: A genuinely empty queue-plus-signals-plus-discovery sweep, worth logging as a clean
  reference case: the 32-candidate harvested queue was entirely launch-schedule bots, Flight 16 double-catch
  recirculation, and two ISRO "PM Modi congratulates" Google News entries that traced to already-published
  Sept. 4 (GSLV-F17/EOS-05) and Oct. 30 (GSLV-F18/NVS-03) launches; 10 of 17 signals channels and 3 X-handle
  searches surfaced only facts earlier same-day sweeps had already folded in (Starlink/Ukraine speed caps,
  ISS Loop B EVA reschedule, MetOp-SG-B1's fourth delay, MaiaSpace's CEO-swap reaction, PLD Space testing);
  and a 10-query discovery matrix covering the full required coverage found every apparently-fresh hit
  (MaiaSpace's Launcher Challenge signing, France/Airbus-Thales's IRIS contract, Airbus/OHB's German
  missile-warning deal, the FCC's light-licensing and spectrum-abundance items, JAXA's SDA satellite date,
  BepiColombo's Mio separation) already published, several of them weeks stale despite reading as
  today's-date hits (the France IRIS contract search result read as December but the underlying SpaceNews
  piece was dated Nov. 11; the NASA CSDA "eight new companies" X post was from June 18).
- 2026-12-26-C: The "SpaceX loses contact with Starlink satellite 35956" story (debris, rapid altitude drop,
  tumbling) recurred in a discovery-pass hit reading as fresh; already flagged year-stale (actual date
  2025-12-22) by 2026-12-25-K two sweeps earlier. Worth a standing note: this specific satellite-number story
  keeps resurfacing under current-sounding search snippets and should be treated as permanently stale absent
  a new, differently-numbered satellite or a differently-dated direct-fetched source.
- 2026-12-26-D: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new, 0
  updated, 0 held"), 1628 items unchanged. Confirmed via a direct `jq` read of the sweep log's two unrelated
  persistence-bump `snr_movements` entries (British Airways/Starlink, Ethiopia ET-RSS2, both 2 to 3) and a
  `jq empty` parse check on all seven touched data files (items, held, state, source_ledger, sources,
  candidates, registry-candidates); items, held, and registry-candidates were all otherwise untouched (no
  new or updated items, so no crossfeed attestations were required). Signals pass covered 10 of 17 fetchable
  channels; discovery pass ran a 10-query matrix covering the full required coverage. `bun run build` was not
  attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~8.4h gap, unfiltered full source list (2026-12-26, second)

- 2026-12-26-E: A classified Russian Soyuz-2.1b/Plesetsk launch (Defence Ministry boilerplate only, via
  Interfax) got a clean whitelist `observer` floor from Anatoly Zak's own bluesky post ("likely the 7th
  EKS-type early warning satellite"), posted independently of the MOD text rather than reposting it;
  his payload-identification floored the item at SNR 4 without needing RIA Novosti's near-identical MOD
  dispatch as a second source (which would likely have wire-collapsed against Interfax anyway). Worth
  the general pattern: for a bare Russian/Chinese MOD "satellite launched, purpose undisclosed" dispatch,
  check RussianSpaceWeb's bluesky for Zak's own payload read before reaching for a second state-media
  mirror that will probably collapse as one source.
- 2026-12-26-F: China News Service (chinanews.com.cn) and a Jiemian 快讯 explicitly crediting CCTV News
  both carried the identical headline for a Yaogan-56 04-09 launch; finalize correctly wire-collapsed them
  into one corroboration unit (the `title` field match worked as intended), landing SNR 3 (mainstream base,
  no lift) rather than 4. A reminder that attesting the verbatim headline on both scoring sources lets the
  gate catch a same-dispatch collapse the agent would otherwise have scored as two independent sources.
- 2026-12-26-G: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 3 new, 3
  updated, 0 held"), 1631 items up from 1628. Confirmed via a direct `jq` read of all three new items' `snr`/
  `category`/`impact` fields (Yaogan-56 04-09: SNR 3, mainstream base, wire-collapsed corroboration;
  EtherealX/Skyroot Tirupati facilities: SNR 4, mainstream base plus `corroboration_2plus`; Roscosmos/EKS:
  SNR 4, whitelist observer floor) and all three updated items' grown `sources`/`updates` arrays (ISS Loop B:
  5 updates; Starlink/Ukraine: 3 updates; Rassvet/EU sanctions: 2 updates), plus a `jq empty` parse check on
  all seven touched data files (items, state, held, source_ledger, sources, candidates,
  registry-candidates); held (0 entries) and registry-candidates (3 entries) were both unchanged (no held
  entries; none of the three new items' companies, CASC, EtherealX Exploration Guild, Skyroot Aerospace, or
  Roscosmos, had a crossfeed-eligible org-vitals fact stated by any source this run). Signals pass covered
  11 of 17 fetchable channels; discovery pass ran the full 8-query matrix. `bun run build` was not attempted,
  per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~3h gap, unfiltered full source list (2026-12-26, third)

- 2026-12-26-H: RussianSpaceWeb's own site (a signals-pass fetchable leg, not the bluesky search leg)
  surfaced a genuine predates-window gap no prior sweep had caught: Roscosmos's next-generation PTK
  (Orel) crew capsule prototype was destroyed Dec. 7 in its first integrated helicopter drop test at
  Vostochny when the parachute failed to deploy, per Anatoly Zak's independent reporting (corroborated by
  Defence24 and by ixbt.com's account of Roscosmos's own carefully-non-committal release). Drafted it, then
  pulled it before finalize: PTK/Orel is a purely sovereign Roscosmos program with no named commercial-prime
  contractor and no stated contract or market-access outcome, failing CLAUDE.md's human-spaceflight scope
  test ("active programs only, where contracts and outcomes affect commercial providers"), the same bar that
  put the Chinese Shenzhou-23 endurance record out of scope earlier the same day (2026-12-26-A). Worth the
  general reminder that a vehicle-development *failure* reads as more substantive than a personnel record
  but isn't automatically in scope on that basis alone; the commercial-angle test applies regardless of how
  newsworthy the underlying event looks. Flagging for Florian alongside 2026-12-26-A in case sovereign
  crewed-vehicle test failures (distinct from routine personnel milestones) should be read differently.
- 2026-12-26-I: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new, 0
  updated, 0 held"), 1631 items unchanged. Confirmed via a direct `jq` read of the sweep log's `signals`/
  `discovery` blocks and a `jq empty` parse check on all six touched data files (items, held, state,
  source_ledger, sources, candidates); items, held, and registry-candidates were all otherwise untouched (no
  new or updated items, so no crossfeed attestations were required). Signals pass covered 10 of 17 fetchable
  channels (skipped the three chronically-stale bluesky accounts, the europeanspaceflight.com/substack
  duplicates, and Jonathan McDowell's JSR page given the narrow ~3h gap); discovery pass ran the full
  8-query matrix, every hit either already published or confirmed stale on direct fetch (Spire Global's
  $33.2M NOAA task order was a Sept. 22, 2026 release whose Dec. 1 period-of-performance start date made it
  read as fresh; GalaxySpace's $2.17B Series C closed in February 2026). `bun run build` was not attempted,
  per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~5h gap, unfiltered full source list (2026-12-26, fourth)

- 2026-12-26-J: A near-total-junk ~32-candidate queue (Starship Flight 16 double-catch celebration reposts,
  repeated Starlink 15-21 launch-time-update bots at Vandenberg, two Launch Library entries both confirmed
  NET days out via a direct fetch of their own URLs, SpaceX stock-chatter/analyst clickbait) yielded nothing
  of its own. The discovery pass's financial query surfaced a genuine ~4-week-stale gap: EYCORE, a Warsaw SAR-
  radar-payload maker never before profiled on the site, closed an oversubscribed 75 million zloty ($18.3M)
  round on Nov. 30; SmallSatNews led (trade), Poland Insight gave genuinely independent corroboration (named
  different investors, no credit line to SmallSatNews), while orbital-wire.com's own writeup explicitly
  credited "satnews.com" and was left out of scoring sources as a non-independent rewrite. A separate
  discovery hit, "France awards $1.7 billion contract for next-generation spy satellites" (SpaceNews, Breaking
  Defense, MSN), read as fresh but is just a USD-converted restatement of the already-published Nov. 5
  EUR1.5B France/Airbus-Thales IRIS item; confirmed via a direct grep of `items.json` before drafting.
- 2026-12-26-K: A WebSearch synthesis fabricated a multi-part debris/collision narrative under the query
  "satellite debris incident regulatory December 2026": a "Chinese CZ-4B rocket body exploded Dec. 12,
  forcing a $12M ISS emergency maneuver" and a "OneWeb debris/Amazon Kuiper collision Dec. 28 triggering
  first-ever cascade-liability clauses" claim, the second citing a date two days AFTER the sweep itself
  (today is Dec. 26), an internal-consistency tell that the whole paragraph was invented rather than
  summarized from any real source; no fetchable page backed either claim on a follow-up check. Worth the
  general reminder that a search synthesis citing a future date for an already-happened event is a reliable
  sign the passage is fabricated outright, not just stale or conflated.
- 2026-12-26-L: SpacePolicyOnline's bluesky (the only fetchable channel with posts inside this narrow ~5h
  window) surfaced the Presidential Commission on the U.S. Space Academy submitting its report to the White
  House; a direct fetch of NASA Watch's own writeup confirmed no commercial company, contractor, or industry
  partner is named anywhere in the release, so it was left out of scope on the same no-stated-commercial-
  angle test as Lori Glaze's retirement (2026-12-06-B) and the National Academies workforce report, despite
  being a dateable federal-education-program milestone.
- 2026-12-26-M: Black Spade Acquisition III's own SEC 8-K (found via a `dedup_distinct`-free discovery check,
  not the queue) showed shareholders approved the Astrum Space SPAC merger Dec. 18 with 96.9% of represented
  votes, but redemptions pulled $163.07 million of the original $172.5 million trust, leaving only about
  $15.48 million for the combined company; folded into the standing Aug. 27 item as a no-bump attach+patch
  (official_record source, but the item's base tier stays pinned to the original trade lead since this is a
  plain attach, not an upgrade) rather than a new item, since it's the same SPAC deal reaching its next stage.
- 2026-12-26-N: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 1 new, 1 updated,
  0 held"), 1632 items up from 1631. Confirmed via a direct `jq` read of the new EYCORE item's `snr`/
  `snr_trace`/`category`/`impact` fields (SNR 4: trade base 3 plus `corroboration_2plus`) and the Astrum
  Space item's grown `sources` (3, up from 2) and `updates` (1) arrays with `snr` unchanged at 4, plus a `jq
  empty` parse check on all seven touched data files (items, held, state, source_ledger, sources, candidates,
  registry-candidates); held (20 entries) and registry-candidates were both unchanged (no held entries;
  EYCORE has no registry profile, correctly noted rather than left silent). Signals pass covered 11 of 17
  fetchable channels; discovery pass ran a 10-query matrix covering the full required coverage plus two
  free-slot rotations (Japan, FCC spectrum), both of which traced to a no-commercial-angle sovereign program
  and already-published items respectively. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md
  procedure update.

## Narrow re-check, ~6h41m gap, unfiltered full source list (2026-12-27)

- 2026-12-27-A: A near-total-junk ~25-candidate queue (Trump Account SpaceX-share-donation chatter, a wall
  of Starlink 15-21/Smart Dragon 3 launch-alert Bluesky bots, Starship Flight 16 celebration reposts) still
  yielded two genuine flown launches: a routine Starlink batch from Vandenberg (led on Spaceflight Now's own
  direct-fetched live-coverage page rather than the thinner BASENOR/Bluesky queue entries) and Geespace's
  Geely-07 constellation batch on a sea-based Smart Dragon 3, the first time this site has covered Geely's
  own satellite IoT program despite the Launch Library mission title implying six prior "Group" launches.
  Both needed `dedup_distinct` against the standing Dec. 19 Amazon Leo LF-04 and Dec. 21 Starship Flight 16
  items purely on shared company SpaceX + category `launch` within 7 days; the Starlink item alone, not
  Geespace's unrelated company, tripped the heuristic.
- 2026-12-27-B: Two independent WebSearch syntheses fabricated or misattributed facts that a direct fetch
  then disproved, worth logging as a pair: a "the 12 spacecraft complete the first part of Geely's
  constellation" framing (plus a fabricated "240 satellites total, 75 in orbit" figure attributed to
  newspaceeconomy.ca) appeared in search summaries but was absent from both the directly-fetched Global
  Times article and the newspaceeconomy.ca page itself; left both claims out of the item entirely. Separately,
  a Moneycontrol "Razor Crest MK1 ... 150-acre facility" lead that read as a fresh Dec. 27 story traced via
  several outlets (thedeeptech.in, Deccan Chronicle, Plutus IAS) to the same Dec. 25 CM-inauguration event
  already published as `2026-12-25-etherealx-skyroot-tirupati-facilities`; the specific engine-spec figures
  (Pegasus 80 kN, Stallion 1.2 MN) traced further back to a thedeeptech.in piece independently dated Oct. 28,
  2026, two months stale and from a different (likely earlier, informal) facility reveal, not this week's
  reporting. Left unattached rather than graft Oct.-dated specs onto the Dec. 25 story.
- 2026-12-27-C: Confirmed PIB's "Strengthening India's Space Sovereignty" backgrounder (first flagged stale
  2026-12-08-J, originally posted 14 Aug 2026) is a permanently-recurring Google News resurfacing, the same
  shape as the Starlink satellite-35956 case (2026-12-26-C): it reappeared again today under a fresh-looking
  Dec. 27 timestamp with identical content. Treat any future hit on this exact PIB headline as stale on
  sight without a fresh fetch.
- 2026-12-27-D: The signals pass's SpacePolicyOnline bluesky leg surfaced NASA's "go" confirmation for the
  next ISS Loop B spacewalk hours before any queue entry carried it; folded into the standing Dec. 21 item as
  a no-bump `copy`+attach update. `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the two
  SpaceX+launch dedup collisions above); merged cleanly on the second attempt ("merged 2 new, 2 updated, 0
  held"), 1634 items up from 1632. Confirmed via a direct `jq` read of both new items' `snr`/`snr_trace`/
  `category`/`impact` fields (Starlink 15-21: SNR 4, trade base off Spaceflight Now plus `corroboration_2plus`
  from 3 distinct sources; Geespace/Smart Dragon 3: SNR 4, mainstream base off Xinhua plus
  `corroboration_2plus`) and both updated items' grown `sources`/`updates` arrays (Avio/IRIDE: 3 sources, 3
  updates; ISS Loop B: 13 sources, 6 updates), plus a `jq empty` parse check on all seven touched data files
  (items, held, state, source_ledger, sources, candidates, registry-candidates); held (20 entries) and
  registry-candidates (3 entries) were both unchanged (no held entries; neither new item's company, SpaceX or
  Geespace, had a registry profile with a like-for-like crossfeed metric this run). Signals pass covered 10
  of 17 fetchable channels; discovery pass ran the full 8-query matrix, every other hit already published.
  `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~8.5h gap, unfiltered full source list (2026-12-27, second)

- 2026-12-27-E: An X-handle search for Sandra Erwin surfaced a genuine gap the harvested queue never carried: a Dec.
  24 SpaceNews piece on SpaceX's own briefing document (already the standing Dec. 23 Ukraine speed-cap item's lead
  source) stating it has "worked beyond the pace initially dictated by the DOW" to accelerate Space Data Network
  satellite launches "to an unprecedented rate, indeed at a record pace even for SpaceX," displacing some of
  SpaceX's own commercial Starlink launches. Re-read the already-attached first-party PDF (fetched via the
  auto-saved local-copy Read-tool workaround, same as the congress.gov/state.gov PDF precedents) for the exact
  paragraph rather than treating the item as fully mined after its initial draft, continuing the 2026-12-24-J
  pattern; folded in as a no-bump copy-only update needing no new source attach since the fact was already in the
  item's own lead document.
- 2026-12-27-F: A SoftBank/SpaceX Starlink Mobile V2 Japan contract (signed Dec. 24, surfaced via a WebSearch
  rather than the harvested queue or any fetchable signals channel) chased cleanly past the 3-day predates-window
  gap: SoftBank's own press release (softbank.jp) cannot classify `first_party` since SoftBank has no registry
  organization profile, the same no-registry-entity pattern as Ford/NVIDIA/York/CMSA; led instead on Impress's
  k-tai.watch (an established Japanese telecom trade outlet) as `trade`, with SoftBank's own page attached
  `informal` and a Yahoo Finance piece attached `mainstream` for genuine `corroboration_2plus`, mirroring the
  Sept. 15 KDDI Starlink Mobile V2 item's exact scoring shape (SNR 4, trade base 3 plus corroboration). A
  companion NTT Docomo V2 deal turned up in the same search but traced to an Aug. 17 Telecompaper piece, over
  four months stale and not itself major/seismic enough to warrant a predates-window chase; left undrafted.
- 2026-12-27-G: Andrew Parsonson's bluesky repost of his own "ArianeGroup Expands Toulouse Facility" piece (Dec.
  22 publish date) read as a fresh capacity-expansion story (ammonium perchlorate production up 60%, 5,000 to
  8,000 tonnes/year, for Ariane 6/Vega C cadence growth) but traced, via a French-language search, to an April 9,
  2026 Toulouse building-permit authorization already reported in full by MediaCités in June 2026; European
  Spaceflight's Dec. 22 English write-up was the first English-language coverage, not a new development. Left
  undrafted as stale recirculation despite being genuinely new to this site's own coverage, since the underlying
  event itself is 8+ months old and already public. Worth the general reminder that "first English coverage of an
  old story" is not the same test as "new information" when the original-language reporting already fully covered
  the facts months earlier.
- 2026-12-27-H: A same-day Rocket Lab Electron/BlackSky Gen-3 7 launch (liftoff 13:56 UTC) was still in Launch
  Library's "in flight" status with no deployment confirmation from any source by sweep time; left undrafted
  rather than publish an unconfirmed outcome, to be picked up (with its actual success/failure facts) by a later
  sweep once resolved.
- 2026-12-27-I: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (`draft.coverage` used tags,
  "connectivity"/the update's "geopolitical" needed to be the categories not tags; fixed to `["contract",
  "geopolitical"]`); merged cleanly on the second attempt ("merged 1 new, 1 updated, 0 held"), 1635 items up from
  1634. Confirmed via a direct `jq` read of the new SoftBank item's `snr`/`snr_trace`/`category`/`impact` fields
  (SNR 4, trade base 3 off k-tai.watch plus `corroboration_2plus` from 3 distinct sources, contract/notable) and
  the Ukraine speed-cap item's unchanged `snr` (5, first-party ceiling) with `updates` grown to 4 (up from 3) and
  `sources` unchanged at 8 (no new URL attached, since the new fact came from the already-cited lead document),
  plus a `jq empty` parse check on all seven touched data files (items, held, state, source_ledger, sources,
  candidates, registry-candidates); held (20 entries) and registry-candidates (3 entries) were both unchanged (no
  held entries; the new item's crossfeed facts list was empty with a note, since SoftBank has no registry profile
  and the deal states no funding/M&A/status/headcount fact for SpaceX's). Signals pass covered 11 of 17 fetchable
  channels; discovery pass ran a 10-query matrix covering the full required coverage. `bun run build` was not
  attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~3h gap, unfiltered full source list (2026-12-27, third)

- 2026-12-27-J: A Business Insider interview on Meridian Space's CEO was only readable via Khanlist, an
  aggregator mirror that explicitly credits Business Insider by name with a link; classed the source
  "Business Insider (via Khanlist)" at `mainstream` tier rather than `informal`, extending the Benzinga/
  Longbridge republication-attribution pattern (2026-11-28-I) to a new mirror/outlet pair. Meridian Space's
  own Nov. 17 GlobeNewswire release (readable only via the `r.jina.ai` proxy, direct fetch 403'd) gave
  genuine, independent corroboration of the company's October test-satellite launch and CEO identity,
  landing a clean `corroboration_2plus` despite the item never clearing a true second INDEPENDENT report of
  the CEO's actual quotes.
- 2026-12-27-K: The same Dec. 21 Johnson Space Center fireside chat that produced the standing NASA
  Moon-Base mission-control item also contained a distinct, separately newsworthy Isaacman quote (Space
  Force will need to protect Moon Base astronauts) that only surfaced via a different secondary outlet
  (Stars and Stripes) covering the same event, not via re-reading NASA's own already-cited release;
  folded in as a no-bump attach+patch. Extends the standing re-read-an-already-attached-document-for-a-
  missed-paragraph practice (2026-12-24-J, 2026-12-27-E) to a case where the missed fact lives in a
  different outlet's coverage of the same primary event, not in the cited document itself: worth checking
  other contemporaneous coverage of an already-published event's own source venue/date, not just the cited
  URL, for a second quote the first draft didn't extract.
- 2026-12-27-L: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (one tagline at 141
  chars); merged cleanly on the second attempt ("merged 3 new, 2 updated, 0 held"), 1638 items up from
  1635. Confirmed via a direct `jq` read of all three new items' `snr`/`category`/`impact`/`kind` fields
  (Rocket Lab Electron 105th mission: SNR 4, `wire_pr` base plus aggregator corroboration, launch/notable;
  Chanos commentary and Meridian Space commentary: both SNR 4 off `corroboration_2plus`) and both updated
  items' grown `sources`/`updates` arrays (Geespace: 5 sources, 1 update, impact noise to notable; NASA
  Moon Base mission control: 3 sources, 1 update, SNR unchanged at its first-party ceiling of 5), the two
  Electron `flag_refresh` crossfeed proposals (`flights_total` 105, `flights_successful` 101) landing in
  `registry-candidates.json`, and a `jq empty` parse check on all six touched data files (items, state,
  source_ledger, sources, candidates, registry-candidates); held (20 entries, unchanged) had no new
  entries. Signals pass covered 11 of 17 fetchable channels; discovery pass ran a 12-query matrix covering
  the full required coverage. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure
  update.

## Narrow re-check, ~6h32m gap, unfiltered full source list (2026-12-28)

- 2026-12-28-A: A near-total-junk ~32-candidate queue (SpaceX stock-chatter clickbait from Motley Fool/
  Benzinga/Coinpaper/24-7 Wall St., a wall of Bluesky bot/joke reposts under the "spacex launch" search, a
  stale PIB India backgrounder and a Gaganyaan/ISRO year-end retrospective roundup) yielded zero new items
  from the queue itself; the only genuine find across queue, signals, and an 8-query discovery matrix was
  NASA's own Dec. 23 Artemis III blog post ("NASA Advances Artemis III Rocket Test Preparations, Spacecraft
  Build") confirming the two SpaceX Starlink mini laser terminals selected back in July are now physically
  installed and tested on Orion's exterior, folded into the standing 2026-07-16 item as a no-bump
  attach+copy update (SNR unchanged at its first-party ceiling of 5).
- 2026-12-28-B: Andrew Jones's bluesky surfaced a genuine new fact the queue never carried, China's plan for
  an uncrewed Lanyue lander on a tri-core Long March 10 to attempt an autonomous lunar landing and liftoff
  in 2027 ahead of a crewed landing by 2030; left undrafted on the same CLAUDE.md human-spaceflight scope
  test (no named commercial-prime contractor, no stated contract or market-access outcome) that excluded
  Zhu Yangzhu's endurance record (2026-12-26-A) and the PTK/Orel drop-test failure (2026-12-26-H). This is
  now a third data point on the same standing question; worth escalating to Florian directly rather than
  just re-flagging, since a CASC-built lunar lander/ascent test reads as more substantive than either prior
  exclusion and the pattern is now China-specific across all three cases.
- 2026-12-28-C: A Google News "Rocket Lab Completes Iridium Acquisition" hit (Yahoo Finance republish of
  Rocket Lab's own Dec. 17 release) and a "Rocket Lab Schedules First Dedicated Launch for Japan Aerospace
  Exploration Agency (JAXA)" discovery hit were both confirmed to add nothing: the former just recirculates
  the already-fully-sourced June 29 Iridium-acquisition item (which already carries the Dec. 17 closing
  press release among 18 sources), and the latter traced via a direct search to a Nov. 24-Dec. 14,
  **2025** Rocket Lab/JAXA RAISE-and-Shine mission, a full year stale despite reading as current.
- 2026-12-28-D: `signalsPass.checked` must list each fetchable channel's exact `url` field from
  signals-context's output, not its `rss` field: listing `europeanspaceflight.substack.com/feed` (the RSS
  endpoint, which 403'd on direct WebFetch anyway) got the first draft attempt rejected as "not a fetchable
  whitelisted signal channel"; the bare `europeanspaceflight.substack.com` URL cleared it. Use the `url`
  field verbatim even when you actually fetched via its `rss` variant.
- 2026-12-28-E: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (2026-12-28-D's
  signalsPass.checked URL mismatch); merged cleanly on the second attempt ("merged 0 new, 1 updated, 0
  held"). Confirmed via a direct `jq` read of the Orion/Starlink item's unchanged `snr` (5, first-party
  ceiling) with `sources` grown to 4 (up from 3) and `updates` to 1, plus a parse check on all seven touched
  data files (items, state, source_ledger, sources, candidates, plus the two memory files archived earlier
  this run). Held (20 entries) and registry-candidates were both unchanged (no new or updated-with-facts
  items touched a registry-eligible field). Signals pass covered 13 of 17 fetchable channels (rotated past
  Marcia Smith's and Andrew Parsonson's duplicate bluesky legs since their site/substack legs were already
  fetched); discovery pass ran the full 8-query matrix. `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Deep sweep (harvester-escalated, 7-day window), ~11.75h gap (2026-12-28, fifth)

- 2026-12-28-F: `candidates-context` escalated to `mode: "deep"` on its own (prior sweeps had not been
  all-zero-add, so the 7-day window plus full signals/discovery requirements kicked in regardless); a
  ~726-candidate queue was almost entirely the same already-published sagas (SpaceX/Trump-account stock
  gifts, the Ukraine Starlink-throttling dispute, Starship Flight 16 double-catch recirculation, ISS Loop B
  spacewalk saga, a wall of Federal Register fisheries/airworthiness notices unrelated to space) with
  `previously_presented` re-surfacing most of it. Reading candidate titles in bulk first (grep for `"title"`
  across the raw context dump) before touching any individual URL was far faster than opening entries one
  at a time, and let one pass separate the ~15 genuinely dateable/unknown stories from the junk.
- 2026-12-28-G: Checking all 17 deep-mode-mandatory signals channels directly (the public bsky
  `getAuthorFeed` XRPC endpoint for the 10 bluesky legs, plain WebFetch for the 4 standalone sites) paid off
  twice in one pass: European Spaceflight's and ESA's own bluesky accounts confirmed the day's Vega C/IRIDE
  launch hours before any queue entry carried it cleanly, and SpaceNews' bluesky surfaced a Mitsubishi
  Electric/Starlab investment the harvested queue never carried at all. Most of the other 15 channels (Josef
  Aschbacher, Marco Langbroek, Caleb Henry, Tim Farrar, Eric Berger, Jonathan McDowell, Anthony Colangelo,
  Vivienne Machi) returned only stale or off-topic posts (holiday banter, months-old reposts), confirming
  the full-coverage requirement is cheap insurance, not wasted effort, even when most legs come back empty.
- 2026-12-28-H: Two companies with no registry profile on either side of a deal (Mitsubishi Electric
  investing in Starlab Space, neither of which has a profile; Starlab's JV partner Voyager Technologies does
  but wasn't the actual counterparty) meant neither party's own domain could classify `first_party`, the same
  no-registry-entity pattern as Ford/SoftBank/NVIDIA. Both sides' own pages (`mitsubishielectric.com`,
  `starlab-space.com`) landed `informal`; the one lift available was that Mitsubishi Electric's release was
  ALSO distributed over Business Wire (found via a Yahoo Finance mirror crediting Business Wire explicitly),
  giving a `wire_pr` tier-4 lead with the company's own matching-titled page correctly collapsing against it
  at finalize, while Starlab's differently-titled page and an independently-bylined Pulse2 write-up stayed as
  genuine distinct corroboration. The same shape applied to a same-run Redwire item (ir.rdw.com, Redwire's own
  domain, doesn't match its registered `redwirespace.com` and scores `informal`; a StockTitan mirror crediting
  Business Wire was the `wire_pr` upgrade).
- 2026-12-28-I: A delayed item tracked purely as a schedule-slip story (`2026-11-14-avio-vega-c-iride-
  christmas-delay`, impact `noise`, three prior `attach`-only updates chasing the NET date) finally flew this
  run; the actual launch carried a genuine capability milestone (IRIDE's first SAR satellites, a new bus
  platform's debut) that a direct ESA confirmation plus two further European Spaceflight/NASASpaceflight
  write-ups supported. Patched it via `rescore` (not a plain `attach`+`bump`) to both upgrade the lead to
  ESA's own page and raise `impact` from `noise` to `notable` in the same update, since a plain bump can't
  change the lead or the impact tier. Worth the reminder that a "delay" item is provisional by nature and
  should be re-examined for a full rescore once the delayed event actually happens, not just bumped.
- 2026-12-28-J: `bun scripts/finalize-sweep.ts` rejected the first three draft attempts, all on the same
  140-char tagline cap (two different taglines on two different items each ran 1-14 chars over); trimming
  both merged cleanly on the fourth attempt ("merged 2 new, 1 updated, 0 held"), 1640 items up from 1638.
  Confirmed via a direct read of both new items' `snr`/`snr_trace`/`category`/`impact` fields (both SNR 4,
  `wire_pr` base, no further lift since the wire-rewrite collapse absorbed each item's one same-domain
  confirming page) and the IRIDE item's `snr_trace.history` (3 to 5, first-party ceiling, reason text equal
  to the update's `note`), plus the sweep log's `corroboration_collapses` (two `wire_rewrite` collapses, one
  `same_domain` collapse on the IRIDE item's two European Spaceflight articles) and `snr_movements` entries.
  Held (unchanged) and registry-candidates (unchanged) were both untouched: all crossfeed blocks were empty
  with notes since none of Redwire, D-Orbit, Mitsubishi Electric, or Starlab Space had a stated funding/M&A/
  status/headcount/HQ fact this run. Signals pass covered all 17 fetchable channels (deep-mode requirement,
  no rotation skip); discovery pass ran a 10-query matrix covering the full required coverage. `check-feed.ts`
  and `bun run build` were not attempted (outside this run's mandated script list; the scheduled workflow's
  own post-agent step owns the build per the 2026-09-09 CLAUDE.md procedure update).

## Narrow re-check, ~8.5h gap, unfiltered full source list (2026-12-29)

- 2026-12-29-A: A ~60-candidate queue (near-total SpaceX stock/Musk-quote-of-the-day chatter from Yahoo
  Finance/24-7 Wall St., Starlink launch-alert Bluesky bots for USSF-494, Boca Chica park-bidding and
  Cuba-strike drift unrelated to space) yielded two genuine items, neither from the queue's own
  highest-signal-looking hits: a stale same-URL recirculation trap (a Dec. 29 Google News "Gaganyaan Launch
  Delay Pushes Timeline to 2027" hit from The CSR Journal pointed at the exact same URL already cited as the
  lead on the standing Nov. 20 delay item, not a new article) sat right next to a genuinely new Dec. 27
  milestone from the same program: ISRO's own OrbitalModuleforG1.html release on the G1 Orbital Module's
  environmental (vibration/thermal) tests, distinct from the already-published CM-SM separation,
  parachute, and CMUS test items. Worth the general reminder that a same-topic Google News hit needs its
  exact article URL checked against existing sources before assuming "new headline" means "new story."
- 2026-12-29-B: Ericsson CEO Per Narvinger's FT-reported call for European telecom consolidation to counter
  Starlink (found via discovery, not the queue) drafted cleanly as `kind: commentary`, category `financial`
  (the take is fundamentally about M&A/consolidation, not a connectivity product or partnership), but
  tripped the same-company-category dedup heuristic against SIX unrelated SpaceX-valuation commentary items
  published Dec. 21-27 (Morgan Stanley, Dan Ives, Chanos, BofA, Jefferies, the Nvidia chip deal), all sharing
  company "SpaceX" and category "financial" within 7 days; a `dedup_distinct` entry against each, naming the
  different actor/claim per pair, cleared it on the second attempt. A lesson for any future SpaceX-adjacent
  financial commentary item: expect to need `dedup_distinct` against the whole recent cluster of
  SpaceX-valuation takes, not just the single nearest match.
- 2026-12-29-C: Two Russia/Ukraine Starlink-jamming stories (a Ukrainian presidential tech adviser detailing
  Chinese-sourced jammer hardware against Starlink-linked drones, plus a Ukraine drone-approval story
  naming Starlink connectivity) and a `Ukraine Approves the Baton Superstar Drone` piece were all left
  undrafted as battlefield-EW/weapons reporting with no operator-confirmed service change or government
  market-access statement, extending the 2026-12-03-F Germany-jamming-budget precedent: a named government
  official on the record is not by itself enough when the content is adversary EW tactics or a weapons
  platform, not a commercial-space-service fact.
- 2026-12-29-D: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the Ericsson item's
  missing `dedup_distinct` against the six SpaceX-financial-commentary cluster above); merged cleanly on
  the second attempt ("merged 2 new, 0 updated, 0 held"), 1642 items up from 1640. Confirmed via a direct
  read of both new items' `snr`/`snr_trace`/`category`/`impact`/`kind` fields (Gaganyaan OM test: SNR 5,
  first-party ceiling off ISRO's own page; Ericsson/Starlink: SNR 4, trade base off SatNews plus
  `corroboration_2plus` from TipRanks/The Fly and Tesla North) and a `jq empty` parse check on all seven
  touched data files (items, held, state, source_ledger, sources, candidates, registry-candidates); held
  (20 entries, unchanged) and registry-candidates were both untouched (neither item's crossfeed facts
  touched a registry-eligible field; the Gaganyaan item's note said so explicitly, the Ericsson commentary
  item omitted the block per the commentary exemption). Signals pass covered 13 of 17 fetchable channels
  (rotated past Jonathan McDowell's and Anatoly Zak's sites and the European Spaceflight substack feed,
  redundant with their bluesky/site legs already fetched); discovery pass ran an 8-query matrix covering
  the full required coverage. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure
  update.

## Narrow re-check, ~3h gap, unfiltered full source list (2026-12-29, second)

- 2026-12-29-E: A near-total-junk ~16-candidate queue (SpaceX stock-prediction chatter, Trump-Account
  giveaway follow-ups, a Starship Flight 16 recap, the already-excluded-same-day Ukraine Starlink-jammer
  piece, the already-published IRIDE Vega-C/39-to-45-satellite story) still yielded one genuine, well-
  outside-the-queue find chased from a one-line Google News entry: two TU Wien students (Georg Felber,
  Johannes Berndorfer) presented a full-chain remote root exploit (CVE-2026-90478) against the Starlink
  user terminal's sxtftpd firmware-update service at the 40th Chaos Communication Congress on Dec. 27;
  SpaceX had privately received, fixed same-day, and paid a $100,000 bounty for it back in March 2026. No
  category fits cleanly (CLAUDE.md's `incident` is explicitly orbital-safety only, not cybersecurity);
  used `product` for the Starlink terminal/firmware angle, `impact: notable`. heise online (established
  German tech trade outlet, first sighting in this file) and Notebookcheck were genuinely independent
  technical write-ups; Bytes Europe (byteseu.com) and the original queue entry's sofx.com were newer,
  unfamiliar aggregator-tier outlets with no prior classification precedent here, treated `informal`.
- 2026-12-29-F: A shattered.io "Starlink Mobile Aims for Early 2028 vs 3 US Carriers" Google News hit,
  dated today's slug, traced via a direct StockTitan fetch to Gwynne Shotwell's Oct. 20 earnings-call
  timeline shift (published Nov. 10, merely "updated" Dec. 1) and an Oct. 9 carrier market-cap hit, both
  two months stale; extends the standing shattered.io/content-farm stale-recirculation pattern
  (2026-12-06-F, 2026-12-27-B) to a case where even the underlying facts (not just the outlet) were
  genuinely newsworthy once, just not this week.
- 2026-12-29-G: Andrew Jones's Bluesky repost of his own SpaceNews piece, "China closes out 2026 with
  record 99 orbital launch attempts" (one short of China's own 100-launch goal), updated the existing
  Dec. 24 "China sets annual launch record" item (which had stated an interim 91-launch BehindTheBlack
  count) with a later, larger same-metric figure from a different tracker (SatNews/SpaceNews) -- a
  monotonic-counter supersession, not a contradiction, per SNR_SPEC §6.6. spacenews.com itself 429'd
  twice; satnews.com (established space trade outlet, no credit-line issue) gave the clean verbatim
  figures directly. orbital-wire.com's mirror of the same story explicitly credited SatNews/SpaceNews in
  its footer and was correctly left out of scoring, the standing outlet-credits-another-outlet
  non-independence pattern.
- 2026-12-29-H: Two discovery-pass M&A leads traced to real but out-of-scope deals: Space-Eyes's
  acquisition of KMS Solutions (a Navy submarine-engineering services firm, no stated space angle beyond
  Space-Eyes's own geospatial-intelligence line) and Rise Space's purchase of bankrupt Space Perspective's
  balloon assets (stratospheric tourism, not orbital; an asset sale is neither a "first flight" nor an
  "incident," the only carve-outs for routine suborbital-tourism events). Both left undrafted on the same
  tests as the EOS-X Space precedent (2026-11-30-E).
- 2026-12-29-I: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 1 new, 1
  updated, 0 held"). Confirmed via a direct `jq` read of the new item's `snr`/`snr_trace`/`category`/
  `impact` fields (SNR 4: trade base 3 off heise online plus `corroboration_2plus` from 3 distinct
  sources) and the China launch-record item's grown `sources` (4, up from 3) and `updates` (1) arrays with
  `snr` unchanged at 4, plus a `jq empty` parse check on all seven touched data files (items, held, state,
  source_ledger, sources, candidates, registry-candidates); held (20 entries) and registry-candidates (0
  entries) were both unchanged (no held entries; the new item's crossfeed facts list was empty with a note,
  since a security-vulnerability disclosure touches no org-vitals field). Signals pass covered 10 of 17
  fetchable channels; discovery pass ran the full 8-query matrix. `bun run build` was not attempted, per
  the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~10h gap, unfiltered full source list (2026-12-29, third)

- 2026-12-29-J: ISRO's own Dec. 26-29 approval of two new SpaDeX docking missions (SpaDeX-02 for
  Chandrayaan-4 sample-transfer tech, SpaDeX-03 for Bharatiya Antariksh Station docking) was left
  undrafted on the same no-named-commercial-prime-contractor, no-stated-contract/market-access-outcome
  test that excluded the China human-spaceflight cases in 2026-12-26-A and 2026-12-28-B; this is the
  first India data point on the same standing question, extending the pattern beyond China specifically.
  Worth flagging to Florian alongside the three China cases, since a government-only design-review
  milestone with no commercial angle stated by the source is now excluded identically across three
  different national programs.
- 2026-12-29-K: A WebSearch-surfaced "Astroscale Signs Launch Agreement with NewSpace India Limited"
  hit that read as fresh (appeared in a "December 2026" results list) traced, on direct fetch of
  Astroscale's own release, to a September 11, **2025** announcement, over a year stale despite the
  search engine surfacing it under a current-dated query. A second similar trap: a "satellite collision
  debris anomaly" search surfaced the Starlink-35956 breakup, which fetched sources dated to December
  **2025**, not 2026. Lesson: a WebSearch hit's apparent recency from the query/snippet is not reliable;
  always fetch the actual source page and confirm its stated date before drafting, especially for
  search-synthesized leads rather than candidates-context queue entries (which already carry verified
  `published_at` timestamps).
- 2026-12-29-L: A stale "EU sanctions Russia's Starlink rival" Google News hit (a PR-wire-farm
  recirculation, text identical across openpr.com/presswire.com/financialcontent.com/etc.) traced to the
  EU's Dec. 14 22nd-sanctions-package designation of Bureau 1440/Rassvet, already fully covered as
  `2026-12-14-eu-22nd-sanctions-rassvet-bureau1440` (SNR 4, EEAS official-record source attached). The
  wire text's one genuinely new detail, a US House bill naming Shanghai Spacecom (SSST) alongside the
  Russian designees, traced only to the same PR-wire-farm cluster plus one Ukrainian NGO site with no
  stronger independent confirmation found; left unattached given the bill is at committee stage (not law)
  and the only sourcing available was wire-farm tier.
- 2026-12-29-M: Andrew Parsonson's bluesky leg (rotated to the full fetch this run) surfaced two genuine
  finds the queue never carried: ArianeGroup's Toulouse ammonium-perchlorate capacity expansion (drafted,
  single-trade-source `found_none` landing at SNR 2) and AERTH Space Solutions' proposed Alcaraz Space
  Lab in Spain (left undrafted: a regional-government-backed feasibility interview with no secured
  funding, no named orbital launch capability, and an unknown company, reading closer to speculative
  than newsworthy at this stage). A Scotland "Spaceport 1 preferred bidder selected" queue item was
  similarly left undrafted: the facility is explicitly suborbital-only per its own coverage, and CLAUDE.md's
  scope line specifies "spaceports and launch infrastructure, orbital sites worldwide."
- 2026-12-29-N: `bun scripts/finalize-sweep.ts` rejected the first two draft attempts (missing
  `dedup_distinct` on the Lunarlink item against the same-week, same-company, same-category El Salvador
  Starlink D2D concession item; then a missing `via` field on an `updates[].attach` entry); merged
  cleanly on the third attempt ("merged 3 new, 1 updated, 0 held"). Confirmed via a direct read of all
  three new items' `snr`/`category`/`impact` fields (Lunarlink: SNR 4, mainstream base plus
  `corroboration_2plus`; Firefly/Lunar Outpost: SNR 5, first-party ceiling; ArianeGroup: SNR 2,
  single-trade-source `corroboration_none` penalty) and the ISS Loop-B item's grown `secondary_urls`
  (16, up from 15) with `snr` unchanged at its first-party ceiling of 5, plus a `jq empty` parse check on
  all five touched data files (items, state, source_ledger, sources, candidates); held (unchanged, 1
  entry) and registry-candidates (unchanged, 3 entries) were both untouched, since all three new items'
  crossfeed facts lists were empty with notes (no funding/M&A/status/headcount/HQ fact stated for SpaceX,
  Firefly, Lunar Outpost, or ArianeGroup). Signals pass covered 11 of 17 fetchable channels; discovery
  pass ran an 8-query matrix covering the full required coverage. `bun run build` was not attempted, per
  the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~1.5h gap, unfiltered full source list (2026-12-29, fourth)

- 2026-12-29-O: A near-total-junk ~25-candidate queue (SpaceX stock/Trump-Account chatter, Lunarlink and
  the Starlink-dish-exploit stories both already published the prior sweep, ISRO SpaDeX-2/3 already ruled
  out of scope) yielded nothing; all three new items came from the discovery pass's financial query, which
  surfaced three Chinese funding rounds no English-language source had carried: Zhongke Tianta's 300M yuan
  laser-comm A++ round, Huosheng Aerospace's near-100M-yuan methalox-engine Series A, and AZSPACE's B3
  cargo-spacecraft round. Worth the general reminder that routine Chinese funding rounds often surface only
  via a plain "space company funding round" discovery query, not the queue or any fetchable signals channel.
- 2026-12-29-P: Two durable Chinese-outlet identification notes: `chinastarmarket.cn` (科创板日报) is
  Cailianshe's (财联社) own publication, not a third-party mirror, so eastmoney/10jqka pieces that explicitly
  credit 财联社 or 科创板日报 as their original are reprints of it, not independent corroboration; `news.pedaily.cn`
  (投资界/PEdaily), by contrast, bylines its own funding-round writeups as original reporting ("文章来源：投资界")
  and is a legitimate `trade`-tier lead distinct from a reprinting outlet. Treat both as recognized,
  classifiable Chinese financial-trade domains going forward rather than unknowns needing re-research each
  time.
- 2026-12-29-Q: A Gizmodo "Chinese spacecraft nearly slammed into Starlink satellite" piece, surfaced via a
  discovery-pass incident/debris query and reading as a fresh December-2026 story (CAS Space's Kinetica-1
  deployment passing within 200m of a Starlink satellite), is dated December 15, **2025** on direct fetch, a
  year-stale trap of the same shape repeatedly flagged this month (2026-12-26-C, 2026-12-29-K). Left
  undrafted. Separately, Vivienne Machi's Aviation Week "Space Force, Industry See Upswing For Orbital
  Maneuvering In 2027" (Dec. 24) retrospective traces its one concrete named example, BAE Systems' "Ascent"
  space-tug reveal, to an April 14, 2026 announcement, 8+ months stale; a future hit restating Ascent/BAE's
  cislunar space-tug line is not new unless it states a fresh contract or delivery milestone.
- 2026-12-29-R: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 3 new, 0
  updated, 0 held"), 1649 items up from 1646. Confirmed via a direct `jq` read of all three new items'
  `snr`/`snr_trace`/`category`/`impact` fields (Zhongke Tianta: SNR 3, trade base, no lift since its two
  attached sources' near-identical headlines wire-collapsed into one unit; Huosheng Aerospace: SNR 4, trade
  base plus `corroboration_2plus` after one of its two corroboration sources also collapsed; AZSPACE: SNR 2,
  mainstream base minus `corroboration_none` after all three of its sources collapsed into the one Cailianshe
  original) and the sweep log's four `corroboration_collapses` entries (all `wire_rewrite`), plus a `jq empty`
  parse check on all seven touched data files (items, held, state, source_ledger, sources, candidates,
  registry-candidates); held (20 entries) and registry-candidates were both unchanged (no held entries; all
  three new items' crossfeed facts lists were empty with notes, since none of Zhongke Tianta, Huosheng
  Aerospace, or AZSPACE has a registry profile). Signals pass covered 10 of 17 fetchable channels (rotated
  out the three chronically-stale bluesky accounts and four redundant site/substack duplicates); discovery
  pass ran the full 8-query matrix. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md
  procedure update.

## Narrow re-check, ~6.5h gap, unfiltered full source list (2026-12-29, fifth)

- 2026-12-29-S: A near-total-junk ~89-candidate queue (SpaceX Lunarlink FCC filing covered by roughly 20
  syndicated Google News variants, Trump-Account/stock-chatter clickbait, Vandenberg Falcon 9 schedule
  alerts) yielded zero new items; every non-junk lead, both from the queue and from a 10-of-17 signals pass
  and an 8-query discovery matrix, traced to a story already published in the prior two sweeps: the GAO's
  Dec. 18 denial of both Rocket Lab Mars-relay protests (already an update on the Sept. 11 item), the Dec.
  28 Vega C/IRIDE Nimbus SAR launch (already rescored to SNR 5 the same day it flew), Blue Origin's and
  Astrobase's funding rounds, the Starlink-35956 debris anomaly, China's 99-launch record, JAXA's SDA
  satellite date, and the FCC's light-licensing vote. Two genuine follow-throughs on already-published
  *plans* (not new events) were filed as updates instead: ISS Cooling Loop B's restoration after the third
  spacewalk, and the Artemis III short stack's on-schedule Dec. 28 rollout.
- 2026-12-29-T: A Times of India piece on ISRO's PSLV-C63/TDS-01 stacking (begun Dec. 21, outside this
  window) restated the already-published Nov. 12 third-stage-redesign ground test with one new fact, that
  the modified stage will fly operationally for the first time on this mission, no launch date yet set.
  Left undrafted as a thin pre-launch process update on a known story rather than a new event; flagging the
  judgment call in case a future sweep sees the actual launch date and wants the full history.
- 2026-12-29-U: An ESA "Facing the space debris challenge" Google News hit and an ISRO "Six decades of
  enduring partnerships" anniversary piece were both generic evergreen explainer content with no dated
  event stated, left undrafted on the standing evergreen-explainer exclusion.
- 2026-12-29-V: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new, 2
  updated, 0 held"). Confirmed via a direct `jq` read of both updated items' final `updates[]` entries and
  `snr` (ISS Loop B: attach-only, no score change; Artemis III: attach-only, unchanged at its first-party
  ceiling of 5) and a `jq empty` parse check on all seven touched data files; held and registry-candidates
  were both unchanged (updates never carry a crossfeed block). Signals pass covered 10 of 17 fetchable
  channels via the public `getAuthorFeed` API (rotated out the 4 site/substack legs redundant with their
  already-checked bluesky leg; Eric Berger's feed returned only months-stale cached posts, consistent with
  the standing pattern); discovery pass ran an 8-query matrix covering the full required coverage. `bun run
  build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~5.2h gap, unfiltered full source list (2026-12-30)

- 2026-12-30-A: A new shape of the geopolitical carve-out: Uganda's military chief, Gen. Muhoozi
  Kainerugaba (no stake in the underlying dispute), publicly threatened on X to switch off Starlink in
  Uganda over unrelated US strikes on Cuba. This clears CLAUDE.md's carve-out the same way the Iran/
  SpaceX-denial and Russia/Ukraine sagas do (a government figure's on-record statement about a commercial
  space service in a crisis), but it is a third pattern worth naming: a country with no direct stake in
  the triggering dispute threatening a cutoff of a service it only just received (Starlink launched there
  in 2026). No international wire (Reuters/AFP) picked it up; only two independently-bylined Ugandan
  outlets (Garowe Online, Pulse.ug, neither crediting the other) did, landing an honest `informal`-tier
  SNR 2 despite the genuine newsworthiness. The licensing authority (Uganda Communications Commission) is
  explicitly NOT the threatening official, a fact worth keeping in the copy rather than treating the
  threat as operative.
- 2026-12-30-B: Two durable Korean-outlet classification notes, same shape as the 2026-12-29-P Chinese-outlet
  notes: `biz.heraldcorp.com` (Herald Business) and `etnews.com` are established Korean business/tech trade
  papers, classed `trade`; `hani.co.kr` (The Hankyoreh) is a general-circulation national daily, classed
  `mainstream`. Separately, `tipranks.com`'s "company announcements" pages are verbatim republishes of a
  company's own filing/disclosure text (not an aggregator database like Gunter's/Launch Library), classed
  `informal` rather than `aggregator`.
- 2026-12-30-C: KLFY.com and chimpreports.com both 403'd on direct WebFetch; the `r.jina.ai/<url>` proxy
  rendered KLFY's full article (the SpaceX/Vermilion Parish land-ownership-dispute scoop) cleanly, continuing
  the standing jina-proxy workaround (2026-12-12-F and many peers) for a new pair of blocked domains.
- 2026-12-30-D: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 3 new, 4
  updated, 0 held"), 1652 items up from 1649. Confirmed via a direct `jq` read of all three new items'
  `snr`/`snr_trace`/`category`/`impact` fields (Uganda/Starlink: SNR 2, informal base plus
  `corroboration_2plus`; KARI Chollian and Nara Space/Hanwha K-SSA both SNR 4, trade base plus
  `corroboration_2plus`) and all four updated items' grown `sources`/`updates` arrays (Starbase Louisiana:
  5 sources/2 updates; Ukraine Starlink speed caps: 9 sources/5 updates, SNR unchanged at its first-party
  ceiling of 5; China launch record: 6 sources/2 updates; Starliner-1: 5 sources/2 updates, SNR unchanged
  at its first-party ceiling of 5), plus a `jq empty` parse check on all seven touched data files (items,
  held, state, source_ledger, sources, candidates, registry-candidates); held (1 entry) and
  registry-candidates (3 entries) were both unchanged (no held entries; none of the three new items'
  companies had a registry profile with a like-for-like crossfeed metric this run). Signals pass covered
  10 of 17 fetchable channels; discovery pass ran the full 8-query matrix covering launch, financial,
  incident/regulatory, non-US, EO contracts, M&A, and FCC. `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~5.2h gap, unfiltered full source list (2026-12-30, second)

- 2026-12-30-E: The White House's own Dec. 29 "National Space Security Strategy" PDF rendered as corrupted
  binary via WebFetch (the standing pattern); Reading the tool's auto-saved local copy worked cleanly and
  surfaced genuine commercial-relevant content (spaceport regulatory streamlining "informed by engagement
  with industry," launch-cadence "process and regulatory efficiencies," a 90-day agency implementation-plan
  deadline) buried inside an otherwise military/ASAT-heavy doctrine document; worth the general reminder
  that a national-security strategy's own commercial-space section can clear scope on its own terms (per
  CLAUDE.md's institutions/regulators carve-out) even when most of the document is pure conflict/deterrence
  doctrine that would fail the standing China/Russia-ASAT exclusion (2026-12-02-D and peers) on its own;
  wrote the item narrowly on the regulatory/commercial content, same practice as the SpaceX/Iran denial
  precedent (2026-11-30-A) of keeping a geopolitical item on its in-scope angle without restating the rest.
  The signals pass's SpacePolicyOnline bluesky leg surfaced it a full day before any queue entry or
  discovery query did.
- 2026-12-30-F: A genuinely new ISRO item, the LAT-01 reusable-rocket test-vehicle design finalization, was
  buried inside ISRO's own year-end "Achievements of Department of Space - 2026" document (isro.gov.in),
  dated Dec. 25 but not covered by any secondary outlet until Dec. 30 (GKToday and peers); worth the general
  reminder to check an agency's own dated annual/year-end achievements report directly when several thin
  secondary write-ups all reference "ISRO finalizes X" without linking a primary source, since the actual
  primary document is often findable by title search even when no outlet cites it.
- 2026-12-30-G: A UK European Spaceflight piece on Starshield access assurances had every mirror found
  (astronews.com.tr, matrixnews.in, spacelaunchschedule.com, byteseu.com) explicitly crediting "European
  Spaceflight" in the byline or a "appeared first on" footer, correctly landing `crawl: "found_none"` at
  trade-tier SNR 2 despite the mirror count, the same outlet-credits-another-outlet non-independence pattern
  seen throughout this file; dated the item on the actual Dec. 21 parliamentary-answer date per the
  predates-window convention since the UK's no-guarantees answer on Starshield access is a genuine policy
  gap no prior sweep had drafted.
- 2026-12-30-H: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (one tagline at 161 chars);
  merged cleanly on the second attempt ("merged 4 new, 4 updated, 0 held"), 1656 items up from 1652.
  Confirmed via a direct `jq` read of all four new items' `snr`/`category`/`impact` fields (ISRO LAT-01 and
  the White House strategy both SNR 5 first-party/official-record ceiling; ISRO's 14-launches-2027 Lok Sabha
  exchange SNR 4 off `corroboration_2plus`; UK/Starshield SNR 2 off `corroboration_none`) and all four
  updated items' grown `sources`/`updates` arrays (Ukraine Starlink speed caps: 11 sources/6 updates, SNR
  unchanged at its first-party ceiling of 5; China launch record: 7 sources/3 updates; Senegal/Ninki-Nanka: 3
  sources/1 update; Starlink dish exploit: 4 sources/1 update), plus a `jq empty` parse check on all seven
  touched data files (items, state, held, source_ledger, sources, candidates, registry-candidates); held (0
  entries) and registry-candidates were both unchanged (no held entries; none of the four new items'
  companies, ISRO and SpaceX among them, had a crossfeed-eligible organization-vitals fact stated by any
  source this run). Signals pass covered 8 of 17 fetchable channels; discovery pass ran the full 8-query
  matrix. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~4.7h gap, unfiltered full source list (2026-12-30, third)

- 2026-12-30-I: A near-total-junk ~96-candidate queue (SpaceX stock chatter, the Anthropic-blocked-Grok-training
  saga, Trump-Account giveaway follow-ups) yielded nothing new: every non-junk lead traced to a story already
  published in the same-day 15:03 UTC sweep, including two that read as fresh on first pass. The Space in
  Africa "Senegal Validates Plans for NINKI-NANKA" piece and the Via Satellite "Rocket Lab Ends 2026 With New
  Record of 26 Electron Launches" recap both restated facts already folded into existing items that same
  day (the Ninki-Nanka institutional-validation update, the Dec. 27 Electron-record item). A WSJ-sourced
  "Kremlin privately warned Musk that Starlink satellites could become targets" story (Meduza, Ukrainska
  Pravda, and others, all independently bylined and citing WSJ) looked like a strong new geopolitical lead
  but had already been folded into the Dec-23 Starlink-speed-caps item's `what_happened` text, Peskov denial
  and all, before this run started. A WebSearch result attributing an FCC "Starmind"/orbital-data-center
  grant to Dec. 28 traced to the same Nov. 25 authorization already published; a second FCC result (the
  Iridium/Rocket Lab license-transfer grant, actually dated Dec. 15 on direct fetch of the FCC order itself)
  was already logged as the existing acquisition item's Dec. 16 update. Lesson: when a same-day second (or
  third) sweep runs on a short gap, expect the discovery pass's own search results to resurface stories the
  first sweep already covered under a different headline or recap angle; check the existing item's `updates`
  array by date before treating a plausible-looking lead as new.
- 2026-12-30-J: An 8-of-17 fetchable-channel signals pass (Parsonson, Foust, Jones, Berger, SpacePolicyOnline,
  Henry, Farrar, Aschbacher, via the public `getAuthorFeed` API for the bluesky legs) and an 8-query discovery
  matrix (launch, financial, incident/debris, China, FCC/regulatory, EO contracts, India/Japan, M&A) both
  came up empty of new material; Eric Berger's bluesky feed again returned only months-stale cached posts
  (the standing 2026-12-29-V pattern), and Tim Farrar's newest cached post was from July. `bun scripts/
  finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new, 0 updated, 0 held"), confirmed via
  a `jq empty` parse check on all six touched data files (items, held, state, source_ledger, sources,
  candidates; items and held were byte-identical, as expected for a true zero-item run) and the new sweep
  log entry's `added`/`updated`/`held` fields all reading 0. `bun run build` was not attempted, per the
  2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~4.3h gap, unfiltered full source list (2026-12-31)

- 2026-12-31-A: Space-Eyes, going public via a McKinley Acquisition Corp SPAC merger (a Dec. 21 amendment
  raised the deal's equity value from $275M to $292M on a KMS Solutions sub-acquisition contingency), is a
  counter-drone and multi-sensor geospatial-intelligence software company (RF/EO/SAR/AIS data fusion for
  defense and intelligence customers), not a satellite operator or manufacturer; left the whole SPAC
  undrafted on the same no-space-operations test that excluded its KMS Solutions purchase (2026-12-29-H),
  extending that exclusion from the sub-acquisition to the SPAC vehicle itself.
- 2026-12-31-B: A near-total-junk ~36-candidate queue (the SpaceX/Anthropic AI-training-dispute news cycle
  dominating Google News: Anthropic, Grok, Musk's denials, stock-market reaction; stock-prediction
  clickbait; Musk's kids'-shares giveaway; routine Booster 25 cryo testing at Starbase) yielded nothing; an
  8-query discovery matrix and an 8-of-17 signals pass (rotated to the legs not covered by the prior two
  sweeps: McDowell's JSR, Colangelo's Main Engine Cut Off, Parsonson's substack/bluesky, Zak's and
  Langbroek's bluesky, Aschbacher's bluesky, Machi's Aviation Week page) surfaced 11 more candidates, all
  tracing to stories already published this month (Stoke Space's SEC filing, China's 99-launch record,
  Cerberus/Republic Space, One Stop Systems/Novi Space, Quantum Space's SPAC close, Planet Pelican,
  Satellogic, Hisdesat, the FCC's light-licensing and reciprocity NPRMs, the Starlink debris anomaly) or out
  of scope (Russian military Soyuz/EKS early-warning launches). `russianspaceweb.com` 403'd on direct
  WebFetch this run, a new failure mode for that source worth rechecking next time.
- 2026-12-31-C: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 0 new, 0
  updated, 0 held"), confirmed via a `jq empty` parse check on all six touched data files (items, held,
  state, source_ledger, sources, candidates; held byte-identical) and the new sweep log entry's
  `added`/`updated`/`held` fields all reading 0. The automatic 14-day persistence bump fired on two
  uncontested items (ISRO URSC AIT-30 spacecraft EOI: SNR 1 to 2; MDA Chorus India radar contract: SNR 3 to
  4), confirmed via their grown `snr_trace.history` arrays, the only non-sweep-log changes to items.json.
  `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Deep sweep (harvester-escalated, 7-day window), ~5.3h gap (2026-12-31, second)

- 2026-12-31-D: Second consecutive all-zero sweep triggered another harvester deep-sweep escalation; an
  806-entry queue was almost entirely the same SpaceX/Anthropic AI-training-dispute stock-chatter cycle
  (now a full week of Motley Fool/Benzinga/24-7 Wall St./Seeking Alpha headlines plus a wall of Bluesky
  bots) layered over previously_presented reruns of every story already published this run-week (Lunarlink,
  IRIDE, the China 99-launch record, Starliner-1, ISS Loop B, the White House strategy, Gaganyaan G1 tests,
  ISRO's 14-launches figure). Reading all ~724 deduplicated titles in one batch before opening any URL
  (2026-12-28-F's approach) again separated the handful of worth-checking leads from the junk far faster
  than opening entries one at a time.
- 2026-12-31-E: Anatoly Zak's russianspaceweb.com front page (not his bluesky leg, which was pure personal
  banter this run) surfaced a genuine new story the queue never carried: a Roscosmos commission allocating
  Vostochny Cosmodrome land to the privately developed Voronezh light launcher. Zak's own page is paywalled
  ("INSIDER CONTENT"), but WebSearch on the Cyrillic rocket/cosmodrome name chain found the actual Dec. 23
  Vedomosti original (also paywalled, but WebFetch still returned real extracted facts, not a blank/error
  page, so it was usable as the lead per the 2026-07-05-E curl-workaround precedent extended to WebFetch) plus
  an independent New Space Economy writeup citing TASS and Skolkovo separately; several other outlets
  (computerra.ru, abireg.ru, vesti.ru, rambler.ru) all explicitly credited Vedomosti and were correctly left
  out as rewrites. Worth the general reminder that a whitelisted signal's own front-page headline list is
  worth checking even when the full article is paywalled on both the signal's site and the original outlet.
- 2026-12-31-F: The new Voronezh item tripped the same-company-category dedup heuristic against
  `2026-12-26-roscosmos-soyuz-eks-launch` purely on shared company "Roscosmos" + category "launch" within 7
  days, despite being a completely unrelated vehicle, cosmodrome, and event class (site allocation vs. an
  actual launch); one `dedup_distinct` entry cleared it on the first attempt. A reminder that the heuristic
  fires on `Roscosmos`-as-company alone, not just narrow actor names like "SpaceX."
- 2026-12-31-G: A Japan Aerospace Vivienne Machi piece ("Japan Leans Into Counterspace Investments In
  Defense Plan," paywalled) and a CGTN "Eight missions on China's space agenda for 2027" government
  year-end briefing (Shenzhou-25/26, Mengzhou-1 test flight, Long March-10 verification flight, Lanyue-1
  lunar-lander test, Chang'e-7) were both left undrafted on the standing tests: pure military counterspace
  procurement with no named commercial contractor, and a fourth China-specific (now also non-China, with
  Machi's Japan piece) instance of a government human-spaceflight/defense-space program plan with no
  commercial prime, contract value, or market-access fact stated, extending 2026-12-26-A/2026-12-28-B/
  2026-12-29-J. Four data points across three countries now; still worth escalating to Florian directly.
- 2026-12-31-H: `bun scripts/finalize-sweep.ts` rejected the first two draft attempts (a missing
  `dedup_distinct` on the Voronezh item per 2026-12-31-F; then a tagline at 147 chars, trimmed twice before
  clearing at 140); merged cleanly on the third attempt ("merged 1 new, 0 updated, 0 held"), 1657 items up
  from 1656. Confirmed via a direct `jq` read of the new item's `snr`/`snr_trace` (4: mainstream base 3 off
  Vedomosti plus `corroboration_2plus` from New Space Economy) and a `jq empty` parse check on all six
  touched data files (items, state, held, source_ledger, sources, candidates); held (20 entries) and
  registry-candidates (3 entries) were both unchanged (the new item's crossfeed facts list was empty with a
  note, since neither Roscosmos's own org-vitals fields nor 3D Research and Development, which has no
  registry profile, had a stated funding/status/HQ fact this run). Signals pass covered all 17 fetchable
  channels (deep-mode requirement); discovery pass ran an 11-query matrix covering the full required
  coverage. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure update.

## Narrow re-check, ~9.4h gap, unfiltered full source list (2026-12-31, third)

- 2026-12-31-I: A Pentagon AI office no-bid agreement with SpaceX ($20M initial, $915M through April 2028,
  $2.84B ceiling through 2031, signed Sept. 22 2026 under 10 U.S.C. 4023/NDAA sec. 1831, surfaced via
  Google News off a Midas Project watchdog finding first reported by The New Republic) was routed to
  `held` rather than drafted or discarded: the deliverable is undisclosed and WSJ has only linked it to
  AI data-center compute capacity, leaving it genuinely unclear whether this is a "commercial space
  service" under CLAUDE.md's procurement scope line or a generic terrestrial AI/cloud deal that happens to
  name SpaceX as counterparty. No SpaceX or Pentagon on-record confirmation exists. Worth a standing
  precedent once Florian rules: future SpaceX-adjacent AI/compute/data-center contracts with no stated
  space-asset deliverable should probably route the same way rather than being drafted or silently dropped.
- 2026-12-31-J: A BRNOsat (Czech, Brno Observatory/Spacemanic) launch-vehicle switch from a Falcon 9
  Transporter rideshare to an Avio Vega C rideshare, sourced single-handedly to European Spaceflight
  (mirrors at spacelaunchschedule.com, nova-maind.com, orbital-wire.com, matrixnews.in all explicitly
  credited ESF, correctly landing `crawl: found_none`), tripped the same-company-category dedup heuristic
  against an unrelated `2026-12-26-spacex-starlink-15-21-vandenberg` Starlink batch-launch item purely
  because "SpaceX" was listed in `companies` as the provider being switched away from; one `dedup_distinct`
  entry cleared it on the second attempt. Worth flagging: listing a company only as "the provider this item
  is moving away from" still triggers the heuristic exactly like listing it as the primary actor.
- 2026-12-31-K: Andrew Parsonson (whitelist "yes", europeanspaceflight.com channel "verified_active") was
  still classed `trade`, not `whitelist`, for his own site's BRNOsat article, continuing unbroken precedent
  across this file (e.g. 2026-12-30-G) of treating his published articles as ordinary trade-press output
  rather than invoking the whitelist floor. CLAUDE.md's whitelist-floor language ("a signals.json person...
  floors an on-topic factual claim at 4 as an observer") does not explicitly limit itself to social-post
  finds versus his own bylined site articles, so this is worth Florian's explicit confirmation one way or
  the other rather than inferring it indefinitely from practice.
- 2026-12-31-L: An ISRO Chairman V Narayanan press appearance in Bhubaneswar (capacity of 5-7
  satellites/year vs. a stated 1,000-satellite decade demand, no privatization, 75% of rocket-build budget
  already going to private vendors) drafted cleanly as `kind: commentary`, `category: procurement`
  (no category in CLAUDE.md's list fits a government-agency-head's industry-capacity position cleanly;
  procurement was the closest available). PTI-wire syndication meant the same quotes appeared verbatim
  across ~10 Indian outlets; used OrissaPost (directly fetched) as lead plus BusinessWorld as corroboration
  rather than trying to disentangle which outlets were truly independent of the PTI wire.
- 2026-12-31-M: `bun scripts/finalize-sweep.ts` rejected the first draft attempt (the BRNOsat/Vandenberg
  dedup collision above); merged cleanly on the second attempt ("merged 2 new, 1 updated, 1 held"), 1659
  items up from 1657. Confirmed via a direct `jq` read of both new items' `snr`/`snr_trace`/`category`/
  `impact`/`kind` fields (BRNOsat: SNR 2, trade base minus `corroboration_none`; ISRO/Narayanan: SNR 4,
  mainstream base plus `corroboration_2plus`) and the Starbase Louisiana permit-timeline item's grown
  `sources` (6, up from 5) and `updates` (3, up from 2) with `snr` unchanged at 4, plus a `jq empty` parse
  check on all seven touched data files (items, held, state, source_ledger, sources, candidates,
  registry-candidates); held grew to 21 entries (the new DoD/SpaceX scope-question entry) and
  registry-candidates were unchanged (BRNOsat's crossfeed facts list was empty with a note; the commentary
  item carries no crossfeed block). Signals pass covered 7 of 17 fetchable channels (rotated away from
  the five channels the prior two sweeps today already checked); discovery pass ran a 7-query matrix
  covering launch, financial, incident/debris, China, EO contracts, FCC regulatory, and M&A, surfacing
  nothing not already published. `bun run build` was not attempted, per the 2026-09-09 CLAUDE.md procedure
  update.

## Narrow re-check, ~6.4h gap, unfiltered full source list (2026-12-31, fourth)

- 2026-12-31-N: A 74-candidate queue was almost entirely SpaceX's own Grok 5 AI-model beta launch (out of
  scope, terrestrial AI) plus Trump-Account SpaceX-share chatter and year-end recap pieces restating
  already-published facts (SpaceX's 136-Falcon-mission/full-Starship-catch 2026 wrap-up, the Starcloud FCC
  approval, the Lunarlink FCC filing, the IRIDE/Leonardo NIMBUS launch); none of it yielded a genuinely new
  item. A Yahoo Finance/24-7-Wall-St "Google can walk away from its $920M-a-month SpaceX deal" piece read as
  fresh but turned out to analyze a June 5, 2026 regulatory filing's termination clause, seven months stale
  despite the Dec. 31 byline; left undrafted per the standing current-dated-analysis-of-an-old-filing
  caution. A SpacePolicyOnline queue entry on Trump signing the NASA Authorization Act into law, and Jeff
  Foust's bluesky confirming it with a whitehouse.gov link, both turned out to already be folded into the
  standing Dec. 8 item via an earlier same-day sweep (state.lastSweep was 17:33 UTC, and the item's own
  Dec. 31 update already cited the White House's release); checking an item's own `updates[]` array by date
  before treating a same-day queue hit as new, not just by headline, caught the duplicate cleanly.
- 2026-12-31-O: Anatoly Zak's own Bluesky post ("Meteor M2-2 seemingly joins ranks of 'zombie' satellites")
  was the sweep's one genuine find: a Russian weather satellite, officially decommissioned by Jan. 2025
  after a 2019 meteoroid-strike depressurization, was detected transmitting again Dec. 30 by radio observer
  Scott Tilley. Classed the bluesky post itself `whitelist`/`observer` (he is reporting on a third party,
  Roscosmos, not himself) per the standing 2026-12-26-E practice for his own direct claim-posts, while his
  linked russianspaceweb.com page (more background, no independent confirmation) classed `trade` per the
  2026-12-31-K precedent for his own bylined site content; the found_none corroboration penalty applied but
  the whitelist floor absorbed it, landing SNR 4. CLAUDE.md's orbital-safety-incident carve-out (publishes
  regardless of commercial angle or operator) applied cleanly to a satellite-status anomaly, not just
  debris/reentry/collision events; drafted `category: incident`, `impact: noise`, companies `["Roscosmos"]`,
  with an empty crossfeed facts list and a note since no org-vitals metric was touched.
- 2026-12-31-P: `bun scripts/finalize-sweep.ts` merged cleanly on the FIRST attempt ("merged 1 new, 0
  updated, 0 held"), 1663 items up from 1662. Confirmed via a direct `jq` read of the new item's
  `snr`/`snr_trace`/`category`/`impact`/`tags`/`companies` fields (SNR 4: whitelist-observer base 3, plus
  `corroboration_2plus` and the whitelist floor, minus `corroboration_none`) and a parse check on all seven
  touched data files (items, held, state, source_ledger, sources, candidates, registry-candidates); held (21
  entries) and registry-candidates were both unchanged (no held entries; the new item's crossfeed facts list
  was empty with a note despite Roscosmos having a registry profile). Signals pass covered 14 of 17
  fetchable channels (rotated out Marcia Smith's and Andrew Parsonson's site/substack legs as harvester RSS
  duplicates); discovery pass ran an 8-query matrix covering the full required coverage. `bun run build` was
  not attempted, per the 2026-09-09 CLAUDE.md procedure update.
