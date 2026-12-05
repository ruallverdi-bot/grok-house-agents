# Project Belec

**Building our family home with Grok Bots**

We want to build a house. Architects drew the original concept, and we’re seeing how much of the design we can develop with a team of Grok Bots before we hand it to a licensed architect.

## The problem

We had a concept we wanted to keep. To build it, we still had to work out how everything would fit together, from the structure and building services to the materials and cost. A change in one part of the house can mean redoing work somewhere else. We needed a way to catch that as the design developed.

## The task

We’re trying to develop the whole design, part by part: drawings, a 3D BIM model, a bill of quantities and cost estimates. The aim is to give a licensed architect a package they can work from, refine and verify with the relevant engineers. Once the design is signed off and the necessary approvals are in place, we want to build the house from it.

## The Grok Bots

The lead bot assigns work to nine specialists, brings them together when their work overlaps, and comes back to us for decisions.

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
| **Drawing Review and Cost Estimating Agent** | Drawing checks, quantities and costs |
| **Lifetime Resident** | How the house works for us at different stages of life |

## The solution

We start tasks each day and let the bots work through them in the background. We take one part of the house at a time: agree on what needs to change, revise the drawings and model, check what else the change affects, and note what still needs a decision. Those notes give us somewhere to pick up the next day.

We use scripts to generate drawings and model files from a shared set of dimensions. The scripts do the repeatable checks; the bots compare options and flag details that need a closer look. We keep the tasks short and set a budget for external model calls.

## Where we are now

We’ve been through several drawing revisions and the model is still taking shape. We don’t yet know how much of this an architect will be able to carry forward or what will need reworking. We’ll find out as we go. The point of the project is to build the house.

[How it started](HOW-IT-STARTED.md) · [Project log](PROJECT-LOG.md) · [Independent drawing review](INDEPENDENT-DRAWING-REVIEW.md) · [Why we added a builder](WHY-WE-ADDED-A-BUILDER.md) · [What we changed after week one](COST-CASE-STUDY.md) · [Agent workspace](01-grok-bot-agents.jpg)
