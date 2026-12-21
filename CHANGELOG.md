# Changelog

All notable changes to the Palafrugell ↔ Cheltenham Spa journey planner.
Versions are also shown in-app (header badge + footer "Version history").

## [3.25] — 2026-12-21
- UK rail re-pulled for the Winter 2026/27 timetable (13 Dec 2026 – 15 May 2027).
  Cheltenham ⇄ Bristol / Birmingham Mon–Fri times updated; only minute-level
  shifts, first/last trains unchanged.
- Folds in the 28 Nov check (no flight/bus changes) whose automatic push failed.

## [3.24] — 2026-11-17
Winter timetable refresh — every leg re-checked against current sources.
- Girona ⇄ Bristol/Birmingham are summer-only: no flights Nov–Mar, so the
  planner no longer offers them in winter. Provisional summer-2027 rows (summer
  2026 pattern) reappear from 28 Mar 2027 — confirm by end Feb 2027.
- Barcelona ⇄ Bristol and Barcelona ⇄ Birmingham now carry the real winter
  2026/27 schedules (easyJet, Ryanair, Vueling, Jet2) from FlightsFrom week data,
  replacing the expired summer rows. Jet2 BCN⇄BHX pauses 23 Nov → ~11 Feb 2027.
- Moventis E3 Palafrugell⇄Girona confirmed (sheet Sep 2026–Jun 2027): Mon–Fri
  both directions corrected (~1h25) plus weekend/holiday times.
- Sagalés 607 Girona⇄airport updated to the winter sheet (1 Nov 2026–31 Mar 2027).
- Moventis line 1 Palafrugell⇄Barcelona airport updated to the 1 Nov 2026–2 Jan
  2027 sheet: 6 airport coaches a day each way (~2h55 to T1).
- A1 Flyer frequency bands rebuilt from the published timetable (7–8 min daytime
  → ~30 min overnight); stop names corrected.
- UK rail still current (valid to 12 Dec); re-pull due before the 13 Dec change.
- Health panel's "flights shown" table is now season-aware.

## [3.23] — 2026-09-05
- Timetables now show departure → arrival for every service (arrival estimated
  from each route's typical journey time), and highlight the sweet-spot services
  in bold green: those departing 08:00 or later and arriving 11:00–17:00 — the
  civilised ones that line up with a midday/afternoon flight, no 06:15 dawn
  starts. Each direction surfaces its green picks up front, with the full
  dep→arr list behind the "all times" toggle.
- Time chips and the source→destination labels were given stronger colours.

## [3.22] — 2026-09-05
- Bus & train timetables are far less cluttered: instead of 20+ time chips per
  direction, each shows a plain-English pattern — e.g. "≈ hourly on the hour ·
  05:00–23:00", "≈ hourly at :15 past", or "≈ every ~25 min · 06:14–23:04" —
  with the full clock-face list tucked behind an "all N times" toggle.
- Source and destination now show as a bold "From → To" label in an accent
  colour so each direction reads at a glance.

## [3.21] — 2026-09-05
- The A1 "just landed" helper now lists ALL the Cheltenham trains you could make
  within about an hour of landing, not just the earliest — each tagged by how
  you'd catch it: "bus" (comfortable), "bus · tight" (only if a bus turns up
  quickly), or "taxi" (too tight for the bus but a ~22-min cab still makes it,
  e.g. a last train or overnight when buses thin to every 30 min). Gives the
  full menu of doable options at a glance.

## [3.20] — 2026-09-05
- Made the A1 Flyer "just landed" helper properly interactive. It now takes your
  landing time plus a slider for how long customs & bags took, and updates live
  as you drag: when you're through, your likely Temple Meads arrival, and the
  earliest Cheltenham train you make — so clearing customs in 20 min instead of
  45 visibly catches an earlier train.
- Trains are tagged "comfortable" or "tight" (with a safe-bet fallback) so a
  close connection is honest, using a realistic half-headway bus wait rather
  than always assuming the worst-case gap.
- The stops list and the longer explanation moved into an ℹ popup, keeping the
  panel focused on the interactive bus/train result.

## [3.19] — 2026-09-05
- Bristol Airport Flyer (A1) now has its own panel with the real frequency
  cutoffs instead of vague "more often in the daytime" wording: every ~8 min
  from 07:00–19:00, then every ~30 min from 19:00–07:00, running 24 hours,
  7 days a week (source: Bristol Airport). It lists the stops (Airport →
  Parson Street → Bedminster → Temple Meads, 4 stops; on to City Centre /
  Bus Station) and the ~25 min ride to Temple Meads.
- Added a "just landed?" helper: enter the time you clear customs and it shows
  how soon the next bus leaves, when you'd reach Temple Meads, and which
  Cheltenham trains you could then catch — so a fast passport queue instantly
  shows whether an earlier train is in reach.

## [3.18] — 2026-09-02
- Refresh: Girona–Birmingham now shows Sun/Tue/Thu/Fri each way (FR4415 out,
  FR4414 home) — it was hiding every Thursday flight; and Palafrugell→Girona
  switched to the winter Moventis E3 sheet (Sep 2026–Jun 2027) with the Mon–Fri
  departure times. Return and weekend times still to be confirmed.

## [3.17] — 2026-08-28
- Self-maintaining refresh is now live. A monthly cloud task re-verifies every
  timetable against the official sites, runs the built-in self-check, and pushes
  updates to GitHub automatically (the phone/PWA updates on next open). It only
  messages Kieran when something changed or could not be confirmed. Procedure is
  in REFRESH_PLAYBOOK.md. Standing rule: every change henceforth — automated or
  manual — is documented in this changelog.

## [3.16] — 2026-08-28
- Made the app self-aware about its own data. A built-in self-check runs on
  every load: it flags internal contradictions (operating-days list that
  disagrees with its own description, missing/blank days, a schedule used past
  its season end) and shows a per-route "flights shown on these days" table so a
  wrong day is caught at a glance. Removed the false claim that a background task
  refreshed data every Monday (it never existed); panels now state the truth and
  show last-checked / next-check dates. Added a REFRESH_PLAYBOOK.md the monthly
  task follows, and daysText guards so a half-finished edit trips the self-check.

## [3.15] — 2026-08-28
- Corrected the Girona ↔ Bristol operating days. Ryanair (FR9335 outbound /
  FR9336 homebound) actually flies Mon, Wed, Sat & Sun; the app had it as
  Tue, Fri, Sat & Sun, so it showed a phantom flight on Tue/Fri and wrongly
  showed NO flight on Mondays/Wednesdays (e.g. Mon 7 Sep 2026). Stored the
  real day-by-day times too — outbound Mon ~18:35 / Wed ~09:30 / Sat ~22:20 /
  Sun ~09:20; homebound Mon ~15:10 / Wed ~05:55 / Sat ~18:55 / Sun ~05:55.

## [2.9] — 2026-08-14
- Girona airport ground leg is now modelled as two legs, since direct airport
  coaches are limited: Palafrugell ⇄ Girona bus station (Moventis 5/41/42) +
  Girona station ⇄ airport (Sagalés line 607, roughly hourly and timed to
  Ryanair, ~25 min, €2.80).
- Added the line 607 schedule and live link to the bus-timetable panel, and split
  the itinerary generator so both hops show for each direction (Girona routings).
- Added line 607 to the Admin data-source tracker and to the weekly refresh task.

## [2.8] — 2026-08-14
- Barcelona⇄Birmingham flight options now list real per-day times for all four
  carriers (Jet2, Vueling, easyJet, Ryanair), not just Jet2. Times pulled from
  FlightsFrom for the summer schedule; shown as approximate because they shift
  day-to-day (each row notes the day exceptions, exact time on the link).
- The weekly refresh task now re-pulls these BCN⇄BHX times from FlightsFrom, and
  the source expires with the summer season (~24 Oct) so the winter schedule
  gets pulled after that.

## [2.7] — 2026-08-14
- Airline logo chips now have a thin black border and more breathing room around
  them (spacing bumped to 10px on each side, up from 6px on the right only).

## [2.6] — 2026-08-12
- Colour tuning: darker blue page background, reddish-pastel preferences bar,
  pale-yellow action buttons, airline names in dark blue, and "no flights" text
  in red.
- Airlines now show as brand-coloured **wordmark chips** — the airline name set
  in its brand colours (Ryanair navy/yellow, easyJet orange, Jet2 red, Vueling
  yellow), aligned to the row height. These are self-contained logo stand-ins;
  real airline logos are copyrighted and can't be hotlinked in the sandbox.

## [2.5] — 2026-08-12
- UI refresh aimed at fitting the initial choices on one screen: pastel-blue
  theme (less stark white), a **CT** circle logo + browser favicon, the intro
  banner collapsed behind a small **?** at top-right, a bolder green **plan this**
  button, the four routings shown as large **two-per-row** buttons, and a more
  compact preferences bar (return/second-date fields hide in one-way / single-date).

## [2.4] — 2026-08-12
- **Itinerary generator.** Tap **"plan this"** on any flight to get a full
  door-to-door plan: coach Palafrugell→airport, the flight, Airport Flyer /
  Air-Rail, the train(s) to Cheltenham — and the reverse homebound — each with
  computed times and buffers (2h check-in + realistic transfer times).
- Picks the actual coach from the stored timetable, flags last-connection risk,
  pre-5am train departures, and long airport waits, links every leg, and has a
  Copy button. Train times are computed from typical durations (confirm live).

## [2.3] — 2026-08-11
- **Expiry-gated refresh policy.** The weekly task now leaves a source untouched
  while it's still valid and only re-pulls it within ~14 days of its printed
  expiry (or once expired); on success it records the new expiry, which gates the
  next attempt. Documented in the Admin panel — most weeks the task does nothing.
- **Direct flights only, ≤3 hours** — enforced in the app (routes over 3h are
  hidden) and in the weekly task (never stores connecting or >3h flights). All
  four routings already qualify (~2h–2h15).

## [2.2] — 2026-08-11
- Added a **data-source registry**: every static timetable (Airport Flyer,
  Moventis buses, flight seasons, UK rail, FX) is stored with the validity/expiry
  dates printed on it and its source link.
- New **Admin panel** flags each source as OK / expiring-soon (≤30 days) /
  expired, with a summary of how many need attention. It currently flags the
  off-season Moventis Girona & Barcelona bus sheets as expired (they ran to
  30 Jun 2026), so the current summer timetables need pulling.
- The weekly task now checks expiry first and re-pulls anything expired or due,
  updating each source's validTo to the new sheet's printed dates.

## [2.1] — 2026-08-11
- Flight links now open the live booking site **pre-filled with your date and
  route** on the primary button (Ryanair natively; Skyscanner-by-date for
  easyJet / Jet2 / Vueling), with a direct-to-airline link beside it.
- Documented the limits: UK train sites can't be reliably date-linked (they use
  non-public internal station IDs) and Moventis serves static PDF timetables, so
  those links set the route/timetable but not a specific date.

## [2.0] — 2026-08-11
- Pulled the real **Moventis bus timetables** from the official sources:
  Palafrugell ⇄ Girona (line E3, ~1h40) and Palafrugell ⇄ Barcelona Airport
  (line 1, ~2h45), shown in a collapsible panel with the departure times each
  direction and links to the official timetables. Off-season Mon–Fri; the
  weekly task refreshes them alongside the flights.
- **Colour:** warmer theme with a soft gradient background and a coloured hero
  header, instead of plain white.

## [1.9] — 2026-08-11
- **Arrival time & connection safety.** Each flight now shows the door-to-door
  arrival time in Cheltenham (or Palafrugell homebound) and a green/amber/red
  flag for the last onward train/coach — e.g. a 22:10 Bristol landing shows
  "misses last train (23:00) — plan an overnight".
- **Total journey time** shown on every routing (door-to-door), so the cheaper
  Barcelona routings' extra coach time is visible.
- **Sort** the compare panel by cheapest / fastest / earliest arrival.
- **Remembers your settings** (dates, daytime preference, travellers, sort) and
  reflects them in the URL, so you can bookmark or share a specific search.
- **Mobile polish:** sticky date bar on desktop and larger tap targets on phones.

## [1.8] — 2026-08-11
- Progressive disclosure. Selecting a routing from the compare panel now hides
  the other three and shows only that route's flights, transfers (Airport Flyer
  + train, or train via New Street) and cost, with a "Compare all four" back
  button. Reduces on-screen clutter to just what's relevant.
- The cheapest routing that actually flies your chosen date is highlighted
  **green** with a "Good value" badge (based on typical fares — confirm with the
  live price links). Routings with no flight that day are greyed out.

## [1.7] — 2026-08-11
- Added a **compare-all overview** at the top of each direction. Pick a date and
  it shows all four routings side by side — which carriers fly that day, their
  times, daytime fit, and the indicative cost — so you can compare at a glance
  without opening each routing. Tap a card to drill into the full legs/options.

## [1.6] — 2026-08-11
- Brought every carrier on each route into scope. Barcelona–Bristol now models
  easyJet and Ryanair; Barcelona–Birmingham models Jet2, Vueling, easyJet and
  Ryanair (Girona routes remain Ryanair-only).
- Fixed-time services (e.g. Jet2 LS1337/1338, easyJet BCN–BRS) show as dated
  rows with a daytime tag; carriers whose times vary day-to-day are listed as
  "Also on this route" with a per-carrier booking link plus an all-airlines link.

## [1.5] — 2026-08-11
- Tightened flight schedules with representative departure/arrival times and
  per-route "varies" notes (e.g. FR9335 alternates a ~09:40 and ~15:35 slot;
  Barcelona routes run several flights across the day).
- Added visible version control: a version badge in the header and an
  expandable version history in the footer.
- Rewired the weekly background task to also refresh the flight **schedules**
  (days/times), and to write both the sidebar artifact and this hosted
  `index.html` — no manual editing of the data required.

## [1.4] — 2026-08-11
- Replaced the plain fare scan with a schedule-aware **Flight options** list:
  shows only the days each route actually flies, with carrier/flight number,
  times, a daytime-fit tag, and a per-day live price link. Non-flying days are
  shown greyed out.
- Fixed a timezone off-by-one that shifted the date list by a day in +ve
  timezones.

## [1.3] — 2026-08-11
- Added **one-way** trips (either direction) and a **single-date** mode
  alongside date ranges. Cost estimate switches between return and one-way.

## [1.2] — 2026-08-11
- Added an indicative **cost estimator** per routing (flights + Spanish coach +
  UK ground, scaling with traveller count).
- Added a **date-range fare scan** and a **daytime-departure preference**
  (08:00–20:00 / relaxed / any) that tags each flight.

## [1.1] — 2026-08-11
- Added **transfer buffers** and last-connection warnings on every routing
  (e.g. last Bristol/Birmingham train, last Girona/Barcelona coach).

## [1.0] — 2026-08-11
- Initial planner: both directions, four airport routings
  (Girona/Barcelona × Bristol/Birmingham), with live links to the buses,
  Airport Flyer, trains and flight search for each leg.
