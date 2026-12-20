# Changelog

All notable changes to `eldritch-codex` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Feather Fall (1st level, Reaction), a DM bonus spell from the new
  "Divine Inspiration" source, with full spell text and a Divine source
  filter pill. It casts with normal spell slots.
- Staff of Power: inventory entry with full rules text, a 20-pip charge
  tracker that regains 2d8+4 on a Long Rest, and a +5 (1d6+1 / 1d8+1)
  weapon attack. It takes the Cloak of Protection's attunement slot.
- Spell cards that cast from item charges instead of spell slots: Staff of
  Power (Cone of Cold, Globe of Invulnerability, Hold Monster, Levitate,
  Lightning Bolt at 5th, Ray of Enfeeblement, Wall of Force), Magic Missile
  with a Staff / Wand picker (the wand upcasts to 2nd or 3rd for 2 or 3
  charges), and Wand of Secrets under a new "Magic Items" group. The known
  Fireball card also gets a Staff button that casts the 5th-level version
  for 5 charges. Full spell text for each, plus Items source and Necromancy
  school filter pills.
- Spending a staff or Wand of Magic Missiles' last charge rolls its d20
  (staff: 20 regains 1d8+2 charges) and logs the result.
- Lanezel reaches level 11: max HP 68 (average), 11d6 hit dice, 11 sorcery
  points, and a 6th-level spell slot.
- Sunbeam (6th level) with full spell text, a "Sunbeam Line" damage button for
  later beams that cost no slot, and Level 6 / Radiant spell filter pills.
- Level-11 cantrip scaling: Sorcerous Burst 3d8 (still up to +4 exploding
  d8s), Mind Sliver 3d6, Acid Splash 3d6.
- Saved sessions gain any slot level added by a level-up at full, instead of
  showing 0 until the next Long Rest.

### Changed
- With the Staff of Power attuned in place of the Cloak of Protection: AC
  18 -> 19, every saving throw +1, and spell attacks +8 -> +10 (Sorcerous
  Burst and Chromatic Orb included). The Cloak stays in inventory, unattuned.

### Fixed
- The Items source filter now also shows spells you know that an item can
  cast too (Fireball from the Staff of Power), not just item-only spells.
- `docs/LANEZEL.md` was still at level 9; it now matches the sheet.
- Every module imports one `state.js` version (app.js had drifted to v24
  while the rest loaded v23).

## [1.0.0] - 2026-09-10

### Added
- Lanezel Havenwood character sheet: ability scores, saves, skills, spell
  slots, sorcery points, equipment, and dice roller.
- Session tracker: HP/temp-HP, conditions, exhaustion, death saves, and a
  persistent roll log (`api.php` + `data/state.json`).
- Madness engine with HP-linked intensity tiers and CSS-driven horror effects.
- 3D beholder eye and particle effects.
- Aberrant Spirit and Xanthrid companion trackers, plus polymorph forms.
- HP-based madness intensity floor: damage events now ratchet madness
  up to at least `(1 - hp/maxHp) * 100`, so a near-death character is
  guaranteed Singularity-tier madness regardless of how the damage
  was distributed.
- `'heal'` madness event: applying healing reduces intensity by
  `(amount / maxHp) * 30` — comparable to a short rest's 40% trim,
  so binding wounds calms the eldritch noise but doesn't replace
  resting. Only fires for actual HP gained (overheal at full HP is
  a no-op).

### Changed
- Damage event scaling factor bumped 40 → 100 so cumulative damage
  equal to maxHp produces full madness intensity (was capped at ~40%
  no matter how many hits you took).
- Xanthrid dismiss now preserves `clairvoyanceUsed` so dismiss/
  re-summon can't bypass the once-per-summon clairvoyance limit.
  Summon branch still resets the flag — a fresh summon gets a fresh
  charge.
- Madness toggle long-press handler tightened: `pointerleave` /
  `pointercancel` now abort the gesture, so press → drag off →
  release no longer fires the toggle.

### Fixed
- `initBeholder()` ReferenceError in `js/app.js` that silently broke
  the madness toggle, particle system, dice portal hook, localStorage
  → server madness migration, tentacle cursor zones, reality warp,
  collapsible panels, the shared rAF tick loop, and the deferred
  beholder init. The static import was removed in 6c10ae1 but the
  bare call site survived; deleted that line — beholder still inits
  via the dynamic-import `.then(...)` chain.
- Split-module-instance bug: ESM modules cache by URL including the
  query string, so `madness.js?v=4`, `?v=6`, and `?v=7` produced
  separate module instances each with their own `intensity` and
  `listeners` array. `beholder-3d.js` and `particles.js` were
  subscribed to one instance's listeners while `ui.js`/`rest.js`
  fired events into another, so the beholder never received madness
  updates and didn't scale with intensity. All live importers now
  align on `madness.js?v=8`.
