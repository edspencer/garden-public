# Irrigation System

## Overview

We have a custom-built irrigation system that solves common problems with low pressure and algae-clogged filters from our municipal non-potable irrigation water. The system uses a buffer tank and dedicated pump to provide consistent, reliable irrigation pressure.

## System Components

### Water Source
- **Provider**: Municipal non-potable irrigation water
- **Type**: Semi-treated, non-potable irrigation water
- **Issues**:
  - Often contains heavy algae
  - Pressure drops significantly during drought periods
  - Standard 1.5" spin filters clog very quickly
  - Smells unpleasant

### Filtration System

```
                    Municipal Supply (1" pipe)
                           |
                           v
            +--------------+--------------+
            |          SPLITTER           |
            |      (1" to 3 channels)     |
            +--+----------+----------+----+
               |          |          |
               v          v          v
           +-------+  +-------+  +-------+
           |COARSE |  |COARSE |  |COARSE |  <-- Stage 1: Coarse filters
           |FILTER |  |FILTER |  |FILTER |
           +---+---+  +---+---+  +---+---+
               |          |          |
               v          v          v
           +-------+  +-------+  +-------+
           | FINE  |  | FINE  |  | FINE  |  <-- Stage 2: Fine filters
           |FILTER |  |FILTER |  |FILTER |
           +---+---+  +---+---+  +---+---+
               |          |          |
               +----------+----------+
                          |
                          v
            +-----------------------------+
            |                             |
            |     IBC TOTE (275 gal)      |
            |     Typical level: ~200 gal |
            |                             |
            |  +---------------------+    |
            |  | Float Valve (cattle |    |  <-- Prevents overflow
            |  | trough style)       |    |
            |  +---------------------+    |
            |                             |
            |  +---------------------+    |
            |  | Float Switch        |    |  <-- Low-water pump protection
            |  +---------------------+    |
            |                             |
            +-------------+---------------+
                          |
                          v
            +-----------------------------+
            |      IRRIGATION PUMP        |
            |  (provides pressure to      |
            |   irrigation zones)         |
            +-------------+---------------+
                          |
                          v
            +-----------------------------+
            |   IRRIGATION CONTROLLER     |
            |   (zone control)            |
            +-----------------------------+
                          |
                          v
                  Sprinkler Zones
```

### Six-Filter Manifold
- **Configuration**: 3 parallel channels x 2-stage filtration = 6 total filters
- **Stage 1**: Coarse spin filters (removes large debris and algae clumps)
- **Stage 2**: Fine spin filters (removes smaller particles)
- **Benefit**: Higher flow capacity than single filter; redundancy if one channel clogs first

### Storage Tank
- **Type**: IBC Tote
- **Capacity**: 275 gallons
- **Operating Level**: Typically maintained at ~200 gallons
- **Fill Control**: Float valve (cattle trough style) prevents overflow

### Pump Protection
- **Float Switch**: Cuts pump power when water level drops too low
  - Prevents pump from running dry
  - Prevents pump from sucking air
  - Auto-restarts when water level recovers
- **Benefit**: Protects equipment; prevents thrashing during low-supply periods

### Irrigation Pump
- **Function**: Provides consistent pressure to all irrigation zones
- **Trigger**: Activated by irrigation controller when zone calls for water
- **Advantage**: Not dependent on municipal supply pressure

## Maintenance Schedule

### Filter Cleaning
| Task | Frequency | Notes |
|------|-----------|-------|
| Check filter pressure | Weekly | Visual inspection or pressure gauge if installed |
| Clean filters | As needed (often weekly during algae blooms) | All 6 filters may need cleaning |
| Inspect for damage | Monthly | Look for cracked housings or degraded filter elements |

**Warning Signs Filters Need Cleaning**:
- Tank not filling fast enough to keep up with irrigation
- Pump cutting out frequently (float switch activating)
- Visible reduction in sprinkler pressure
- Green/brown buildup visible through filter housings

### Tank Maintenance
| Task | Frequency | Notes |
|------|-----------|-------|
| Check tank level | Weekly | Should be ~200 gallons normally |
| Inspect float valve | Monthly | Ensure it's seating properly |
| Clean tank interior | Annually or as needed | Algae can accumulate on walls |
| Check float switch | Monthly | Test by manually lifting; pump should cut |

### Pump Maintenance
| Task | Frequency | Notes |
|------|-----------|-------|
| Listen for unusual sounds | Weekly | Cavitation, grinding = problems |
| Check for leaks | Monthly | Around seals and connections |
| Professional service | Annually | Or per manufacturer recommendation |

## Troubleshooting

| Symptom | Likely Cause | Solution |
|---------|--------------|----------|
| Sprinklers weak/not working | Clogged filters | Clean all 6 filters |
| Pump runs but no water | Tank empty; filters completely blocked | Clean filters; wait for tank to refill |
| Pump cuts in and out | Low tank level; float switch activating | Clean filters to improve flow |
| Tank not filling | Municipal pressure low or filters clogged | Clean filters; check supply |
| Tank overflowing | Float valve stuck/failed | Replace or clean float valve |

## Future Improvement: On-Site Well

### Rationale
- Eliminate dependency on municipal water quality and pressure
- Reduce filter maintenance burden
- Provide consistent, clean water supply
- More drought-resistant

### Research Findings
- **Aquifer depth**: Approximately 25 feet
- **Drilling method**: PVC pipe threading with pressure washer
- **Status**: Planned but not yet implemented

### Estimated Components Needed
- Well point or screen
- PVC pipe (schedule 40 or 80)
- Pressure washer for jetting
- Well pump (submersible or jet pump)
- Pressure tank (optional, depending on setup)
- Check valve and piping to integrate with existing tank

### Integration Plan
Once well is operational:
1. Well would fill IBC tank directly (or supplement municipal supply)
2. Existing pump and distribution system remains unchanged
3. May be able to bypass or reduce municipal dependency entirely

---

## System Benefits Summary

| Problem (Neighbors' Systems) | Our Solution |
|------------------------------|--------------|
| Low municipal pressure during drought | Buffer tank + dedicated pump |
| Single filter clogs constantly | 6-filter manifold with 3x capacity |
| Pump damage from low pressure | Float switch protection |
| Inconsistent sprinkler performance | Consistent pump pressure regardless of supply |
| Filter overwhelmed by algae | Two-stage filtration (coarse + fine) |

---
*Last updated: February 2026*
