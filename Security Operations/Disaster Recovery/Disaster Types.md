A **disaster** is any event that disrupts critical operations long enough to threaten the organization. Disaster recovery planning (see [[BCP vs DRP]]) starts from the threats that matter locally, which come out of the likelihood and impact analysis in [[Business Impact Analysis]]. Geography decides which are realistic: an earthquake plan is pointless in a flat inland region, a flood plan pointless on a hill.

## Natural Disasters

| Disaster | Typical impact | Typical mitigation |
|---|---|---|
| **Earthquake** | Structural damage, power and network cuts, fires, broken pipes | Avoid fault zones, seismic-rated construction, anchored racks, off-site backups |
| **Flood** | Water damage, site inaccessible, power loss | Avoid flood plains, equipment above ground level, no basement data centers, leak detection (see [[Utilities and Equipment Failure]]) |
| **Storm** (hurricane, tornado, lightning, ice) | Wind damage, outages, travel blocked, lightning surges | Hardened facilities, surge protection, generators, early-warning monitoring |
| **Fire** | Equipment and facility loss, smoke and water damage | Detection and suppression (see [[Fire Protection]]), fire-rated construction |
| **Pandemic** | Staff unavailable, **facilities fine but people absent** | Remote work capability, cross-training, succession, cloud-based services |
| **Other** (volcano, wildfire, extreme heat, drought) | Regional: air quality, water and cooling shortage, evacuation | Site selection, regional diversity of sites |

- A pandemic is the odd one out: **no physical damage**, so it attacks the people dimension of continuity.
- **Regional events** (a quake, a hurricane) take out the primary and a nearby alternate site together, so the alternate site must be **far enough away** (see [[Recovery Strategy]]).

## Human-Made Disasters

| Disaster                                                       | Typical impact                                | Typical mitigation                                                                                                                            |
| -------------------------------------------------------------- | --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Fire** (arson, accident, electrical)                         | As above, often from carelessness             | Fire prevention, housekeeping, suppression                                                                                                    |
| **Terrorism**                                                  | Casualties, building loss, area closed        | Location choice, perimeter and access control (see [[Perimeter Security Controls]]), personnel safety (see [[Personnel Safety and Security]]) |
| **Bombing / explosion** (also industrial accidents, gas leaks) | Structural loss, area evacuated               | Setback distance, blast-resistant design, evacuation plans                                                                                    |
| **Power outage**                                               | Systems down, data corruption                 | UPS and generators (see [[Fault Tolerance and High Availability]])                                                                            |
| **Network, utility, and infrastructure failure**               | Connectivity, water, cooling, or telecom lost | Redundant carriers and paths, diverse routing, SLAs                                                                                           |
| **Hardware / software failure**                                | Outage, data loss, bad patches                | Redundancy, spares, change control (see [[Change Management]])                                                                                |
| **Strikes / picketing**                                        | Staff absent, site blocked, supply disruption | Cross-trained staff, contractors, alternate access, good labor relations                                                                      |
| **Theft / vandalism**                                          | Equipment or data loss, sabotage              | Physical controls (see [[Physical Access Controls]]), insider controls (see [[Personnel Security Lifecycle]])                                 |

- **Utilities are shared dependencies.** A single carrier, a single power feed, or a single route into the building is a single point of failure even when the servers are redundant.
- **Cyberattacks** (ransomware, destructive malware) are also disasters when they take systems out for days, and are handled by [[Incident Response Process]] with recovery from backups.

## Key Points

- **Likelihood is local**: plan for the disasters the location and business make realistic.
- **A pandemic** damages nothing but removes staff, so it tests remote work and cross-training.
- **Regional disasters** hit primary and nearby alternate sites together, so distance matters.
- **Utility and carrier dependencies** are single points of failure; diversify them.
