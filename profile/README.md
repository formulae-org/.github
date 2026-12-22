![Fōrmulæ banner](banner.png)

# Fōrmulæ

**One visual workspace for composing, conversing, and computing — where every expression is a tree you build by sight, not text you type.**

🌐 **Try it now at [formulae.org](https://formulae.org)**

Fōrmulæ is a web-based environment built around a single idea: information — a formula, a program, a document, a question for an AI — is a **tree-structured expression**, edited visually and rendered as proper mathematical and scientific notation on an HTML canvas. There is no syntax to learn and nothing to install; it runs entirely in the browser.

The same expression can be used three ways:

- **Compose** — display it. Paragraphs, tables, equations, images, links, colors, lists — a Fōrmulæ document is pretty-printed like a page, so a single file is both a runnable program *and* readable documentation.
- **Converse** — send it to an AI. The expression *is* the prompt; the model replies with another Fōrmulæ expression that renders in place. Because notation is structured, both the question and the answer can carry equations, matrices, tables, code, and inline images.
- **Compute** — evaluate it. Arithmetic, symbolic algebra, logic, lists, strings, control flow… the workspace is a live REPL — except you can return to any earlier question, change it, and recompute.

> Fōrmulæ is the only AI notebook where mathematical and scientific notation is a first-class data type in **both the question and the answer**. Connect OpenAI, Anthropic, or Google — or a private, local model via Ollama.

## Repositories

| Repository | Description |
|---|---|
| [formulae-js](https://github.com/formulae-org/formulae-js) | Core web application — engine, canvas renderer, REPL, AI connections |
| [web-content](https://github.com/formulae-org/web-content) | The live website: articles, showcases, examples and reference (`.formulae` files) |
| `package-*-js` | One repository per package (see list below) |

### Packages

Each package lives in its own repository named `package-{name}-js` and adds the expressions for one field — visualization, editing, and (where applicable) evaluation:

`arithmetic` · `complex` · `symbolic` · `logic` · `relation` · `list` ·
`matrix` · `set` · `programming` · `calculus` · `statistics` · `typesetting` ·
`plot` · `chart` · `color` · `graphic-raster` · `diagramming` · `internet` ·
`time` · `chemistry` · `cryptography` · `data` · `bitwise` · `localization` ·
and more.

The web app loads a base set of packages at startup and can load others on demand.

## Getting started

The easiest way to use Fōrmulæ is at [formulae.org](https://formulae.org) — nothing to install. New here? Start with the [**Tutorial**](https://formulae.org/?script=articles/Tutorial), which walks you through the interface in about 15 minutes. Then open a **showcase** straight from the site (e.g. [`?script=showcases/Arithmetic`](https://formulae.org/?script=showcases/Arithmetic)) to see a package at work, or try the AI **Converse** demo at [`?script=examples/AI converse`](https://formulae.org/?script=examples/AI%20converse).

## Contributing

Contributions are welcome — bug reports, new packages, translations, and content (articles, showcases, examples). Building a package? The [**Developer's guide for packages**](https://formulae.org/?script=collaboration/guides/package_developer/index) walks you through defining, visualizing, editing, and reducing expressions. Please open an issue or pull request in the relevant repository.

For questions or general contact: **contact@formulae.org**

## License

All repositories are released under the
[GNU Affero General Public License v3.0](https://www.gnu.org/licenses/agpl-3.0.html).

## Examples

Each screenshot below comes from a Fōrmulæ notebook in Converse mode. Rows with a **light-blue** background are prompts written by the user; rows with a **gray** background are the AI model's answers. Both are Fōrmulæ expressions: a table in an answer is a real table, a formula is a real formula and a drawing is a real drawing, all rendered by Fōrmulæ rather than pasted in as pictures or Markdown. You can try it at [formulae.org](https://formulae.org).

#### Tables

Ask for a table and the answer is a real table expression, not text arranged to look like one. Writing systems of every kind sit side by side in its cells.

![](https://github.com/formulae-org/.github/blob/main/images/ai.png)

#### Formatting as part of the answer

Formatting belongs to the answer, so the model can use it to carry meaning. Here each color name is written in its own color:

![](https://github.com/formulae-org/.github/blob/main/images/array_colors.png)

…and here the name of each number is printed at a font size equal to the number:

![](https://github.com/formulae-org/.github/blob/main/images/progressive_formatting.png)

#### Keycaps

Fōrmulæ has an expression for keyboard keys, and the model uses it without being asked: the shortcuts in this table are drawn as keycaps, not written as "Ctrl+X".

![](https://github.com/formulae-org/.github/blob/main/images/cut_copy_paste.png)

#### Diagrams with hyperlinks

A tree diagram of the elementary particles in which every label is also a link to its Wikipedia article. In Fōrmulæ the links work: clicking one opens the article in a new browser tab. The screenshot is wide, so GitHub shrinks it; click it to see it at full size.

![](https://github.com/formulae-org/.github/blob/main/images/elementary_particles.png)

#### Mathematics

Mathematical notation is native to Fōrmulæ, so the model answers in real formulas, not LaTeX source or plain-text approximations. A proof by mathematical induction, with the formulas set inside the running text:

![](https://github.com/formulae-org/.github/blob/main/images/math_induction.png)

A cheat sheet of common integrals, laid out as a table of formulas:

![](https://github.com/formulae-org/.github/blob/main/images/integrals.png)

A classic first-year calculus problem: what sector should be cut from a disc to make the cone of largest volume? The answer is a full derivation, with drawings of the disc and the cone where they help:

![](https://github.com/formulae-org/.github/blob/main/images/calculus_cone.png)

#### Drawings

When a drawing is made of simple shapes, the model writes it as SVG, a text-based vector image format, so no image-generation model is needed. A simple symbol:

![](https://github.com/formulae-org/.github/blob/main/images/yin_yang.png)

Drawings can appear anywhere in an answer, for example in the cells of a table:

![](https://github.com/formulae-org/.github/blob/main/images/polygons.png)

A moiré pattern, made of two overlapping sets of concentric circles:

![](https://github.com/formulae-org/.github/blob/main/images/moire.png)

A Feynman diagram for electron–electron scattering:

![](https://github.com/formulae-org/.github/blob/main/images/feynman.png)

The Hasse diagram of the divisors of 60:

![](https://github.com/formulae-org/.github/blob/main/images/lattice.png)

Truchet tiles in a random arrangement, followed by the model's own account of how it built them:

![](https://github.com/formulae-org/.github/blob/main/images/truchet.png)

A transit map for an invented city, with labels placed so that none of them overlap:

![](https://github.com/formulae-org/.github/blob/main/images/metro_map.png)

A pentagram constructed with compass and straightedge: the numbered steps, then the figure with the construction arcs left visible:

![](https://github.com/formulae-org/.github/blob/main/images/pentagram.png)

Sheet music for the opening notes of the Super Mario Bros. theme, with clef, time signature, rests and an accidental, on an aged-paper background:

![](https://github.com/formulae-org/.github/blob/main/images/music_sheet.png)

The night sky over London on 9 December 2026 at 21:00, with the main constellations and planets, followed by notes on where to find each one:

![](https://github.com/formulae-org/.github/blob/main/images/celestial_map.png)

#### Context

Each prompt is sent together with all the prompts and answers above it, so a follow-up such as "How is it pronounced?" needs no restating:

![](https://github.com/formulae-org/.github/blob/main/images/context_text.png)

The context is not only text. Here each prompt changes the drawing produced by the previous answer:

![](https://github.com/formulae-org/.github/blob/main/images/context_drawings.png)

#### Images in the prompt

With a model that can read images, a prompt can include pictures. Here the model names the characters in an image and says what species each one is:

![](https://github.com/formulae-org/.github/blob/main/images/image_mario.png)

Images mix freely with text in the same prompt. Two pictures go in, and the answer lists the differences between them:

![](https://github.com/formulae-org/.github/blob/main/images/image_spot_differences.png)

#### Image generation

> [!CAUTION]
> **Use these capabilities responsibly.** This example and the next two create and alter pictures. The same features can be misused to fabricate news, to show real people saying or doing things they never said or did, or to pass off invented images as genuine. Fōrmulæ adds no content filter of its own: it sends your prompt to the AI provider you have configured, whose terms of use and safeguards apply, and what you create and share is your responsibility. Do not use it to deceive, defame or harass anyone, and say clearly that an image was generated or altered by AI whenever you publish it.
>
> The editing example below places Albert Einstein in a scene from a film. It is a deliberately obvious illustration of the feature, and exactly the kind of image that must never be presented as real.

With a model that can generate images, the answer itself can be an image:

![](https://github.com/formulae-org/.github/blob/main/images/image_generation.png)

#### Image editing

An image can be both the input and the output. This prompt gives a film still and asks the model to replace one actor with Albert Einstein and to remove a person in the background, leaving everything else unchanged:

![](https://github.com/formulae-org/.github/blob/main/images/image_edit.png)

*Source image: Twohy, D. (Director). (2004).* The Chronicles of Riddick *[Film]. Universal Pictures.*

#### Combining images

A prompt can include several images, and the answer can combine them. Here the man in one photo is dressed in the outfit from another:

![](https://github.com/formulae-org/.github/blob/main/images/image_composition.png)

#### Audio

Audio clips are Fōrmulæ expressions too. They appear as icons, can be played from the notebook, and can go anywhere an expression can, including inside a table. Here the model replaces each clip with its transcription:

![](https://github.com/formulae-org/.github/blob/main/images/audio_table.png)
