<div align="center">

<img src="docs/logo.svg" width="84" alt="">

# DigiTikZ

**Type it or drag it. Get a digital block diagram, and clean TikZ for your paper.**

### [▶ Open the editor](https://ararajs.github.io/digitikz/)

Runs in your browser, with nothing to install and no account

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/hero-dark.svg">
  <img alt="Twelve lines of source being typed, and a register with an enable drawing itself next to them" src="docs/hero-light.svg">
</picture>

</div>

> **Note:** It's 100% AI made, and it's for my own use case.

Those twelve lines are the whole diagram. DigiTikZ knows what a flop, a mux or a synchronizer looks like, routes the wires around the parts, and puts the arrows and junction dots where they belong. If you'd rather not type, drag the parts onto the canvas and the text writes itself.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/editor-dark.png">
  <img alt="The DigiTikZ editor with a small two-domain SoC open and three more diagrams in tabs" src="docs/editor-light.png">
</picture>

## Straight into LaTeX

Here's that same SoC after LaTeX compiled the exported TikZ. It has two power domains, a PLL with a bypass mux, a reset synchronizer and a level shifter, all from [one short file](examples/soc_power_domains.dtz).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/output-dark.svg">
  <img alt="The exported TikZ, compiled with LaTeX" src="docs/output-light.svg">
</picture>

## Draw one bit, get them all

Arrays keep the typing short. This whole 4-bit mux and register slice is thirteen lines, and a wider one takes no more than that.

<table>
<tr>
<td>

```
array in   A x4 at (-1,3.5) "a{i}" [pitch=3]
array in   B x4 at (-1,2.5) "b{i}" [pitch=3]
array mux2 M x4 at (2,3) [pitch=3]
array dff  R x4 at (5,2.5) "q_reg"
array out  Q x4 at (7,3) "q{i}" [pitch=3]
in sel at (-1,-10)
in clk at (3,-11)

wire A[*] -> M[*].in0
wire B[*] -> M[*].in1
wire sel -> M[*].sel
wire M[*].y -> R[*].d
wire clk -> R[*].clk
wire R[*].q -> Q[*]
```

</td>
<td>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/bit-slice-dark.svg">
  <img alt="A 4-bit mux and register slice" src="docs/bit-slice-light.svg" width="330">
</picture>
</td>
</tr>
</table>

Buses split into single wires and join back up in one line too, with bit numbers only if you ask for them:

```
wire CPU.data -> FF0.d, FF1.d [bus=8, split]
wire FF0.q, FF1.q -> CPU.status [bus=2]
wire CPU.data -> FF0.d<0>, FF1.d<1>, U2.nib<7:4> [bus=8]
```

## A little analog, when you need it

There are resistors, capacitors, inductors, diodes and MOSFETs for the bits around the logic. This is [an interrupt pad](examples/irq_pad.dtz) with its clamp diodes:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/irq-pad-dark.svg">
  <img alt="An interrupt pad with two clamp diodes, a series resistor, a buffer and a synchronizer" src="docs/irq-pad-light.svg" width="640">
</picture>

And this is [a supply filter and an inverter](examples/power_filter.dtz), with thicker supply lines and a wire that hops over the one it crosses:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/components-dark.svg">
  <img alt="An LDO with an LC filter, and a CMOS inverter feeding a mux" src="docs/components-light.svg" width="640">
</picture>

## Pick your font

The default is Latin Modern, LaTeX's own font. There are five more, including free lookalikes of Times, Helvetica and Palatino, and the canvas, the SVG and the compiled TikZ all use the one you pick.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/fonts-dark.svg">
  <img alt="The same block in all six fonts" src="docs/fonts-light.svg" width="640">
</picture>

## Getting started

[Open the editor](https://ararajs.github.io/digitikz/), or download `digitikz.html` and open that. The whole thing is one file, it works offline, and your diagrams never leave your computer.

When the diagram looks right, copy the **Picture** tab into your document, save the **digitikz.sty** tab next to your `.tex` file and add `\usepackage{digitikz}`. If you just want a figure on its own, the **Standalone** tab compiles as it is, and **Export SVG** gives you a picture for anywhere else, light or dark.

You can keep several diagrams open in tabs and save or export one of them or all of them. Everything else, like regions, colours, line thickness and shortcuts, is under **Syntax & shortcuts** in the editor.

## Testing

The editor has a built-in stress test for very large blocks and buses. Add `#stress` to the end of the page address to run it. The `tikz_test` folder has LaTeX files that should all compile with `pdflatex`.

## License

[MIT](LICENSE). Copyright (c) 2026 Aravind Raj Swaminathan (ararajs).

The Latin Modern and TeX Gyre fonts embedded in `digitikz.html` are from the GUST e-foundry and stay under the GUST Font License.
