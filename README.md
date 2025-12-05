# Coup 4 - C&C Generals Zero Hour Map

**Map started by:** belzebubukas

## Intended Way of Working

### Player Setup
- **Two GLA Players** start at opposite sides of the map
  - No construction capabilities
  - Pre-built structures:
    - Barracks (custom)
    - War Factory (custom)
    - Airfield (custom)
    - Base defenses (Stinger sites with some units replaced by machinegunners)
  - Both players are vanilla GLA
  - Can produce a modified set of GLA troops (implemented except for airfield)

### Third Player - USA (AI Controlled)
- Owns the large base in the middle
- Performs scripted actions:
  - **a)** Air reinforcements arrive after a timer expires
  - **b)** Electronic base defenses activate after a timer
    - Kill USA IT security services (repurposed Chinese hacker) to extend timer
    - Initially disabled until either player forces a "Windows update" on the USA base
  - **c)** Only basic vehicles are manned (mostly Humvees)
    - Drivers and pilots are away for mandatory training
    - Lots of unmanned equipment available for capture

### Objective
- GLA players compete to gain control of the USA base
- **TODO:** Create funny names for the GLA factions

## Game Mechanics

### Infantry
- Infantry will be cheap or free
- Production limited by having only one barracks per player

### Capturable Structures
Structures in the USA base (airfield, helipad, various war factories) can be captured and provide:
- **a)** Passive income generation (like an oil derrick)
- **b)** Production capability for USA planes/tanks/helicopters
- **c)** Resource drop-off points for supply trucks (reskinned Chinese trucks to appear as USA trucks)

## What's Needed

- [ ] **Map detailing:** Outskirts of the map need mapping and detailing (currently placeholder)
- [ ] **Scripting:** Can be done by me, but contributions are welcome
- [ ] **GLA faction names:** Need funny/creative names for the two GLA players

---

**Note:** There's a lot to add to this map. If you have questions, please ask!