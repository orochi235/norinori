# TODO

## Diagrams have no accessible name

`nn-diagram.js:NNDiagram.render` writes a bare SVG into the shadow root, and `NNSequence.render`
lays out diagrams, arrows, and captions with nothing tying them together. A screen reader gets no
name for a board and no reading of a deduction sequence. Needs a decision on what to announce: an
authored `aria-label`-style attribute on each element, a summary generated from the regions and
cell states, or both. (filed 2026-11-15 from automated review)

## Smaller gaps in the page

- The lemma numbers skip 4. Consider renumbering.
- Axiom 9 (checkerboard parity) could use a second diagram illustrating the constraint. (both from April 2026)
