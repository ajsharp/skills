---
name: workflow-diagram
description: Draw how something works as an interactive diagram on an HTML canvas, with boxes, labeled arrows and step-by-step walkthroughs. Use when Alex asks for a diagram, a flow, a system design, or how something works.
---

# Workflow diagram

One HTML page with a canvas you can pan and zoom. A list on the side holds walkthroughs. Picking one dims everything else and steps through it, with one plain sentence per step.

`template.html` in this folder holds the whole page with a made-up example. Only the `SPEC` object near the top of its script changes. The drawing code below it works for any diagram.

## Get the facts first

Read the code, docs, notes or chat that describe the system. Don't guess parts, links, costs or limits. Draw what isn't settled as an open question (`unknown: true`).

Skip the diagram for something with one or two steps. A sentence is enough.

## Build it

1. **Copy `template.html`** to a new file. If the project has a place and naming rule for diagrams, follow it. Otherwise use `YYYY-MM-DD-<topic>.html`.
2. **Write the walkthroughs first.** List the 3 to 8 questions or requirements the diagram must answer. Each becomes a scenario: a short title, a one-line claim, and 2 to 5 steps. They decide which boxes and arrows you need.
3. **Boxes (`nodes`).** Aim for 8 to 16. Each has a short `label`, a few words of `sub`, and an `about` of one or two sentences that shows when you tap it.
4. **Regions (`groups`).** Put boxes that belong to one system or team in a group.
5. **Arrows (`edges`).** Every arrow has a label that says what travels along it, in a few words. `style` says how it travels: `push`, `webhook`, `api`, `open`, `human`, `internal`.
6. **Colors (`tones`).** Color means who owns the box: `person`, `agent`, `core`, `worker`, `outside`, `other`. Rename them for the key in `SPEC.tones`.
7. **Replace all the example content**, then update `<title>` and the `claude:search` description in the head.

The comment above `SPEC` lists every field.

## Lay it out

- People at the top or left, the main system in the middle, outside products around the edges.
- Boxes are about 180 x 72. Leave 100 or more between them so labels fit.
- Line boxes up on shared rows and columns.
- Route long arrows around boxes with `via` corner points. Move labels with `labelAt`, `labelDx` and `labelDy`.
- Give two arrows into one box different end points with `toPt`.

## Write it

Use plain words and short sentences. Each step says what happens, not how it is built. "The queue wakes the agent", not "an event is dispatched".

## Check it

A wrong id in an arrow or step stops the page with a message in the browser console that names it.

Take screenshots of the overview, every walkthrough, dark mode and a 390px wide phone. Fix:

- arrows that run through a box or a group's title
- labels on top of boxes or other labels
- two arrows drawn on one line
- text that spills out of a box

Walk through every step with the Next button and read each sentence against the arrows that light up.

## Share it

- In a repo, save the file where the project keeps diagrams and link it from the doc it explains.
- In a chat, publish it as a private artifact, or send the file if artifacts aren't available.
