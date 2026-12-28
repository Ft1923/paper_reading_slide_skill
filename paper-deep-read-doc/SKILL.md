---
name: paper-deep-read-doc
description: Turn an academic paper PDF into a paragraph-by-paragraph close-reading Claude Doc — per-paragraph walkthrough + commentary, annotated figures placed right after the paragraph that cites them, LaTeX formulas, and a full-paper synthesis with background. Use when a user uploads a paper and asks for a close reading, explanation, or reading notes.
---

# Paper close-reading doc (paragraph walkthrough + annotated figures + synthesis)

Goal: with this doc in hand, the reader can follow the paper paragraph by paragraph next to the original PDF, understand every figure, and know what story the whole paper tells and where it sits in its field.

## 0. Deliverable
- Default to **one Claude Doc** (Docs connector), a single tab. Make a .pptx / .docx / Slides deck only when the user explicitly asks for that format.
- Language: commentary in the user's language (e.g. Chinese); technical terms given as "中文（English）" the first time.
- **Do not reproduce the paper's text.** No English original and no full sentence-by-sentence translation: that republishes the copyrighted article. Instead, for every paragraph give its location (page / paragraph), a point-by-point account in your own words of what each sentence says, the key terms, and your commentary. Short quotes (< 15 words) only where the exact wording matters, e.g. an author's hedge. The reader keeps the PDF open alongside.

## 1. Read the paper (finish reading before writing)
0. Get the Supplementary Information (SI PDF, and the Source Data file if there is one) before you start. If the user only gave the main text, ask for the SI or fetch it from the publisher page.
1. `pdfinfo` for the page count; skim the whole paper once with `pdftotext -layout`.
2. For two-column papers, **extract column by column** (`pdftotext -x -y -W -H` on the left and right columns), otherwise paragraphs interleave. Reassemble paragraphs in the correct order.
3. Render every page with `pdftoppm -r 200` and look at each one: locate every figure, table, scheme, and equation; watch for equations missing from the PDF (if any, supply the standard form and say so in the doc).
4. Outline the paper: abstract, each introduction paragraph, each results subsection (with subheadings), conclusions; one-sentence claim per paragraph; each figure's panels and the claim each one supports.

## 2. Build order in the Docs connector
1. **Birth first**: the first call creates the doc skeleton — title, byline (date chip · author), and one `pending` block per section (overview, glossary, each paper section, synthesis). Open it for the user.
2. **Fill one section per call**, in reading order, replacing that section's pending block with `## <heading>` + body, so the user watches it fill. Drawn diagrams go last.
3. Keep content as structured data in a script (paragraph / figure / equation / custom entries) and generate the markdown from it, so one fix applies everywhere.
4. Later edits: re-read what changed since your last revision first; never overwrite the user's own edits (highlights, coloured text, inserted notes). Change words in place by `find`; avoid re-sending whole blocks the user has formatted.

## 3. Doc structure (in order)
1. **Title + byline + lead**: journal / year / pages, English title, translated title, authors; one sentence on what the paper shows.
2. **Overview**: a table — problem / finding / solution — plus one line on how to use the doc with the PDF.
3. **Glossary**: a table of the 6–12 concepts needed to read this paper, each in 1–2 plain-language sentences.
4. **One `##` heading per paper section**, followed by one sentence on "what question this section answers".
5. **Paragraph entries** (the bulk), one per original paragraph (no splitting for length):
   - Heading `#### §x 第 n 段（原文 p.k）：<the paragraph's claim>` — a claim, not "Paragraph 3"; get the causality right;
   - bullets: what each sentence says, in order, in your own words (key conclusions bold);
   - **解读：** analogies, why it matters, links to what comes before and after, the authors' hedges ("tentatively", etc.), and any short chain of reasoning or definition the reader needs.
   - **Figures follow the paragraph that cites them.** Directly under a paragraph entry, place the figure(s) it cites, in citation order, with reading steps written for *that paragraph's* claim; never batch a section's figures at its end. A figure cited by several paragraphs is placed after each, each copy highlighting the part that paragraph uses (explain the axes the first time only). Equation blocks go after the figures.
   - **Supplementary figures too**: when a paragraph's argument rests on Supplementary Figs./Tables that the main figures do not show, put those right after it as well, under the same rules. Figures mentioned only in passing can be skipped.
   - **"Find the data in the SI and analyse it"**: pull the authors' Source Data and recompute instead of restating the claim. Prefer ratios within one spectrum/sample over absolute intensities, check replicate consistency, and do an order-of-magnitude balance (e.g. monolayer capacity vs bulk change). Close with a table: author's claim / what the data show / verdict.
6. **Figure entries**: cover every panel. The annotated image (uploaded, see section 5), then
   - "How to read it" in 4 steps (what the axes are → what each line/color means → where the key features are → which sentence in the text it supports);
   - one bold "Takeaway" sentence.
7. **Full-paper synthesis** (a `## 全文综合` section with `###` subsections):
   - one-sentence thesis;
   - causal-chain diagram (a drawn widget, not a list);
   - claim → evidence → source table;
   - core concept comparison table (e.g. "classical theory vs this paper");
   - background (state of the field and its pain points; timeline of the theory);
   - experimental design worth learning from;
   - critical reading (the authors' own caveats, data points the text does not discuss, methodological questions);
   - key-numbers cheat sheet (table);
   - the paper retold in three sentences.

## 4. Formulas and symbols
- **Every displayed formula is a ```latex code block** of bare TeX (no `$`). The doc renders it; no MathJax/SVG step. Use it for equation entries, explainers and supplementary sections.
- **Inline symbols in running text use real sub/superscript formatting**, because the doc cannot render inline LaTeX:
  - Write the letters plain, then apply the baseline `sub` / `super` format to the index part only (e.g. `g` + sub `c`, `E` + super `0` + sub `f`, `i` + sub `0,ref`). Exponents drop their parentheses, as LaTeX would display them.
  - **Never type `_` or `^` in the markdown you send.** Paired underscores are parsed as italics (`i_a、i_c` turns into italic text), and both characters otherwise show literally.
  - Do not mix Unicode subscripts (αₐ, i₀) with formatted ones; pick formatting throughout. Chemical formulas (H₂O, O₂) may keep Unicode.
  - A bulk find/replace also matches inside ```latex blocks: scope it with `parentId`, or diff every latex block against the original afterwards and restore any it touched.
- Symbols inside self-drawn schematics use matplotlib mathtext. Formulas in comment replies are written as `$...$`.

## 5. Figure annotation ("drawing on the figures")
0. **Check the guide library first**: `figure-guides/` has one reading guide per figure type (CV/LSV, RDE/Levich, Tafel, EIS/DRT, XPS, XRD, SEM, plating Coulombic efficiency, full cell). Before writing the reading steps, drawing annotations, or raising questions, open the matching file and consult its case library. For a figure type not in the library, create a new guide from `figure-guides/_TEMPLATE.md`. After finishing a paper, append the new experience to the matching guide's case library.
1. Render figure pages with `pdftoppm -r 300` and crop each panel (estimate coordinates on the 200 dpi render, then convert). **Crops must be complete**: keep the panel letter, every tick label, every axis title (including a right-hand second axis), colour bars and legends.
2. **Positioning trick**: overlay a numbered 10×10 grid on a copy of each cropped panel and read the grid image to get relative coordinates (0–1) for annotations; then draw on the clean image.
3. Draw with PIL: semi-transparent shaded regions, arrows, dashed boxes / ellipses, numbered circles, bordered text labels.
   - Fonts: Noto Sans CJK for CJK text; fall back per character to DejaVu Sans for glyphs the CJK font lacks (super/subscript digits, ⁻, ₀, etc.), otherwise they render as boxes.
   - Do not cover data curves with labels; if there is no room, pad the image (top/bottom/right) and write there.
   - Use a fixed set of 4–5 colors, consistent with the colors used for regions/pathways in the commentary.
4. Assemble a contact sheet of all annotated panels and check for overlaps, misplacements, and labels running off the edge. Also scan a ~3 px border of every raw crop for dark pixels and inspect each edge that touches content; if an axis label is cut, widen the crop and rescale the 0–1 annotation coordinates. If the source figure itself is clipped, say so in the doc.
5. Upload each image through the Docs connector (upload → blob) and embed it directly under the paragraph that cites it. Simulated or re-plotted figures follow the same placement and say that they are reproductions.

## 6. Checks (required before handing over)
- Export the tab to markdown/HTML and grep the prose (outside latex blocks) for leftover `_`, `^`, `**`, `\_`, Unicode-subscript symbols and unintended italics.
- Diff every ```latex block against your source; all must be unchanged by later edits.
- Script-check the "paragraph → following figure" order against the citation list.
- Screenshot every drawn widget and fix overlaps or wrong characters (e.g. a look-alike Unicode letter used as a subscript).
- Remove slide wording left from earlier formats ("next slide", "on the right", "讲义").
- Verify every number, potential, and unit against the original; keep the authors' hedges ("tentatively", "qualitative").

## 7. Follow-up questions (comment-driven iteration)
Users often ask about basic concepts in doc comments. **By default every answer goes into the doc as well as the comment thread**; only when the user says "just answer" (只回答) do you reply in the thread alone and leave the doc unchanged. Read the whole thread first, and reply in that thread with a doc comment (not in chat). Handle them as follows:
- **Concept questions** ("what is X, how is it measured"): insert a `#### 概念补充：<topic>` entry directly under the commented paragraph, with a self-drawn schematic (matplotlib/PIL image, or a drawn widget), "how to read it" steps, and a one-line takeaway. Cover the definition, units, physical meaning, how to read it, what it reveals, when it applies and its limits, and — for a method — how to do it yourself (steps and parameters). Put large background concepts, or anything the user asks to have "at the end", in a `## 补充讲解` section at the end of the doc.
- **"How was this figure obtained"**: an entry directly under that figure (method, equation, caveats).
- **"Draw it" / "write it here"**: "draw a picture" means a self-drawn schematic, not prose; "draw it on this figure" means replacing that image with an annotated version in place; "write it here" means adding to that same entry, not a new one elsewhere.
- **Challenge questions**: answer directly and honestly (what the authors did, what they did not prove, what experiment would settle it) and add the analysis under that paragraph or to the critical-reading subsection.
- If you find that one of your own headings or commentaries had the causality wrong, fix it and say so in the reply.
- Keep the session message to one line; the answer lives in the thread and the doc.
