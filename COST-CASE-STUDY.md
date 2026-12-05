# What we changed after our first week with Grok Bot

We started by asking for the strongest models and telling the agents to keep working overnight. One early log showed 63 external model calls. We counted 13 useful ones. Some timed out, some came back empty and some sent the same job to two services.

It felt like we’d burned over €100, but we didn’t have a bill that showed that. The external API log estimated €8–33. Separately, we ran through the weekly Grok allowance in a few hours. We couldn’t put a euro figure on that.

## 17 November: What we changed

- We put external calls behind a budget check. Before each call, it sets aside the worst-case cost against the task, daily and project limits. Repeat requests use the cached answer. It retries once if the connection drops, reports cost by agent and model, and gives us a kill switch.
- We put the house dimensions in one file. Scripts read it to generate DXF, PDF and IFC files. We can change a number and regenerate the drawings without starting another model session.
- We wrote 31 checks for things we could measure directly, including wall thickness, roof edges, window heights and room sizes.
- We kept backups and saved the task state so a stopped job wouldn’t start from scratch.

We tried the same drawing review again after two failed external calls. The new run cost €0.89 and reported 11 issues that the code checks hadn’t covered. That’s one test; we’re still learning which jobs are worth sending to a model.

## Why we stopped running around the clock

We found a long optimisation prompt that suggested six more bots. Before trying it, we asked our lead bot to read it. Its estimate was that we already did about 70% of what it described. The rest would mean more handoffs, more context to load, and a long prompt to read again on every turn. We kept a few short rules instead.

We also caught ourselves using the word “free” too loosely. A job could make no external API calls and still use up our Grok allowance. We paused the routines and ran one short task at a time. When the weekly allowance later hit 94%, we slowed down again.

Nowadays, if a script can measure, check or redraw something, we use the script. We add a saved procedure before adding a bot. We keep agent messages short and in English, and our drawings and documents in Croatian. Non-urgent messages can wait. If we say “Stop all agents,” we want everything to stop.

The change that mattered most was asking whether another agent needed to be involved at all. Every handoff gives a model more context to read. We’d rather spend that time on a decision the scripts can’t make.

[How we started](HOW-IT-STARTED.md) · [Project log](PROJECT-LOG.md)
