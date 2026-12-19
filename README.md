# Figure & Table Guide

Zhuang Liu Lab @ Princeton University · By [Zhuang Liu](https://liuzhuang13.github.io/)

[中文版](README_CN.md)

**Related**: [Writing Guide](https://github.com/zlab-princeton-internal/writing-guide) · [AI Paper Checking](https://github.com/zlab-princeton-internal/ai-paper-checking) · [Peer Review System](https://github.com/zlab-princeton-internal/peer-review) · [Writing Self-Review](https://github.com/zlab-princeton-internal/paper-rating)

> This guide was originally intended for our group members. Others are welcome to adopt or adapt it.

## General Principle

- **In a good paper, a reader should be able to understand your core claims and conclusions just by scanning the key figures and tables, at most glancing at the captions and ideally without reading any body text.** If readers must read the text to understand your most important figures, the figures are not clear enough.

## Font (Most Common Issue)

- **Please use Arial (or Helvetica) for all text in figures** (diagrams, flowcharts, plots, axis labels, etc.). Avoid serif fonts (e.g., Times New Roman) in figures, unless you deliberately choose another clean font.
- **Check legends, titles, ticks, axis labels, and any other text in figures.** Make sure they are the appropriate size, close to the caption size. The text can be slightly larger than the caption, but must never be much smaller. The most common mistake is text that is way too small. Always check in the compiled PDF at 100% zoom.

These two points are the most frequently repeated feedback. Get these right and most problems go away.

## Content

- Show concrete examples (dataset samples, environment screenshots, model outputs, etc.) so readers can see what your data and results actually look like. Especially important for data-centric work.

> **Fig. 1** — Colored background blocks instead of dividing lines for data samples. Color palette reference. From [WorldBench](https://arxiv.org/abs/2606.06538).
>
> <img src="examples/colorbox_example.png" width="700">

- If your work involves vision generation, you must show generation samples, not just numerical tables and plots.
- Consider including pseudocode to describe the core algorithm. This greatly helps clarity. You can even use real code (e.g., PyTorch) when the method is simple; you can almost always use pseudocode to make the method more clear.

> **Fig. 2** — A few lines of PyTorch code explain the entire algorithm. From [Wanda](https://arxiv.org/abs/2306.11695).
>
> <img src="examples/wanda_algo.png" width="350">


## Diagrams

- **Express your core idea in one simple figure.** Do not draw overly complex pipeline diagrams (multiple rows, multiple columns, every component annotated with colors). Simpler is better.
- Use side-by-side comparison (old method vs. yours) to make the difference immediately clear.

> **Fig. 3** — One simple figure captures the entire core mechanism. From [MoCo](https://arxiv.org/abs/1911.05722).
>
> <img src="examples/moco_fig1.png" width="300">

> **Fig. 4** — Left-right comparison with concrete numbers, instantly understandable. From [Wanda](https://arxiv.org/abs/2306.11695).
>
> <img src="examples/wanda_fig1.png" width="700">

- Text and borders should default to pure black. Gray can be used for secondary elements (when pure black is already the primary color), but do not make gray the darkest color in the figure: it looks like a webpage, not an academic paper. This applies to arrows too: use pure black arrows, not gray. Gray borders and arrows give the figure a webpage aesthetic rather than an academic paper aesthetic.
- Do not bold text in diagrams/flowcharts. Bolding does not improve readability. At most, bold a few specific words for emphasis. Never bold an entire category of text.
- Figures should not be too sparse or too crowded internally. Keep arrows short: they should roughly fill the gap between boxes. Avoid situations where two boxes are far apart with only a tiny arrow in between.
- Text inside boxes should fit the box size. Do not leave large gaps on all four sides; at least top/bottom or left/right should be close to the box edges.
- Add thin black borders to boxes/rectangles in diagrams. This makes them look more polished.
- Use thin, pure black, borderless, sharp arrows in diagrams (the default thin arrow in PowerPoint/Keynote works well).
- Replace unnecessary dividing lines with colored background blocks (see Fig. 1).
- Consider a dark background + white text style for boxes.

> **Fig. 5** — Thin arrows + thin black borders + dark bg with white text + text fitting the box. From [DyT](https://arxiv.org/abs/2503.10622).
>
> <img src="examples/dyt_diagram.png" width="500">

- Large boxes (e.g., colored prompt blocks) must close on all four sides, even when split across pages. Each fragment should still look complete.


## Plots (matplotlib)

- Consider using matplotlib for plots.
- Y-axis tick values must be round numbers. Do not let matplotlib auto-generate tick values from the data range. Values like 30.3, 71.1, 96.9 are hard to read. Manually set ticks to clean values (e.g., 30, 50, 70, or 7.5, 8.0, 8.5).
- Line plots and scatter plots should be slightly wider than tall, a landscape rectangle. Avoid squares, and especially avoid portrait orientation (taller than wide).
- Iterate on color choices. Do not pick colors casually. Some recommended colors: #483e8c, #1b76d2, #dc8969. Also refer to DyT and MoCo papers for color schemes, and the colored blocks in Fig. 1 (lighten as needed).
- Consider adding faint dashed grid lines as background in line plots for better structure and easier value reading.
- We recommend sharp rectangles for bars in bar charts (no rounded corners).
- Heatmap colors are hard to get right. Avoid red-green color schemes, which are hard to tell apart for color-blind readers; consider blue-orange instead.
- Consider using this [template](https://colab.research.google.com/drive/1qNRjVUKKWr_9oKR1StkBW4ojTWewuq2W?usp=sharing) for your plots. Pay attention to the way it uses ticks, font sizes, grids, legends, etc. You can change things based on your needs and preferences.

> **Fig. 6** — A plot made with the template: landscape shape, round tick values, faint dashed grid, and large, readable text. From [Wanda](https://arxiv.org/abs/2306.11695).
>
> <img src="examples/plot_template.png" width="350">


## Tables

- **Remove all vertical lines in tables.** In most cases, the table looks nicer without them. See how Kaiming He's papers never have vertical lines in tables.
- Leave enough space between rows. Do not squeeze them.
- Give numeric columns the same width, and center each header above its numbers.
- Bold only the best result in each column, not whole rows or headers.

> **Fig. 7** — Everything wrong vs. everything right. The left table breaks the rules above (and the caption and number rules); the right table follows them. Source: [bad](examples/bad_table.tex), [good](examples/good_table.tex).
>
> <table><tr>
> <td><img src="examples/bad_table.png" width="420"></td>
> <td><img src="examples/good_table.png" width="360"></td>
> </tr></table>

<details>
<summary>LaTeX code for the good table</summary>

```latex
% Uses the x column type, \tablestyle, and \shline (below)
\begin{table}[t]
{\tablestyle{4pt}{1.1}
\begin{tabular}{lx{54}x{54}x{54}}
method & top-1 acc. (\%) & params (M) & FLOPs (G) \\
\shline
ResNet-50 & 76.1 & 25.6 & 4.1 \\
ViT-B & 81.8 & 86.6 & 17.6 \\
ours & \textbf{83.1} & 28.4 & 4.5 \\
\shline
\end{tabular}}
\caption{Comparison with previous methods on ImageNet.}
\end{table}
```

</details>

- For clean spacing, consider these commands from [MAE](https://arxiv.org/abs/2111.06377). The `x` column type gives a fixed-width centered column, e.g., `x{40}`; `\tablestyle{4pt}{1.05}` sets column padding and row spacing (and centers the table in a small font); `\shline` draws a thicker horizontal line, e.g., under the header.

```latex
% Fixed-width centered column, e.g., x{40}
\usepackage{array}
\newcolumntype{x}[1]{>{\centering\arraybackslash}p{#1pt}}

% Thicker horizontal line, e.g., under the header
\newlength\savewidth
\newcommand\shline{\noalign{\global\savewidth\arrayrulewidth
  \global\arrayrulewidth 1pt}\hline\noalign{\global\arrayrulewidth\savewidth}}

% Column padding and row spacing, e.g., \tablestyle{4pt}{1.05}
\newcommand{\tablestyle}[2]{\setlength{\tabcolsep}{#1}%
  \renewcommand{\arraystretch}{#2}\centering\footnotesize}
```

## Captions

- **Important figures and tables should have detailed captions.** Do not write a one-line or half-line caption for your core results.
- Captions should be visually distinct from body text at a glance. Use `\captionsetup{font=footnotesize}` (or at least `font=small`), as long as it does not violate the venue's formatting policy, so that captions are clearly one or two sizes smaller than body text. When scanning a page, a reader should instantly tell which text is a caption and which is body. If they look the same size, the page feels cluttered and the structure is unclear.
- Captions go below figures and tables, which usually looks better. Follow the venue's instructions if they require otherwise.
- Pay attention to the spacing between figure and caption, and between caption and body text. This spacing is often too large or too small, so adjust it manually. Once you are aware of this, you will get it right.


## Layout

- Important figures should take the full width. Do not squeeze a key figure alongside unrelated plots to save space. One row should convey one concept. If you only have one important figure, make a related companion figure to fill the row rather than pairing it with an unrelated ablation.
- **Figures should be within half a page of where they are first referenced.** Early figures (Figure 1/2) can be placed ahead for framing, but from the experiments section onward, keep figures close to their references.
- All figures and tables must be referenced at least once in the text.
- Less important figures (ablation, side analysis) can share a row (two per row).
- If you cannot fill a row, use `wrapfigure` to embed the figure alongside text. Do not force it.
- Side-by-side figures: the gap between them should be centered on the page (or close to it). Do not let y-axis labels/ticks push everything to the right. Shrink the figures or leave whitespace on the right to maintain visual symmetry. If there is an overall caption, it should also be centered on the page.
- Vertically align side-by-side subfigures: the overall visual center of gravity (including titles and labels) should appear level. Design subfigures with consistent structure (both have titles on top, or neither does). If captions are separate ((a) and (b)), their first lines must align, and the number of caption lines should be similar.


## Variety & Rhythm

- Use a variety of figure types: line plots, bar charts, heatmaps, diagrams, etc. Do not use the same type throughout. Table sizes should also vary. Even colorful tables get tiring page after page, so mix in image-heavy figures, qualitative samples, and diagrams. But do not force variety for its own sake; keep it natural.
- Interleave figures and tables throughout the paper. Do not cluster all figures on one page and all tables on another, or put one big figure at the front and then nothing but tables and plots for the rest. The layout should have rhythm and visual appeal.
- Try to avoid two consecutive pages without any figure or table. Even one page without a figure/table should be rare.
- See [Cambrian-1](https://arxiv.org/abs/2406.16860) for a good example of figure/table arrangement.

## Tools & Export

- **Always export plots and diagrams as PDF** (vector graphics). Never use PNG/JPG for them. PDF stays sharp when zooming in and text remains selectable. Photos and generated samples are raster images anyway; JPG or PNG is fine for them.
- Crop all white space around figures, so paper space is not wasted. Ensure figures utilize all the available width to the left and right (unless you intentionally leave space). In matplotlib, use `plt.savefig(..., bbox_inches='tight')`. For PDF figures from HTML, use `pdfcrop` (part of TeX Live) to automatically trim all white borders.
- If you make figures with HTML, the PDF must be vector, not raster. A common mistake: rendering HTML to PNG then converting PNG to PDF, which produces a raster PDF that looks blurry when zoomed in. Instead, use Chrome's print-to-PDF to generate a true vector PDF.
- Flowcharts and diagrams: for diagrams that can be expressed programmatically (pipelines, flowcharts, architecture overviews), consider using a coding agent (e.g., Claude Code, Codex) with HTML/CSS or Python instead of manual tools like PowerPoint/Keynote. Code-based figures are easier to iterate, share, and collaboratively modify: anyone can tweak sizes, colors, and layout without needing the original software. Store the source HTML/Python alongside the PDF in the repo. Fall back to PowerPoint/Keynote for diagrams that require heavy manual arrangement. Do not use Google Slides; the output quality is generally poor.
- When making diagrams with HTML, avoid the typical AI-generated HTML aesthetic: no bold text, no ALL-CAPS phrases, no gray dividing lines, no gray text. Default to black text and normal capitalization. Maintain an academic paper look.
- When designing with HTML, propose multiple layout options side-by-side before committing. It is much faster to compare 3–4 parallel designs in one HTML page than to iterate on a single design one tweak at a time. This applies to layout, color schemes, and element positioning.
- Do not over-rely on text-to-image AI models to directly generate images. In many cases, you will find it harder to get it right by prompting than by editing directly.
- Sync Overleaf with Dropbox so that figures you generate locally are automatically synced to Overleaf, with no need to manually drag and upload each time. This saves a lot of time. Setup: [Overleaf-Dropbox sync](https://www.overleaf.com/learn/how-to/Dropbox_Synchronization).
