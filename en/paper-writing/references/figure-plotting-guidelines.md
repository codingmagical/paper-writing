# Method diagrams and experimental figures

Use this guide when planning, drawing and checking research figures during writing, revision and case analysis.

## 1. Choose tools and assign roles

Check the latest manuscript and the author's current sources. Number figures by first mention. For local changes preserve the style and untouched elements. On a full redraw, reconcile model structure, flow and data with the current research. Preserve useful information through layout and template changes.

1. For experimental plots use actual result files and invoke `$sci-figure` through `$sci-paper-draw` or directly if the latter is missing. Retain data provenance. Save under `paper/Figures` or numbered directories such as `Fig1/` and `Fig2/` for a complete delivery.
2. Identify the question each diagram answers. Use `paperdraw` to draw or redraw all method diagrams, including architectures. Honor explicit instructions on tools, originals and formats. Edit the latest source for local corrections. For new designs, weigh composition, relationships and editability separately. Check the overview, module inputs and outputs, arrows and symbols. Derive the content from the method even when a reference guides the style. Refine an author's chosen design directly.
3. Extract primary and secondary colors from a specified reference or palette and reuse them. Otherwise use a restrained, distinctive, color-vision-friendly palette appropriate to the venue. Avoid conflicting palettes.

### Method diagrams, quantitative panels and format conversion

| Purpose | Tool and output | Essential check |
| --- | --- | --- |
| Connect an engineering problem, approach and contribution in a concept overview with several visual alternatives | Use `paperdraw` for candidates, author selection, refinement and proofreading. Retain source, vector PDF and high-resolution PNG. | Align with the contribution. Distinguish candidate, selected and explicitly accepted states. |
| Explain an algorithm, network, training versus deployment, or directly editable modules and connectors | Derive the outline from the methods and equations. Use `paperdraw` to draw and proofread it. Verify editable PPTX, SVG and PNG separately under item 7 below. | Check tensors, branches, fusion, training states and information flow. Explain the mechanism beyond module names. |
| Explain network physics, metering boundaries, dispatch feedback or agent interaction | Use `paperdraw` for details, topology and sequence. Build actual networks from topology and equipment records. | Distinguish gas flow, observations, commands and messages. Separate illustrative from actual connections. |
| Present statistical paths, structural equations or causal hypotheses | Use `paperdraw` for conceptual structures and assumptions. Invoke `$sci-figure` for paths or directed acyclic graphs showing statistical estimates. Take coefficients from verified results. | Distinguish assumed links, estimates and causal evidence. Indicate direction and uncertainty. |
| Faithfully recover editable objects from a screenshot or scan | Use `img2pptx` if no suitable source exists. If the method structure changes and only the style is retained, redraw it with `paperdraw`. | Compare render against source. Check text, connectors, grouping and editability. |
| Combine diagnosis workflow and error curves | Draw the workflow with `paperdraw`. Plot the curves from records with `$sci-figure` and assemble numbered panels. | Retain code and data for quantitative panels. Never estimate or generate numbers from illustrations. |

For `paperdraw`, read its `SKILL.md`, check runtime readiness and the paper's existing sharing authorization. Consult `INSTALL.md` for missing configuration. Never send manuscript or data externally without authorization. Do not automatically install software, edit the manuscript or submit the paper. If the tool, permission or author selection is pending, record the affected figure numbers and open tasks outside the manuscript and continue independent sections. Never switch method drawing tools without authorization or present one draft as multiple alternatives.

## 2. Seven requirements for case and experimental figures

1. **Choose the chart scientifically.** Match dimensions, comparisons and physical meaning to lines, error bands, confidence intervals, box or violin plots, heat maps, radar charts, grouped bars or other suitable forms. Prefer wide layouts for long time series, loss of accuracy, growing errors, forecasts against observations and probability intervals.
2. **Frame and ticks.** Respect journal and author requirements. When continuing the original house style, pass a 1 pt full frame and inward ticks to the plotting workflow. Otherwise use `sci-figure` defaults.
3. **Center the data.** Set `xlim`, `ylim` and aspect ratio to keep curves, points, bands or bars compact without large unused areas.
4. **Avoid legend overlap.** Include a clear legend unless a single curve is obvious from the vertical label. Prefer the upper interior or above the frame. Check legend boundaries against curves, bands, labels, panel letters and frames.
5. **Avoid sparse plots.** Do not make scatter plots with only a few points, three-point lines or nearly empty displays. Combine scalar comparisons with distributions, metric panels or sensitivity trends where informative. Otherwise use a three-rule table.
6. **Align panels symmetrically.** Use balanced grids such as 1 × 2, 2 × 2 or 2 × 3, with consistent widths, heights, frame weights, fonts, ticks and panel labels.
7. **Provide high-resolution and editable files.** Export data figures as PNG at publication resolution (typically 300–600 DPI or higher as needed) and editable vector SVG. Deliver editable PPTX for method figures and any figure needing Office refinement. Prefer a native source with matching SVG and PNG exports. Retain the proofread PDF and source from `paperdraw`. Only when no usable editable master exists, reconstruct from the selected high-resolution PNG with `img2pptx` and check the SVG. Verify that text, modules and connectors can be edited separately and that the render matches the approved version. A full-slide screenshot cannot satisfy this requirement.

## 3. Matplotlib and visual checks

Open each render. Apply axis, tick and legend checks to relevant data panels. Check method diagrams against section 4.

- [ ] Frame and tick direction match the selected specification.
- [ ] Data centered with little wasted space.
- [ ] Upper legends clear of curves, bars and annotations.
- [ ] No sparse scatter or three-point filler.
- [ ] Symmetric panels, balanced margins, uniform labels and no clipping.
- [ ] PNG and SVG archived by number under the agreed path, with PPTX for methods.
- [ ] Consistent colors, symbols and units across figures, captions and text.

## 4. Connect diagrams to the argument

- **Overview.** Let readers trace inputs, quantities exchanged between modules, distinctive operations and final outputs. Match names and order to the overview and subsections. Mark genuine branches and feedback. Keep evaluation procedures, datasets and run-specific values outside the general architecture.
- **Details.** For difficult expressions or relationships, explain one specific transformation with clear lines, useful sketches and necessary equations. Avoid redundant boxes where prose suffices. Keep text and lines legible without cartoon styling or ornamental icons.
- **Reading order.** Introduce the figure naturally near its first mention. Identify the relationship to inspect and why it matters. Use formal names or defined short forms. Align labels, order and units across legends, axes, headers and prose.
- **Final size.** Unless otherwise specified, use SimSun for Chinese and Times New Roman for English and numerals. Inspect actual column width, font size, scripts, line styles, overlap and cropping. Open the PPTX and test individual text, arrows and shapes. Keep matching source data, scripts or editable files by figure number. Confirm that embedded and exported figures match.
