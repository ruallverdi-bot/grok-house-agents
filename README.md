# Multi-Agent System for Private House Construction

> [**View live project evidence**](WORK-EVIDENCE.md): Grok Bot workspace, an agent coordination example, and selected drawing screenshots.

A running multi-agent workflow built with Grok Bots to coordinate the design of a private family home, based on a concept by MiMo Architects. This repository documents the system; it does not host or run the agents.

## Agents

| Agent | Role |
| --- | --- |
| **Grok Bot** (main) | Coordinates tasks, specialist handoffs, and owner decisions |
| **Kuća – Arhitekt** | Architectural development: plans, sections, elevations, details, and DXF drawings |
| **Kuća – 3D BIM modelar** | IFC modeling and renders against the concept |
| **Kuća – Konstruktor i energetičar** | Structural concepts, thermal insulation, and nZEB calculations |
| **Kuća – Instalater** | HVAC, solar, electrical, plumbing, and ventilation |
| **Kuća – Krajobrazni arhitekt** | Site and garden design, stormwater, planting, and outdoor spaces |
| **Kuća – Dizajner interijera** | Interior layouts, ergonomics, and furniture planning |
| **Kuća – Voditelj građenja** | Constructability and cost realism |
| **Kuća – Kontrolor i troškovnik** | Quality control, material specifications, and cost estimates |
| **Kuća – Stanar kroz život** | Tests usability at different stages of life |

## How it works

1. The main coordinator receives a task and passes it to the relevant specialist.
2. Agents work from shared project files, status, and logs, with cross-review by other models and iterative refinement.
3. Agents flag missing information instead of inventing it. They propose changes and do not override locked owner decisions.
4. Communication is in Croatian with the owner and concise English between bots. Project decisions and technical verification remain with people.

## What we would test with Grok for Builders

We would use the live project to test narrower handoffs between agents and more reliable drawing reviews. We would track the time and cost per human-verified finding, including retries, and share reproducible examples of what works and where Grok Bot loses context or produces unsupported findings.

## Privacy and reviewer access

This repository is private. The evidence page includes selected screenshots for authorized reviewers. Original drawing files, BIM models, and full project documentation are not included.
