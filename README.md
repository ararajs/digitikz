# DigiTikZ

Draw digital block diagrams in your browser and get clean TikZ you can drop straight into LaTeX.

> **Note:** It's 100% AI made, and it's for my own use case.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/editor-dark.png">
  <img alt="The DigiTikZ editor with a small two-domain SoC" src="docs/editor-light.png">
</picture>

You can drag parts around on the canvas or just type the diagram on the right, whichever is quicker at the time. The two stay in sync, and the TikZ underneath updates as you go.

## What comes out

This is the TikZ the editor exported for the diagram above, compiled with LaTeX. It's a small SoC with two power domains. A battery pad feeds a DC/DC converter for the CPU and SRAM, and an LDO for the always-on peripherals. The clock comes from a PLL with a bypass mux, reset goes through a synchronizer, and the address crosses into the always-on side through a level shifter. The source is [examples/soc_power_domains.dtz](examples/soc_power_domains.dtz), and the same figure works on a light or a dark page.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/output-dark.svg">
  <img alt="The exported TikZ, compiled" src="docs/output-light.svg">
</picture>

Bigger designs don't take much more typing. Here's a 4-bit mux and register slice with a shared select line and clock:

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

<img alt="4-bit mux and register slice" src="docs/bit-slice.svg" width="420">

Wires get a small arrow at the input they drive, worked out from the ports. In-out connections like pads don't get one.

A bus can split into single wires, and single wires can join into a bus. They only get bit numbers if you add them:

```
wire CPU.data -> FF0.d, FF1.d [bus=8, split]
wire FF0.q, FF1.q -> CPU.status [bus=2]
wire CPU.data -> FF0.d<0>, FF1.d<1>, U2.nib<7:4> [bus=8]
```

There are also a few basic components (resistor, capacitor, inductor, diode, NMOS and PMOS) for things like a supply filter. Lines can be made thicker, one wire at a time or for the whole diagram, and with **Jumpers** switched on, a wire hops over any other wire it crosses. Every part can be resized from its corner, from a resistor to a flop. This one is [examples/power_filter.dtz](examples/power_filter.dtz):

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/components-dark.svg">
  <img alt="An LDO with an LC filter, and a CMOS inverter feeding a mux" src="docs/components-light.svg" width="620">
</picture>

To move or resize several things together, drag a box around them on the canvas.

You can keep several diagrams open as tabs along the bottom, each with its own name. Save or export just the one you're on, or all of them at once: every tab goes into a single `.dtz` file, the SVGs come in a zip, and the LaTeX file gets one page per tab.

The text is set in Latin Modern, LaTeX's own font. If you'd rather have something else, the **Font** list also has a sans and a mono version, and free lookalikes of Times, Helvetica and Palatino. The canvas, the SVG and the compiled TikZ all use the one you pick.

## Getting started

Open `digitikz.html` in any browser. There's nothing to install, and your diagrams never leave your computer.

When it looks right, copy the Picture tab into your document and save the digitikz.sty tab next to your `.tex` file, then add `\usepackage{digitikz}`. If you just want a figure on its own, the Standalone tab compiles as it is.

Everything else, like port ranges, arrays, colours, rotating parts and dark mode, is under Syntax & shortcuts in the editor.

## Testing

The editor has a built-in stress test for very large blocks and buses. Add `#stress` to the end of the page address to run it. The `tikz_test` folder has LaTeX files that should all compile with `pdflatex`.

## License

[MIT](LICENSE). Copyright (c) 2026 Aravind Raj Swaminathan (ararajs).

The Latin Modern and TeX Gyre fonts embedded in `digitikz.html` are from the GUST e-foundry and stay under the GUST Font License.
