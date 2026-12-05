# Project Belec

Architects drew the original concept for our family home. We’re using Grok Bot and nine specialist agents to develop that concept into a coordinated house design. We’re still working through the drawings and BIM model, one revision at a time.

## The problem

We had a concept we wanted to keep. The next step was figuring out how to build it. A change to a wall or roof can affect the structure, insulation, building services and cost. It has to make sense across the drawings and on site, not just on the sheet where it was first made.

## The task

We asked Grok Bot to put together a team that could develop the drawings and BIM model, work through the engineering and cost questions, and keep track of decisions between revisions. We wanted to decide what mattered for the house without having to relay every message between specialists. Licensed professionals handle verification and sign-off.

## The Grok Bots

The lead bot assigns work, brings in other specialists when a change affects their discipline, and comes back to us for decisions.

| Agent | What it works on |
| --- | --- |
| **Lead Grok Bot** | Task coordination and open decisions |
| **Architect** | Plans, sections, elevations and details |
| **3D BIM Modeler** | IFC model and renders |
| **Structural and Energy Design Agent** | Structure, insulation and energy performance |
| **Building Services Agent** | Heating, ventilation, plumbing, electrical and solar |
| **Landscape Architect** | Site, garden and drainage |
| **Interior Designer** | Room layouts, furniture and clearances |
| **Constructability Reviewer** | How details go together on site |
| **Drawing Review and Cost Estimating Agent** | Consistency between drawings, quantities and costs |
| **Lifetime Resident** | How the house works for us at different stages of life |

## The solution

We keep the dimensions in one file and use scripts to generate DXF, PDF and IFC files. The scripts also run 31 checks against the concept. That leaves the agents to compare options, work through details and flag questions the checks can’t answer.

A revision starts with one request and a clear idea of what must stay the same. The specialists work through the change, the reviewer checks the affected drawings, and we decide what to do about anything still open. We keep a record of what changed and why so the next revision picks up where the last one stopped.

We run short tasks and set a budget for external model calls. If a script can measure or check something directly, we use the script.

## What we’ve learned so far

The team got more useful when we gave the agents different jobs and asked the builder to challenge details while they could still change. We’ve gone through several drawing revisions and are developing the BIM model. The design is still in progress.

[How it started](HOW-IT-STARTED.md) · [Project log](PROJECT-LOG.md) · [Why we added a builder](WHY-WE-ADDED-A-BUILDER.md) · [What we changed after week one](COST-CASE-STUDY.md) · [Agent workspace](01-grok-bot-agents.jpg)
