# Manifest changelog

## v15 — 2026-12-25 (daily check)

Source: NASA release "NASA Awards Contracts to Expand Moon Base Development" (RELEASE26-107, 2026-12-21).

- `LID-1`: Voyager Lunar Systems won a CLPS task order (about $160M with options) to deliver Northrop Grumman's LID-1 to the South Pole by 2029. Status planned → scheduled, confidence likely → confirmed. The window is unchanged (2028–2029).
- New world-state key `surface_mating_systems`: Astrolab, Max Space and Vast share about $13.5M to design connectors for Phase 3 habitat and logistics modules. Ground demos are due by 2027-09-30.
- `MOON-BASE-II`: added the release as a source. It confirms Griffin-1 targets early 2027.
- The NASA Authorization Act is still waiting for signature; there is no report that it has been signed yet.

## v14 — 2026-12-24 (daily check)

Sources: SpacePolicyOnline "Senate Clears NASA Authorization, Now to the President" (2026-12-18) and its 2026-12-08 bill-text article; SatNews (2026-12-21).

- New world-state key `nasa_authorization_2026`: H.R. 7273 has passed Congress. It directs a lunar surface outpost with initial elements by 2030-12-31, extends ISS to 2032, and authorizes about $26.1B. It awaits signature, so confidence is likely. No mission ids changed.
- Still watching: the signature, the LR-1 award (proposals were due 2026-12-21), the Artemis III wet dress, and the FY2027 appropriation.

## v13 — 2026-12-20 (daily check)

Source: NASA "Human Exploration Architecture 2026 Update" summary (published 2026-12-15, NP-2026-12-6897-HQ).

- New world-state key `moon_base_phase_goals`: NASA's measurable goals for each Moon Base phase, such as three landing vendors, 3–5 kW microgrids at three sites, rovers with more than 10 km range, and a 2-crew 28-day habitat in Phase 3 growing to 4 crew continuously. These are good contract thresholds.
- `MOON-BASE-PHASE-2-HABITAT`: the window now runs to 2033-Q4, because the architecture puts the first stationary habitat goal in Phase 3. The id is unchanged.
- Confirmed in the same document, already in the manifest: the Artemis III crew and its 2027 LEO test, CAPSTONE 02, miniCAST, MoonFall, PROMISE and LR-1.
- Still watching: H.R. 7273 NASA Authorization Act. The agreed text is out (lunar outpost by 2030-12-31, ISS to 2032), but there is no floor vote yet. Also the LR-1 proposals, due 2026-12-21.

## v12 — 2026-12-16 (daily check)

Sources: the ESA IMM26 resolution (reposted), IO+ and AGEEI reports on the Rome ministerial (2026-12-15).

- New world-state key `esa_rome_2026`: Europe will build its own robotic lunar capability while staying in Artemis. Argonaut is to land at the South Pole, first mission 2030. No I-Hab decision was reported, and budgets wait for CM28 in 2028.
- `gateway_paused`: no longer says I-Hab would be decided in Rome.
- Still open: ESA's official press release for IMM26, and whether I-Hab feeds the Moon Base habitat.

## v11 — 2026-12-14 (daily check)

Sources: NASA blog "NASA, Northrop Grumman Work Toward Extra Kick for Artemis" (2026-12-12) and Payload (2026-12-13).

- New world-state key `orion_kick_stage_llo`: NASA plans a CASTOR 30B solid kick stage on Orion's service module, so Orion reaches low lunar orbit and meets the lander there instead of in a highly elliptical orbit. It is a phased proposal with up to 10 motors by 2028. No missions are named yet.
- `ARTEMIS-IV`: added a game hook for this low-lunar-orbit profile. Dates are unchanged.
- Watching (not added): the Artemis III short-stack tanking test, NET 2026-12-28 (secondary source only); the $2B Artemis supplemental request; the Gateway $2.6B redirect in the stopgap funding bill.

## v10 — 2026-12-09 (daily check)

Source: NASA release "NASA, Italian Space Agency Partner to Build, Launch Moon Base Habitat" (2026-12-08).

- `MOON-BASE-PHASE-2-HABITAT`: now the Multi-Purpose Habitation module (MPH). ASI designs and builds it; NASA integrates, launches and lands it at the South Pole. Crews can stay up to 30 days, and NASA intends two ASI astronaut seats in return. Status proposed → planned, confidence speculative → likely. There is no launch date, so the window stays Phase 2 (2029–2032).

## v9 — 2026-11-28 (daily check)

Source: NASA release "NASA Seeks Partners to Design First Nuclear Reactor for the Moon" (2026-11-23), ANS Nuclear Newswire.

- `FISSION-SURFACE-POWER`: now Lunar Reactor-1 (LR-1). The final RFP is out: 20 kWe (was ~40 kWe), closed Brayton, HALEU, launch-ready by 2030, at least 5 years on the surface. Proposals are due 2026-12-21. Window and confidence are unchanged; there is no award yet.
- `fission_power_2030`: rewritten to match.

## v8 — 2026-11-17 (daily check)

No new NASA announcements. Backfilled:
- New world-state key `prism_2026_payloads`: three CLPS science payloads NASA picked on 2026-09-30 (LEMS-SP, GIMLI at the Marius Hills pit, DISCO). No provider or date yet.

## v7 — 2026-11-15 (daily check)

- `STARSHIP-PROP-TRANSFER-DEMO`: notes record Starship Flight 15 (2026-11-14). It was the first ship catch after an orbital flight, and the booster was lost. Window unchanged (early 2027).

## v6 — 2026-11-14 (daily check)

No new NASA announcements since v5. Backfilled context:
- `NEW-GLENN-RTF`: notes that NASA wants Blue Moon MK1 (and maybe MK2) moved off New Glenn, though no replacement rocket is named, and that NASA supports second-stage hot fires at Stennis B-2. Dates unchanged.

## v5 — 2026-11-10 (daily check)

Source: SpacePolicyOnline 2026-11-09 report on NASA's Nov 7 briefing.

- `MOON-BASE-II`: delayed to NET January 2027 (NASA's García-Galán). The window moves to 2027-Q1..Q2. No Moon Base mission launches in 2026.
- `clps_cadence`: NASA expects only four CLPS missions in 2027 (Moon Base I, II, III and one Firefly flight). The 10-per-year rate now starts in 2028.
- `PROMISE`: note adds the $400M JPL rover commitment.

## v4 — 2026-11-08 (daily check)

Source: NASA release 2026-11-07, "NASA Awards Moon Base Transportation, Technology, Science Projects" (MAX POWER expo, KSC).

Added (contracts: new ids):
- `PROMISE`: JPL nuclear-powered six-wheel south-pole rover, delivered by Blue Origin on Blue Moon MK1 ($94M + $140M option). Launch late 2028, 18-month mission.
- `CISLUNAR-COMMS-DEMO`: SpaceX launches comms satellites on Starship to cislunar space in 2028.

Changed:
- `CAPSTONE-02`, `MOONFALL`: transport now bought through six VADR task orders (~$1.3B, Arrow Science and Technology, Blue Origin, Impulse Space). Dates unchanged.
- `LUNAR-RELAY-CONSTELLATION`: note links the 2028 demo.
- `clps_cadence`: CLPS 2.0 awarded to eight companies ($10B max, 10 years); CLPS 1.0 ceiling $4.2B.
- New world-state keys: `moon_base_transport`, `minicast_power`.

No Moon Base I/II/III or Artemis IV date changes were announced.

Still open: Firefly/IM 2028 sites; ESA I-Hab decision (Dec 2026); Artemis IV crew and lander; exact Shackleton ridge aim point.

## v3 — 2026-11-07 (daily check)

- `PEREGRINE-2`, `PEREGRINE-3`: Gruithuisen Domes site confirmed from Astrobotic's release; payloads listed (LETS, SCALPSS, LRA). No contract change needed.
- `clps_cadence`: NASA says Phase I has more than twenty robotic landings through 2029.
- NASA's Moon Base news conference is at 22:00 UTC today (after this check); the next daily check covers it.

## v2 — 2026-11-07

31 missions (+4), 14 landing sites (new), 58 sources.

Changed (contracts: re-tune these ids):
- `MOON-BASE-I`: delayed to NET Q1 2027; New Glenn grounded after the 2026-05-28 pad explosion. Site `SP-CONNECTING-RIDGE`.
- `MOON-BASE-II`: Falcon Heavy; Astrobotic now owned by Voyager; late 2026 or NET Jan 2027; Nobile region.
- `MOON-BASE-III`: delayed to NET Q1 2027; Falcon 9; full payload list; site `NS-REINER-GAMMA`.
- `BLUE-GHOST-M2`: delayed to NET 2027; payload list; ESA Lunar Pathfinder relay on the orbiter.
- `BLUE-GHOST-M3`: confidence raised to likely; site Gruithuisen (Dec 2024 award).
- `CLPS-2028-OTHER`: now the Firefly ($144.2M) and Intuitive Machines ($148.3M) June 2026 awards; payloads SCALPSS, LRA, LETS.
- `CAPSTONE-02`: two ~400 kg spacecraft from Advanced Space/Terran Orbital, 2027.
- `VIPER`, `LTV-DELIVERY`: depend on New Glenn; LTV specs and design-review dates.
- `FISSION-SURFACE-POWER`: downgraded to speculative; NASA paused the procurement on 2026-03-26 to reassess.
- `ARTEMIS-III`: flight plan added; crew named 2026-06-09.
- `ARTEMIS-IV`: nine candidate sites; upper-stage choice (ICPS vs Centaur V) around summer 2027; surface-stay discrepancy noted.
- `ARTEMIS-II`: flown flight-day plan added.
- `PEREGRINE-2/3`: Gruithuisen site per Astrobotic, flagged for re-check.
- World state: PPE goes to the SR-1 Freedom nuclear-electric spacecraft; ESA decides I-Hab in Dec 2026; Canadarm3 becomes surface robotics.

Added: `NEW-GLENN-RTF`, `JAXA-PRESSURIZED-ROVER`, `LUNAR-RELAY-CONSTELLATION`, `CANADARM3-SURFACE`, and the `sites` list.

Tooling: JSON export for the apps, `--check` mode, site validation, contract-coverage check, unit tests and a CI workflow.

Open for next pass: Firefly/IM 2028 sites; NASA's 2026-11-07 Moon Base update; ESA I-Hab decision; exact Shackleton ridge aim point.

## v1 — 2026-11-06

First manifest. 27 missions (8 crewed incl. 3 projected, 19 robotic/infrastructure), 9
program-level facts, 24 sources.

Key world-state facts captured:
- Artemis II flew 2026-04-01 to 04-10.
- Artemis III is now a mid-2027 LEO docking test with both lander test articles; crew named.
- Artemis IV (2028) is the first landing; Artemis V follows (late 2028, soft).
- Gateway paused (2026-03-24); HALO repurposed into three Lunar Infrastructure Demos.
- SLS Block 1B / EUS / ML-2 cancelled; Artemis IV upper stage is ICPS or stretched Centaur V.
- NASA Moon Base program: three phases (now–2029, 2029–2032, 2032+), ~$20B over seven years.
- Fission surface power goal by 2030.

Known gaps for the next pass:
- Launch status of Moon Base I/II/III (none confirmed launched as of 2026-11-06).
- The other June 2026 CLPS awards (`CLPS-2028-OTHER`).
- PPE / I-Hab disposition; ESA, JAXA, CSA surface contributions.
- Artemis IV crew and lander order.
- `CAPSTONE-02` and `BLUE-GHOST-M2` details came from a summarised read of NASA's Moon Base
  phases page; re-read verbatim.
