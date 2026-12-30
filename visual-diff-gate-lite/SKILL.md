---
name: visual-diff-gate-lite
description: Verify any claim about how something looks — a screen, a page, a render, a chart, an edited image — by comparing it against a real capture of the thing itself, side by side, under matched conditions. Use whenever a visual result is about to be reported as matching, correct, fixed, or done.
---

# Visual Diff Gate — Lite

A claim about how something looks is only as good as the capture it was checked
against. This skill is the gate: no visual claim passes on description,
memory, or confidence. It passes on a matched pair — the claim on one side, a
real capture of the actual thing on the other — or it does not pass at all.

## The one rule

**No reference, no verdict.** If there is no real capture of the actual
artifact in its actual current state, the verdict is UNVERIFIED, and the
report says so in those words. A redrawn, recreated, or re-rendered stand-in
for the real thing is not a reference; a comparison built on one is void.

## When to run it

- Before reporting that a screen, page, or layout matches a design.
- Before reporting that a visual defect is fixed.
- Before accepting a generated or edited image as matching its subject.
- Before describing any visual state ("the chart shows…", "the button is…")
  in a report someone will act on.

## Procedure

1. **State the claim precisely.** One sentence, checkable: what should be
   visible, where, in what state. "Looks right" is not a claim.
2. **Capture the reference.** The real artifact, as it exists now, from the
   real surface it lives on — the running app, the shipped file, the live
   page. Not a mock, not a re-render, not last week's capture.
3. **Match the conditions.** Same size or viewport, same state (same screen,
   same data, same toggle positions), and for objects or characters the same
   pose and camera angle. If conditions cannot be matched, say which one is
   off — the comparison is weakened, and the verdict must carry that.
4. **Place the pair side by side at the same scale.** Align on fixed
   landmarks (edges, headers, known shapes) before judging anything.
5. **Walk the defect classes** (below), in order, over the whole frame —
   not just the spot the claim is about.
6. **Give a verdict per claim:** MATCH, DEFECT, or UNVERIFIED.
   - MATCH — the pair agrees on every point the claim makes.
   - DEFECT — name the class and the location ("DEFECT — state: the toggle
     renders off; the claim says on").
   - UNVERIFIED — no valid reference exists, or conditions could not be
     matched closely enough to judge.
7. **Report the pair, not adjectives.** The deliverable is the two images
   and the named findings. "Looks good" is not a finding.

## Defect classes

Walk all eight, every time:

1. **Missing element** — something the claim or design calls for is absent.
2. **Extra element** — something present that nothing called for.
3. **Geometry** — wrong size, proportion, position, or shape.
4. **Color and value** — wrong hue, wrong lightness, low contrast against
   its ground.
5. **Text and labels** — wrong words, truncation, wrapping that breaks the
   layout, labels that disagree with the state they name.
6. **Alignment and spacing** — drift from the grid, uneven gaps, elements
   crowding or colliding.
7. **State** — the capture shows a different state than the claim: a toggle
   off that was claimed on, a stale value, a loading or empty state standing
   in for the real one.
8. **Artifacts** — clipping, overlap, stray marks, seams, compression or
   rendering damage.

## Worked example (illustration)

Claim: "The settings screen now matches the approved design."
The reference is a fresh capture of the running app's settings screen, same
device width as the design frame. Side by side, three findings:
DEFECT — state: notifications toggle renders off; the design shows it on.
DEFECT — text: the "Sync frequency" label wraps to two lines and pushes the
row below it down; the design holds it on one line.
MATCH — header, section order, and footer agree.
Verdict: not a match. Two named defects, each with a class and a location —
fixable without a single round of "it still looks off."

## What this gate cannot do

- It judges correspondence, not taste. Whether a design is *good* is a
  different question; this gate answers whether the thing in front of you is
  the thing that was claimed.
- It cannot run without a capture route. If you cannot capture the real
  surface, every visual claim about it stays UNVERIFIED — report that
  plainly instead of softening it.

## The measurement this skill ships with

Run the gate on your next three visual claims. It is working if all three
carry a verdict backed by a matched reference pair, and zero pass on
description alone. If a claim slipped through without a capture, the gate —
not the claim — is what failed.

---

Hangry Software Skill Library — independent skills for use with Meta Muse.
More skills: https://hangrysoftware.com/skill-.library
Not affiliated with, sponsored, or endorsed by Meta.

Visual Diff Gate Lite is free software under the MIT License.
Copyright (c) 2026 Hangry Software LLC.
