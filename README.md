# Claude Skills

## paper-deep-read-doc

Turns an academic paper (PDF) into a paragraph-by-paragraph close-reading **Claude Doc**:

- Every paragraph: its location in the original (page / paragraph), a point-by-point walkthrough of what each sentence says, key terms, and commentary. The paper's own text is not reproduced; read the doc next to the PDF
- Every figure: annotated directly on the image (shaded regions, arrows, numbered markers) and placed right after the paragraph that cites it, with step-by-step "how to read this figure" notes
- Formulas as LaTeX blocks; inline symbols with real sub/superscripts
- At the end: a synthesis of the whole paper, the causal chain, a claims-to-evidence table, background, critical reading, and a key-numbers cheat sheet
- Questions asked in doc comments are answered in the thread and added to the doc as concept notes

(This skill used to produce a slide deck, as `paper-deep-read-slides`. It now produces a Claude Doc by default; ask explicitly if you want slides or a .pptx.)

### Usage

Put the `paper-deep-read-doc/` folder into Claude's skills directory (or upload the skill in Claude), then upload a paper PDF (and its SI) and ask for a close reading.

### Files

- `paper-deep-read-doc/SKILL.md`: the skill instructions (workflow, doc structure, formula rules, figure-annotation method, checks, and iteration rules)
- `paper-deep-read-doc/figure-guides/`: a library of reading guides for figures common in electrochemistry / battery papers, one file per figure type:
  CV/LSV, RDE/Levich/K–L, Tafel, EIS/DRT, XPS, XRD (including 2D-XRD and texture), SEM, plating/stripping Coulombic efficiency, full-cell performance.
  Each guide covers: what it measures, axes, reading steps, a feature → meaning table, annotation suggestions, common pitfalls, and a case library.
  After reading a new paper, append what you learned to the matching guide's case library; create guides for new figure types from `_TEMPLATE.md`.
