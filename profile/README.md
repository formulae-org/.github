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

#### Response with a table:

![](https://github.com/formulae-org/.github/blob/main/images/ai.png)

#### Asking the AI ​​model to format its own response:

![](https://github.com/formulae-org/.github/blob/main/images/array_colors.png)

![](https://github.com/formulae-org/.github/blob/main/images/progressive_formatting.png)

#### Diagram with hyperlinks:

The following is just a non-interactive image, very compressed because of its size. Click to enlarge.

![](https://github.com/formulae-org/.github/blob/main/images/elementary_particles.png)

In the Fōrmulæ notebook hyperlinks are real, they open a new tab in your browser with the required web address.

#### Context

A prompt is sent together with the earlier prompts and answers above it, so it can refer to them:

![](https://github.com/formulae-org/.github/blob/main/images/context_text.png)

#### Keycaps:

![](https://github.com/formulae-org/.github/blob/main/images/cut_copy_paste.png)

#### Mathematics

A mathematical proof:

![](https://github.com/formulae-org/.github/blob/main/images/math_induction.png)

Creating a cheatsheet of formulas:

![](https://github.com/formulae-org/.github/blob/main/images/integrals.png)

#### Generation of drawings:

When the requested drawings are simple (consisting of a few, simple graphic primitives), the model chooses to build SVG, which is a image format based in text, so a model able to generate images is **not** required:

![](https://github.com/formulae-org/.github/blob/main/images/yin_yang.png)

Drawings can be anywhere:

![](https://github.com/formulae-org/.github/blob/main/images/polygons.png)

Moiré patterns:

![](https://github.com/formulae-org/.github/blob/main/images/moire.png)

Feynman diagram:

![](https://github.com/formulae-org/.github/blob/main/images/feynman.png)

Divisor lattice:

![](https://github.com/formulae-org/.github/blob/main/images/lattice.png)

Truchet tiles:

![](https://github.com/formulae-org/.github/blob/main/images/truchet.png)

Metro map:

![](https://github.com/formulae-org/.github/blob/main/images/metro_map.png)

Pentagram construction by compass and straightedge

![](https://github.com/formulae-org/.github/blob/main/images/pentagram.png)

Music sheet from a song:

![](https://github.com/formulae-org/.github/blob/main/images/music_sheet.png)

Celestial map:

![](https://github.com/formulae-org/.github/blob/main/images/celestial_map.png)

A typical calculus problem for the first year of university/college:

![](https://github.com/formulae-org/.github/blob/main/images/calculus_cone.png)

The context is not only text: here each prompt changes the drawing produced by the previous answer:

![](https://github.com/formulae-org/.github/blob/main/images/context_drawings.png)

#### Image recognition

The following prompt requires a model able to interpret images:

![](https://github.com/formulae-org/.github/blob/main/images/image_mario.png)

Prompt can mix images with other kind of expressions:

![](https://github.com/formulae-org/.github/blob/main/images/image_spot_differences.png)

#### Image generation:

The following prompt requires a model able to generate images:

![](https://github.com/formulae-org/.github/blob/main/images/image_generation.png)

#### Image edition:

Credit: Twohy, D. (Director). (2004). *The Chronicles of Riddick* [Film]. Universal Pictures.
![](https://github.com/formulae-org/.github/blob/main/images/image_edit.png)

#### Image composition:

![](https://github.com/formulae-org/.github/blob/main/images/image_composition.png)

#### Audio

Fōrmulæ supports audio expressions. They are shown as icons. In the notebook they are actionable in order to be played.

Audio expressions can be anywhere in both the prompt and the answer.

![](https://github.com/formulae-org/.github/blob/main/images/audio_table.png)
