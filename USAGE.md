# NDgraph v0.61 — Graph Explorer

**Target:** TI-Nspire CX II CAS with Ndless. NDgraph is a native Ndless application, not an ordinary TI-Nspire Lua document.

**Latest release:** v0.61 — The Intersection Update. The release includes both a compiled `.tns` ZIP and a separate source ZIP. The compiled build is reported as verified on hardware.

## Download and install

### Compiled version (recommended)

1. Download the [compiled v0.61 ZIP](https://github.com/user-attachments/files/35184116/NDgraphV0.61.zip).
2. Extract the ZIP on your computer and locate the included `.tns` file.
3. Make sure your TI-Nspire CX II CAS has a compatible version of [Ndless](https://github.com/ndless-nspire/Ndless) installed.
4. Connect the calculator to your computer with a USB cable.
5. Open [TI-Nspire CX II Connect](https://nspireconnect.ti.com/).
6. Transfer the extracted `.tns` file to the calculator.
7. Open NDgraph on the calculator.

**You do not need TNS Tool Portable to install the compiled ZIP.** The ZIP already contains the calculator app.

### Build from source (optional)

Use this method only if you want to compile or modify NDgraph yourself.

1. Download the [v0.61 source ZIP](https://github.com/user-attachments/files/35184126/NDgraph_v0.61_Windows_Build.zip).
2. Extract the ZIP on your computer. Do not transfer the source ZIP directly to the calculator.
3. Download and extract [TNS Tool Portable for Windows x64](https://github.com/acewalt/tns-tool-wasm/releases).
4. Run `TNS Tool Portable.exe`.
5. Open **Syntax Doctor** in the sidebar.
6. Click the green **+ File** button inside Syntax Doctor.
7. Select **Open Ndless Project**.
8. Choose the extracted v0.61 source project and click **Build TNS**.
9. If compilation succeeds, save the resulting `NDgraph.tns`.
10. Transfer that compiled `.tns` file to your calculator with TI-Nspire CX II Connect.

**Important:** Download **TNS Tool Portable for Windows x64**, not the separate “Ndless Web Compiler” helper. The File menu at the top of the application may contain only **Exit**; the project importer is under **Syntax Doctor → + File → Open Ndless Project**.

If TNS Tool cannot import the source ZIP, create a new ZIP containing the files inside the extracted project folder rather than the folder itself. The `.tnsproject.json` file must be at the top level of the ZIP.

## What's new in v0.61

- **Cartesian points:** Use `point(x,y)` to plot an ordinary Cartesian point.
- **Intersection search:** `inter(a,b)` searches for intersections between graph slots `a` and `b`.
- **Numbered searches:** Prefix a search with a number, as in `3inter(1,2)`.
- **All detected intersections:** `ainter()` requests all detected intersections.
- **Visible-window intersections:** `winter()` limits the search to the visible window.
- **Combined searches:** A numbered visible-window request can be written as `3winter(1,2)`.
- **More graph types:** Intersection searches support explicit, implicit, parametric, and complex-plane graphs.
- **Intersection results:** Press **Tab** to display intersection results.
- **Coordinate output:** Real and Imaginary modes provide coordinate and complex-number output.

The v0.61 release also builds on NDgraph's calculus, complex arithmetic, and multiple-number-system features. Use the calculator's built-in Help for the full set of mode-specific commands and syntax.

### Intersection limitations

Intersection searches are numerical, so they may miss solutions. Infinite intersections cannot always be detected.

## Interface and controls

- **Catalog / open-book key:** Open the full-screen Functions list from the graph. Press the same key again to return to the graph.
- **H:** Open or close the full-screen Help menu when you are not editing an equation. The Help screen includes controls for the app.
- **Tab:** Display intersection results in v0.61.
- **R:** Open equation history.
- **S:** Open Settings.
- **T:** Trace a selected graph or root.
- **F:** Auto-fit visible graphs.
- **Esc:** Go back or exit, depending on the current screen.

The bottom strip is an **event log**, not a list of keyboard shortcuts. It shows messages such as mode changes, opening the Functions tab, graphing a slot, and parser errors. The persistent shortcut shown there is **H Help**.

### Graphs and slots

NDgraph provides six graph slots. Use the Functions screen to select a slot, enter an expression, and show, hide, recolor, or delete a graph. The exact options shown depend on the current screen; use the built-in Help menu for the current key assignments.

The function-status light indicates whether the selected relation is recognized as a single-valued function. A dark light does not necessarily mean the relation cannot be drawn; vertical lines and implicit curves, for example, can still be graphed.

### Trace and view

For an explicit real graph `y=f(x)`, tracing changes `x) and displays the corresponding `(x,y)` point. Parametric and complex graphs use their parameter for tracing. Polynomial root tracing selects a root and displays its real part, imaginary part, magnitude, and argument.

Auto-fit estimates a common viewport from sampled graph values. Sharp singularities, tiny implicit components, and discontinuities can make the fitted view imperfect.

## Examples

**Cartesian point:**

`point(2,3)`

**Intersection searches:**

- `inter(1,2)` — search between graph slots 1 and 2
- `3inter(1,2)` — numbered search between those slots
- `ainter()` — all detected intersections
- `winter()` — intersections in the visible window
- `3winter(1,2)` — numbered visible-window search

**Real graph examples:**

- `y=x`
- `y=x^2`
- `f(x)=sin(x)`
- `x=2`
- `x^2+y^2=4`
- `x=cos(t);y=sin(t)`

**Imaginary / complex-plane examples:**

- `z^4=1`
- `z^2-2*z+2=0`
- `z=t*(1+i)`
- `z=cos(t)+i*sin(t)`
- `re(z)=im(z)`
- `abs(z)=1`

## Compatibility and release status

- NDgraph requires a TI-Nspire CX II CAS with a compatible Ndless installation.
- The v0.61 release notes state that the compiled `.tns` build was verified on hardware.
- Compatibility and behavior may still vary across calculator OS and Ndless versions.
- Intersection results are numerical approximations and may be incomplete.

## Source-package note

The v0.61 source ZIP linked above is a separate release attachment. The source files currently checked into the repository's `main` branch (and the `Release_6.1` tag) are an older source snapshot: for example, its C interface still has v0.31 labels and its Tab handler still switches modes. Do **not** use the repository's **Code → Download ZIP** archive as the v0.61 source. Use the separate v0.61 source ZIP linked in this document.

## Project files

The repository source tree includes:

- `.tnsproject.json`: TNS Tool Portable project settings
- `ndgraph_ndless.c`: Ndless interface and graph rendering
- `ndgraph_expr.c/.h`: expression parser and graph classification
- `ndgraph_features.c/.h`: graph history and numeric intersection helpers
- `complex_math.c/.h`: polynomial root solver
- `Makefile`: optional official Ndless SDK build
- `test_*.c`: host-side math tests run with `make test`

For bug reports, include the calculator model, OS and Ndless versions, the expression that caused the issue, and the steps needed to reproduce it.
