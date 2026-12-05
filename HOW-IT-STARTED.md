# How Project Belec started: from one idea to an AI design office

## Day 1 · 15 November 2026

Within our first hour of using Grok Bot, we wrote:

> I have a concept for a family house. I want us to build a system of AI agents that you manage, so that in the end we get the most complete, highest-quality design possible: all drawings, materials and building services, so a licensed architect can easily finish it.

The architectural concept was by **MiMo Architects**. The question was how far we could develop it into a coordinated house design with a team of agents, while leaving formal verification, permit documentation, and sign-off to licensed professionals.

### The first plan

Grok Bot proposed working in phases. It split the work into architecture, structure, building services, energy and materials, cost planning, and regulatory and drawing review. The review agent would also cross-check the other agents' work. The energy target was a nearly zero-energy building (nZEB).

Our next message set the direction:

> I'd also like a 3D model … can you work everything out yourself and only ask me for decisions? Can our agents work 24/7?

The working agreement was to let the coordinator handle clear drafting and coordination choices, bring material trade-offs back to us, use the strongest models available when useful, and let work continue overnight where possible. That was a goal, not a claim that the system ran continuously.

### The first obstacle: getting the concept into the workspace

The concept PDF was 51 MB and too large to send through the chat we were using, so we transferred it through Google Drive. The first job was to read the concept, establish the brief, and check what the municipal spatial plan allows, including height, roof pitch, and setbacks.

## How the team grew

- **Concept review:** We turned the source concept and planning constraints into a brief the agents could work from.
- **First drawing revisions:** The team produced early code-generated drawings in revisions A and B, developed the structural and energy concepts, and started a 3D model.
- **Specialist agents:** We split architecture, structural and energy design, building services, drawing review and cost estimating, and 3D BIM into separate roles. Later we added interior design, landscape architecture, constructability review, and a Lifetime Resident agent. The constructability role was framed around the judgment of an experienced site manager; the Lifetime Resident role asks how the house would work across different stages of life, including life with a cat.
- **Revision cycles:** Revisions C through C4 followed, with revision D in progress at the time of this retrospective. Plain-language comments became specific drawing changes. The agents compared details across disciplines and flagged things we or our project team still had to decide.

## What we asked the agents to protect

Our working targets were **€150,000**, with a **€180,000 ceiling**, and a no-piles foundation brief for a house on the footprint of an old wine cellar. We also wanted to preserve the original concept's round roof window, thin roof edges, and minimal frames. These are owner constraints, not evidence that the final cost or foundation solution has been verified.

## Three weeks in

It started with one sentence: “I have a house concept. Build me a team of AI agents.” Three weeks later, we had a lead Grok Bot, nine specialist agents, and several iterations of the drawing set. Two non-architect owners could now discuss design details down to millimetres, while design approval and professional verification stayed with people.

[See how the agents actually hand work over in the project log](PROJECT-LOG.md) · [Meet the whole team](README.md)

*Retrospective based on our project notes and early Grok Bot conversations. The opening messages have been translated from Croatian.*
