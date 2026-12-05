# From burning money to a cost-controlled AI design office

A Project Belec case study. [How we started](HOW-IT-STARTED.md) · [Project log](PROJECT-LOG.md)

## Week one: what the usage logs told us

Our first instruction was to use the strongest models and keep the agents working around the clock. That combined external API calls with a lot of activity inside Grok Bot. One early log showed **63 external model calls, of which we counted 13 as useful**. Calls timed out, some returned no usable answer after consuming their budget, and some tasks went to two providers.

At the time, we felt we had used more than €100 worth of AI time. That was our impression, not a verified bill. The external API log estimated **€8–33**. Separately, work inside Grok used the weekly allowance in a few hours. We did not have a reliable euro value for that in-product usage, so we don't add it to the API estimate.

## What we built on 17 November 2026

| Change | What it did |
| --- | --- |
| **Budgeted API gateway** | Routed external model calls through a budget check. Before sending a request, it reserved the estimated worst-case cost against task, daily, and project limits. It reused exact matches from cache, allowed up to one retry after a dropped connection, reported cost by agent and model, and gave us an emergency shutoff. A cache hit made no new external call. |
| **One parametric source** | Put house dimensions in one parameter file. Scripts generated DXF, PDF, and IFC from it so one dimension change did not require a new AI drawing session. |
| **Checks in code** | Ran 31 checks against the concept, covering items such as wall thicknesses, roof edges, window heights, and room sizes. These checks used no model calls. |
| **Versioning and recovery** | Kept backups, a change history, and task state so interrupted work could resume rather than start over. |

In one subsequent drawing-review test, the external call cost **€0.89** and returned a report with 11 issues that the code checks didn't address. Our earlier attempt at the same task had ended in two failed external calls. This was one recorded run, not a benchmark for the whole project or a measure of the Grok usage it consumed.

## The long optimisation prompt we didn't adopt

We asked the lead bot to assess a detailed protocol before adopting it. Its estimate was that we already had about 70% of it. It pointed out that more bots would mean more handoffs and more context to load, that running around the clock conflicted with saving usage, and that a long instruction block would be reread on every turn. We kept the short rules that addressed the problem we had.

Our correction to the coordinator was simple:

> The work of your bots inside Grok isn't free, you burn the weekly pool very fast.

The bot had been using “free” to mean “no paid external API call.” We asked it to pause its routines and start one short task at a time. When the weekly allowance reached **94%** on another occasion, we slowed down again.

## Rules we kept

- Use scripts for measurement, repeatable checks, and drawing generation. Use a model when the task needs judgment.
- Add a saved procedure before adding a new agent. Use external models only when there is a specific reason.
- Keep agent-to-agent messages short and in English; project drawings and documents stay in Croatian.
- Let non-urgent messages wait rather than waking another agent. “Stop all agents” is our stop instruction.
- Work slowly enough to verify the result, and watch the weekly Grok allowance as well as the external API bill.

The main cost lever wasn't just model choice. It was deciding when an agent needed to talk to another agent at all.
