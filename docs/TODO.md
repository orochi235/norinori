# TODO

## Diagrams have no accessible name

`nn-diagram.js:NNDiagram.render` writes a bare SVG into the shadow root, and `NNSequence.render`
lays out diagrams, arrows, and captions with nothing tying them together. A screen reader gets no
name for a board and no reading of a deduction sequence. Needs a decision on what to announce: an
authored `aria-label`-style attribute on each element, a summary generated from the regions and
cell states, or both. (filed 2026-11-15 from automated review)

## Including nn-diagram.js twice throws

`nn-diagram.js` declares `class NNDiagram` and `class NNSequence` at the top level of a classic
script, so a second `<script src="nn-diagram.js">` on one page fails with a redeclaration error, and
calling `customElements.define` again would fail even if it got that far. Fixing it means wrapping
the file in a block (or shipping it as a module) and guarding each `define` with
`customElements.get`, which reindents the whole file. (filed 2026-11-15 from automated review)

## Regions can claim the same cell

`nn-diagram.js:NNDiagram.parseRegion` accepts a cell listed in two regions without complaint, and
the renderer then draws borders for whichever region it saw last. A warning naming the cell and both
regions would catch authoring mistakes in `index.html`. (filed 2026-11-15 from automated review)
