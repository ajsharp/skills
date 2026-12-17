---
name: workflow-diagram
description: Draw how something works as an HTML flowchart with one colored lane per service, team or person, boxes for steps, and labeled arrows. Use when Alex asks for a diagram, a flow, or how something works.
---

# Workflow diagram

A one-page HTML flowchart that shows who does each step, how, and what passes between steps. Copy the template at the end and change the content. Keep its look and its arrow code.

## When to use it

- A process crosses more than one service, system, team or person.
- You are comparing an old flow with a new one.
- A reader would otherwise ask "who does this step?"

Skip it for one or two steps. A sentence is enough.

## Get the facts first

Read the code, docs or notes that describe the flow. Don't guess steps, costs or limits. If a step is unclear, say so in its box or in the notes.

## Build it

1. **Copy the template** to a new file. If the project already has a place and naming rule for diagrams, follow it. Otherwise use `YYYY-MM-DD-<topic>-flow.html`. A new version of a flow is a new file, so older diagrams stay true to their date.
2. **Title and subtitle.** The title says what happens. The subtitle opens with the date and status in bold, such as "November 16, 2026. Proposed, not built yet." Then one or two sentences on what the flow covers.
3. **Lanes.** One per service, team or person that does work, in the order the flow first reaches them. Each lane has a `.band` and a `.lname` on the same grid row, and a color class (`blue`, `gray`, `purple`, `green`, `orange`). In software flows, our own code gets its own lane.
4. **Boxes.** Put each step in a `.cell` at its lane's row and its step's column. Set the column count in `.dia`. Inside a `.node`:
   - `.api`: how it's done, named exactly, such as "search API" or "weekly call". Optional.
   - `.t`: what the step does, in a few words.
   - `.d`: one sentence on how. Optional.
   - `.m`: a cost, limit or real example. Optional.
   - Add `start` for the first box, `dec` for a yes/no question, and `drop` for a dead end.
   - Two boxes can share one cell.
5. **Arrows.** Edit the `edges` list: `[from, to, label, exit side, entry side, turn]`.
   - Sides: `r`, `l`, `t`, `b`, and `lb` (left side, lower part, for a second arrow into the same box).
   - `b` to `b`, or `t` to `t`, draws a loop back to an earlier step.
   - `turn` is optional: how many pixels after the exit the arrow bends. Use the same number on every arrow when one box splits into several.
   - The label says what passes along the arrow, in one or two words.
   - When one box splits into several results, leave the labels empty and put the condition in each result's `.api` line ("if urgent").
6. **Notes.** Up to three cards below the chart: what each call or step returns, real results, and what changes. Say where any numbers came from. Leave out cards with nothing to say.
7. **Write in plain words.** Say what the thing does. "Remove repeats", not "dedupe".

## Check it

Take a full-page screenshot at 1500px wide and look at it. Fix:

- labels on top of boxes
- two arrows on one line
- arrows running through a box
- boxes off the edge

Check dark mode too. On a phone the chart scrolls sideways and the lane names stay pinned. That is expected.

## Share it

- In a repo, save the file where the project keeps diagrams and link it from the doc that describes the feature.
- In a chat, publish the file as a private artifact, or send the file if artifacts aren't available.

## Template

The content is a made-up example. Replace all of it.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Answering a support email</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap">
<style>
/* A left-to-right flowchart, one lane per service. Arrows are drawn in SVG from the boxes' real positions. */
:root {
  color-scheme: light;
  --bg: #f4f5f7; --fg: #1a1d24; --muted: #5f6675; --card: #ffffff; --line: #d9dde4; --wire: #8d95a3;
  --blue: #1f5fd1; --blue-bg: #e9f0fd; --gray: #4f5666; --gray-bg: #eceef2;
  --purple: #7a3fc4; --purple-bg: #f2ebfc; --green: #1d7f54; --green-bg: #e4f4eb;
  --orange: #b0531a; --orange-bg: #fbeee4; --drop: #a24a38;
  --sans: "IBM Plex Sans", system-ui, sans-serif;
  --mono: "IBM Plex Mono", ui-monospace, Menlo, monospace;
}
@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) {
  color-scheme: dark;
  --bg: #111318; --fg: #e5e8ee; --muted: #9aa1ae; --card: #1b1e25; --line: #2c313b; --wire: #6b7380;
  --blue: #8db0ff; --blue-bg: #172339; --gray: #b6bcc8; --gray-bg: #20242c;
  --purple: #c6a0ff; --purple-bg: #251c35; --green: #74d6a7; --green-bg: #142b23;
  --orange: #f0b183; --orange-bg: #33231a; --drop: #f0a08c } }
:root[data-theme="dark"] {
  color-scheme: dark;
  --bg: #111318; --fg: #e5e8ee; --muted: #9aa1ae; --card: #1b1e25; --line: #2c313b; --wire: #6b7380;
  --blue: #8db0ff; --blue-bg: #172339; --gray: #b6bcc8; --gray-bg: #20242c;
  --purple: #c6a0ff; --purple-bg: #251c35; --green: #74d6a7; --green-bg: #142b23;
  --orange: #f0b183; --orange-bg: #33231a; --drop: #f0a08c }

* { box-sizing: border-box; }
body { margin: 0; background: var(--bg); color: var(--fg); font: 15px/1.5 var(--sans); }
main { max-width: 1480px; margin: 0 auto; padding: 32px 16px 72px; }
h1 { font-size: 26px; margin: 0; text-wrap: balance; }
.sub { color: var(--muted); margin: 6px 0 22px; max-width: 70ch; }

.blue { --c: var(--blue); --cb: var(--blue-bg); }
.gray { --c: var(--gray); --cb: var(--gray-bg); }
.purple { --c: var(--purple); --cb: var(--purple-bg); }
.green { --c: var(--green); --cb: var(--green-bg); }
.orange { --c: var(--orange); --cb: var(--orange-bg); }

.scroll { overflow-x: auto; padding-bottom: 8px; }
/* Set the repeat count to the number of step columns. */
.dia { position: relative; display: grid; width: max-content;
  grid-template-columns: 104px repeat(6, 160px); column-gap: 60px; padding-right: 16px; }
.band { grid-column: 1 / -1; background: var(--cb); border-radius: 12px; margin: 5px -16px 5px 0; }
.lname { grid-column: 1; position: sticky; left: 0; z-index: 5; align-self: center;
  padding: 8px 6px 8px 14px; display: grid; gap: 2px; background: var(--cb); }
.lname b { font: 600 14px var(--sans); color: var(--c); }
.lname span { font: 11px var(--mono); color: var(--muted); }
.cell { z-index: 2; align-self: center; padding: 26px 0; display: grid; gap: 14px; }

.node { background: var(--card); border: 1.5px solid var(--c); border-radius: 9px; padding: 10px 12px; display: grid; gap: 4px; overflow-wrap: anywhere; }
.node .t { font: 600 14px/1.3 var(--sans); }
.node .api { font: 500 11px var(--mono); color: var(--c); }
.node .d { font: 12px/1.4 var(--sans); color: var(--muted); }
.node .m { font: 11px var(--mono); color: var(--muted); }
.node.dec { border-style: dashed; border-radius: 999px; text-align: center; padding: 14px 12px; }
.node.start { background: var(--cb); }
.node.drop { --c: var(--drop); }

svg.wires { position: absolute; top: 0; left: 0; z-index: 1; pointer-events: none; overflow: visible; }
svg.wires path { fill: none; stroke: var(--wire); stroke-width: 1.6; }
svg.wires .ah { fill: var(--wire); stroke: none; }
.elabel { position: absolute; z-index: 4; transform: translate(-50%, -50%); font: 500 10.5px var(--mono); color: var(--fg);
  background: var(--card); border: 1px solid var(--line); border-radius: 4px; padding: 1px 6px; white-space: nowrap; }

.notes { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 260px), 1fr)); gap: 16px; margin-top: 28px; }
.note { align-content: start; background: var(--card); border: 1px solid var(--line); border-radius: 8px; padding: 14px 16px; display: grid; gap: 8px; min-width: 0; }
.note h2 { font-size: 14px; color: var(--muted); margin: 0; }
.note p, .note li { margin: 0; font-size: 14px; }
.note ul { margin: 0; padding-left: 18px; display: grid; gap: 4px; }
.tw { overflow-x: auto; }
table { border-collapse: collapse; font: 12.5px var(--mono); }
td, th { padding: 3px 12px 3px 0; text-align: left; white-space: nowrap; }
th { font: 600 12px var(--sans); color: var(--muted); }
.hint { font-size: 12px; color: var(--muted); margin-top: 6px; }
</style>
</head>
<body>
<main>
  <h1>Answering a support email</h1>
  <p class="sub"><b>January 1, 2026. Made-up example.</b> Each lane is who does the work. Labels on the arrows say what passes between steps.</p>

  <div class="scroll">
    <div class="dia" id="dia">
      <!-- lanes -->
      <div class="band blue" style="grid-row:1"></div>
      <div class="band gray" style="grid-row:2"></div>
      <div class="band purple" style="grid-row:3"></div>
      <div class="band green" style="grid-row:4"></div>
      <div class="lname blue" style="grid-row:1"><b>Email</b><span>mail service</span></div>
      <div class="lname gray" style="grid-row:2"><b>Our code</b><span>no outside calls</span></div>
      <div class="lname purple" style="grid-row:3"><b>AI model</b><span>chat API</span></div>
      <div class="lname green" style="grid-row:4"><b>Support team</b><span>a person</span></div>

      <!-- steps: grid-row is the lane, grid-column is the step (2 is the first) -->
      <div class="cell blue" style="grid-row:1;grid-column:2">
        <div class="node start" id="n1"><span class="api">inbound webhook</span><span class="t">Email arrives</span><span class="d">The mail service sends us the message.</span></div>
      </div>
      <div class="cell gray" style="grid-row:2;grid-column:3">
        <div class="node" id="n2"><span class="t">Find the customer</span><span class="d">Match the sender to an account and load past tickets.</span><span class="m">last 5 tickets</span></div>
      </div>
      <div class="cell purple" style="grid-row:3;grid-column:4">
        <div class="node" id="n3"><span class="api">chat API</span><span class="t">Draft a reply</span><span class="d">Writes an answer from the help docs and past tickets.</span><span class="m">about 1¢ each</span></div>
      </div>
      <div class="cell gray" style="grid-row:2;grid-column:5">
        <div class="node dec" id="n4"><span class="t">Facts in the docs?</span></div>
      </div>
      <div class="cell purple" style="grid-row:3;grid-column:6">
        <div class="node" id="n5"><span class="api">chat API</span><span class="t">How sure is it?</span><span class="d">Scores the draft and flags anything risky.</span></div>
      </div>
      <div class="cell blue" style="grid-row:1;grid-column:7">
        <div class="node" id="n6"><span class="api">if sure</span><span class="t">Send the reply</span><span class="d">Goes out in the same thread.</span></div>
      </div>
      <div class="cell green" style="grid-row:4;grid-column:7">
        <div class="node" id="n7"><span class="api">if unsure or risky</span><span class="t">A person answers</span><span class="d">Gets the draft and the customer's history.</span></div>
      </div>

      <svg class="wires" id="wires" aria-hidden="true">
        <defs><marker id="ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah" d="M0,0 L10,5 L0,10 z"/></marker></defs>
      </svg>
    </div>
  </div>
  <p class="hint">On a narrow screen, scroll the chart sideways. Lane names stay pinned.</p>

  <div class="notes">
    <div class="note">
      <h2>The calls</h2>
      <div class="tw"><table>
        <tr><th>Step</th><th>Returns</th></tr>
        <tr><td>Draft a reply</td><td>one message</td></tr>
        <tr><td>How sure is it?</td><td>a score and flags</td></tr>
      </table></div>
    </div>
    <div class="note">
      <h2>What changes</h2>
      <ul>
        <li>Before: a person answered every email.</li>
        <li>Now: a person answers only the unsure or risky ones.</li>
      </ul>
    </div>
  </div>
</main>

<script>
(() => {
  const dia = document.getElementById("dia");
  const svg = document.getElementById("wires");
  const NS = "http://www.w3.org/2000/svg";
  // [from, to, label, exit side, entry side, turn (optional, pixels after the exit)]
  const edges = [
    ["n1", "n2", "message", "r", "l"],
    ["n2", "n3", "history", "r", "l"],
    ["n3", "n4", "draft", "r", "l"],
    ["n4", "n3", "no, retry", "t", "t"],
    ["n4", "n5", "yes", "r", "l"],
    ["n5", "n6", "", "r", "l", 32],
    ["n5", "n7", "", "r", "l", 32],
  ];
  const isSide = (s) => s === "r" || s === "l" || s === "lb";
  function pt(el, side) {
    const r = el.getBoundingClientRect(), c = dia.getBoundingClientRect();
    const x = r.left - c.left, y = r.top - c.top;
    if (side === "r") return [x + r.width, y + r.height / 2];
    if (side === "l") return [x, y + r.height / 2];
    if (side === "lb") return [x, y + r.height * 0.8];
    if (side === "t") return [x + r.width / 2, y];
    return [x + r.width / 2, y + r.height];
  }
  function route([x1, y1], [x2, y2], s1, s2, turn) {
    if (isSide(s1) && isSide(s2)) { // across, along, across
      const dir = s1 === "r" ? 1 : -1;
      const mx = turn ? x1 + dir * turn : s2 === "lb" ? x2 - 24 : (x1 + x2) / 2;
      const flat = Math.abs(y1 - y2) < 6;
      return [`M${x1},${y1} H${mx} V${y2} H${x2}`, flat ? (x1 + x2) / 2 : mx, (y1 + y2) / 2];
    }
    if (isSide(s1)) return [`M${x1},${y1} H${x2} V${y2}`, x2, (y1 + y2) / 2];
    if (isSide(s2)) return [`M${x1},${y1} V${y2} H${x2}`, x1, (y1 + y2) / 2];
    if (s1 === s2) { // loop back over or under both boxes
      const gap = turn || 18;
      const my = s1 === "t" ? Math.min(y1, y2) - gap : Math.max(y1, y2) + gap;
      return [`M${x1},${y1} V${my} H${x2} V${y2}`, (x1 + x2) / 2, my];
    }
    if (Math.abs(x1 - x2) < 2) return [`M${x1},${y1} V${y2}`, x1, (y1 + y2) / 2];
    const my = turn ? y1 + (s1 === "b" ? turn : -turn) : (y1 + y2) / 2;
    return [`M${x1},${y1} V${my} H${x2} V${y2}`, (x1 + x2) / 2, my];
  }
  function draw() {
    svg.setAttribute("width", dia.offsetWidth);
    svg.setAttribute("height", dia.offsetHeight);
    svg.querySelectorAll("path.w").forEach((p) => p.remove());
    dia.querySelectorAll(".elabel").forEach((l) => l.remove());
    for (const [a, b, label, s1, s2, turn] of edges) {
      const from = document.getElementById(a), to = document.getElementById(b);
      if (!from || !to) { console.error("No box for arrow", a, b); continue; }
      const [d, lx, ly] = route(pt(from, s1), pt(to, s2), s1, s2, turn);
      const p = document.createElementNS(NS, "path");
      p.setAttribute("d", d); p.setAttribute("class", "w"); p.setAttribute("marker-end", "url(#ah)");
      svg.appendChild(p);
      if (!label) continue;
      const l = document.createElement("div");
      l.className = "elabel"; l.textContent = label;
      l.style.left = lx + "px"; l.style.top = ly + "px";
      dia.appendChild(l);
    }
  }
  draw();
  if (document.fonts && document.fonts.ready) document.fonts.ready.then(draw);
  if (window.ResizeObserver) new ResizeObserver(draw).observe(dia);
  window.addEventListener("resize", draw);
})();
</script>
</body>
</html>
```
