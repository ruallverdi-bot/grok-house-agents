# Why we review the exported drawings, not just the model

On 26 November, revision B was green. The automated checks had passed and our review bot had cleared the set. We still weren’t convinced, so we put the exported PDF through a separate ChatGPT session. It came back with six pages of corrections, which we gave to the Grok agents as the brief for revision C.

## What the first checks missed

The checks told us whether dimensions, openings and views agreed. They didn’t tell us whether someone could read the PDF. On some sheets, walls and roof layers printed as solid black. Details and labels were crowded together, other sheets had acres of empty space, and the PDF text couldn’t be searched or copied.

What made the report useful was its format: **sheet, visible defect, specific correction**. The agents could work through it without guessing what we meant by “make it clearer.”

| Example from our review | Correction we could check |
| --- | --- |
| Wall and roof layers disappeared into a solid fill. | Show the already defined layers with distinct hatches. Don’t fill in any missing specifications. |
| Details competed for space with an elevation. | Move them to a dedicated sheet and check legibility at the intended print size. |
| An undecided access detail was easy to mistake for a finished proposal. | Keep it marked “Open: owner decision.” Don’t draw a solution just to fill the gap. |
| The PDF had no searchable text. | Re-export with vector linework and searchable text; verify by finding and copying a label. |

Revision C came back as a 14-sheet working set with a dedicated detail sheet, clearer layers and labels, revision clouds and searchable text. We kept unresolved items open unless we had made a decision ourselves. The next review asked a different question: [how would someone actually build these details?](WHY-WE-ADDED-A-BUILDER.md)

## How to try it on your own drawings

1. Give a reviewer who wasn’t involved in drafting the **actual PDF you plan to issue**, plus your drawing conventions, what must stay fixed and what’s still open. If using an external service, share only sheets you have permission to share.
2. Ask it to look at the rendered sheets, not just extract the text. If it can’t see a page or read a callout, ask it to say so. Use the source model for checks that require exact geometry.
3. Turn the findings into a work order. Fix confirmed issues, re-export, and check the changed sheets plus any views they affect. If you pay for model calls, cap the review and recheck in advance.

### Copy-and-paste review brief

~~~text
Review this exported drawing set sheet by sheet. Focus on what a reader can
see at the intended print size: line hierarchy, material hatches, labels,
dimensions, scale, sheet layout and consistency between related views.

For each finding, return:
Sheet / location | Visible defect | Why it matters | Requested correction |
How to verify the fix | Priority (blocks issue / fix before issue / minor)

Identify unreadable or uncertain items as such. Follow the supplied drawing
conventions. Don't change the agreed design, invent missing dimensions or
materials, or turn an open decision into a drawing instruction. Flag items
that need the source model or a decision from the design team.
~~~

We made a separate visual pass part of our revision process. It catches a different class of problems from our geometry checks. Neither replaces an architect’s or engineer’s review.

[Back to Project Belec](README.md) · [Project log](PROJECT-LOG.md)
