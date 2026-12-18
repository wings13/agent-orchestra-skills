---
name: layered-large-document
description: Build a large document or document set in approved layers. Use for long reports, manuals, proposals, or multi-document sets, especially when drafting is delegated to another model or agent and each stage must land on disk before the next begins.
---

# Build a large document in layers

## Plan the layers before writing

- Split the work into five layers, in this order, and write no body text before the heading layer is approved:
  1. Overall summary
  2. Per-document outline
  3. Full contents
  4. Heading skeleton (level 1 to level 3)
  5. Body, written section by section
- Show the user each layer and wait for approval before starting the next.
- Stop the heading layer at level-3 headings and show that skeleton before any body text is written.
- Keep the writing order separate from the landing order when urgency differs, and record the chosen order in the plan.

## Give the delegated agent a complete prompt

- List every source file in the prompt, with the non-negotiable conclusions and the exact output files for that layer.
- Give the agent one layer per prompt and keep each stage's reading and writing load small enough to finish in one run.
- Verify every listed source file is readable before blaming the prompt when a run fails; check file count and size against the list.
- Keep each prompt self-contained so the agent can run it alone, without the user pasting anything.

## Write one layer at a time and land it

- Write each layer to disk under a versioned file name as soon as it returns, then read it back to check size and headings against what was reported.
- Never treat a stage report or success message as proof the files exist; check timestamps and counts before reporting progress.
- Mark any number or claim that still needs checking as "needs verification" inside the layer itself, and carry that mark forward instead of inventing a value.
- Add approved extra items at the end of a chapter without renumbering existing headings, and update the totals for headings and unverified items after the addition.
- Check that definitions used in one document match the agreed definitions before the body stage starts, and align any mismatch first.

## Variations

- Combine with a multi-model split (plan / build / review on different lanes) while keeping the layered order inside each stage.
- Run a rendered-output visual check on the frozen finished set before delivery, so stage reports never stand in for the delivered files.
