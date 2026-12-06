# Figure guide: slides 4 and 5 (draw these yourself)

Use the same 5-node graph on both slides so the audience sees one story.
Tool: draw directly in PowerPoint/Keynote inside the dashed frame (about 5.9 x 4.7 in), or draw.io, then export PNG.
Colors (same as the charts): blue `#257de0`, orange `#f47230`, dark navy `#1B2B4B`, light gray `#EEF2F7`, mid gray `#5F6B7E`.
Fonts: Calibri, labels at least 14 pt. No clip art, no copied map screenshots.

## The shared graph (5 sensors)

Place nodes on a loose grid (x right, y down, units are rough thirds of the frame):

| Node | Position | Meaning |
|------|----------|---------|
| S1 | left-top | sensor on the west road |
| S2 | center | sensor at a busy junction (the "target" node) |
| S3 | right-top | sensor on the north-east road |
| S4 | center-bottom | sensor on the south road |
| S5 | right-bottom | sensor farther down the south road |

Edges (road connections): S1-S2, S2-S3, S2-S4, S4-S5. No edge S2-S5, so S5 is two hops from S2.

## Slide 4: map -> graph

Goal: show that a road network is a graph and that neighbors matter.

Layout: two panels with a big arrow between them.
1. **Left panel, "Road map"**
   - Draw 3 or 4 thick gray lines as roads meeting at one junction (a plus or a Y shape).
   - Put a small circle (sensor) on each road at the S1..S5 positions above.
   - Optional: color the road around S2 orange to suggest congestion.
2. **Arrow** in the middle (navy), labeled "abstract".
3. **Right panel, "Graph"**
   - Same S1..S5 positions, drawn as circles (about 0.5 in), labeled inside.
   - Draw the 4 edges as thin lines (2 px, mid gray).
   - Color S2 orange (congested), S1, S3, S4 light orange (will be affected), S5 blue (not yet).
4. **Caption under the figure** (one line, your words): what a node and an edge mean here.

Check: a viewer who sees only this slide can tell which road piece became which node.

## Slide 5: message passing

Goal: show how a node updates from its neighbors, and that k layers see k hops.

Layout: two small panels side by side, same graph in both.
1. **Panel "Layer 1"**
   - Highlight S2 as the target (blue, thick outline).
   - Draw arrows from S1, S3, S4 into S2 (navy, with arrowheads). Label the group "aggregate".
   - Next to S2 draw a small box "new h(S2)" with an arrow from S2, labeled "update".
   - Grey out S5 (light gray) to show S2 does not see it yet.
2. **Panel "Layer 2"**
   - Arrow S5 -> S4 in orange (S4 collects S5 first), then S4 -> S2 as before.
   - Label: "S5 reaches S2 in 2 layers".
3. **Feature vectors (optional but nice)**
   - Next to each node draw a tiny 3-bar icon (its features: for example speed, flow, time of day). After the update, S2's bars change height. Keep it abstract: no numbers.
4. **Formula strip** below (already on the slide): H(l+1) = f(H(l), A, W). Point to it with one line: A tells who the neighbors are.

Check: the audience can answer "what is each node doing in this step?" and "why do we need more than one layer?".

## Common mistakes to avoid
- Different node positions or colors on the two slides.
- Too many nodes (more than 6) or a real city map: it hides the idea.
- Labels smaller than 14 pt or gray text on gray fills.
- Arrows with no label: write one word per arrow group (aggregate, update).
