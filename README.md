
# NDgraph v0.61
**Real and complex-plane graphing for the TI-Nspire CX II CAS.**  
Free and open source · MIT licensed · Made by Carlos (2026)

> **Latest release: v0.61.** Both a compiled `.tns` ZIP and a source ZIP are available. Most users should download the compiled version and transfer the included `.tns` file; no compiling is required. The source ZIP is available for developers or anyone who wants to build or modify NDgraph. Calculator compatibility may vary; the v0.61 build has been verified on hardware.

## What's new in v0.61

- Plot Cartesian points with `point(x,y)`.
- Search intersections between graph slots with `inter(a,b)` and numbered requests such as `3inter(1,2)`.
- Use `ainter()` for all detected intersections and `winter()` for visible-window intersections.
- Combine numbered and visible-window searches, for example `3winter(1,2)`.
- Search explicit, implicit, parametric, and complex-plane graphs. Press **Tab** to display intersection results.

Intersection searches are numerical and may miss solutions; infinite intersections cannot always be detected.

## What can NDgraph do?

| Real mode | Imaginary (complex-plane) mode |
| --- | --- |
| `y=x` | `z^4=1` |
| `y=sin(x)` | `z=t*(1+i)` |
| `x=2` | `re(z)=im(z)` |
| `x^2+y^2=4` | `abs(z)=1` |

Both modes offer **six colored graph slots**, trace, auto-fit, a function-status light, basic math functions, and more.

Press the calculator's **Catalog (open-book)** key to switch between the graph and the full-screen equation list. Press **H** for the full-screen help menu.

## Install on Windows

### Option 1: Install a compiled release (recommended)

1. Go to the [NDgraph Releases page](https://github.com/hello758934/NDgraph/releases).
2. Download a compiled ZIP. The latest version is [v0.61 (recommended)](https://github.com/user-attachments/files/35184116/NDgraphV0.61.zip). Older versions are also available: [v0.1 (Complex)](https://github.com/user-attachments/files/35046338/Complex.zip), [v0.2](https://github.com/user-attachments/files/35046339/NDgraphV0.2.zip), [v0.31](https://github.com/user-attachments/files/35046341/NDgraphV0.31.zip), or [v0.41](https://github.com/user-attachments/files/35046496/NDgraphV0.41.zip).
3. Extract the ZIP on your computer and locate the included `.tns` file.
4. Connect your TI-Nspire CX II CAS using USB.
5. Open [TI-Nspire CX II Connect](https://nspireconnect.ti.com/).
6. Transfer the extracted `.tns` file to your calculator.
7. Open NDgraph with a compatible version of Ndless installed.

**No compiler or TNS Tool required!** The compiled ZIP already contains the calculator app.

**Note:** v0.61 includes both the compiled app and the source code. The source ZIP is optional unless you want to compile or modify the project yourself.


## Method 2: Build v0.61 from Source (Optional)

> **Note:** This method is optional. The compiled v0.61 ZIP in Method 1 is ready to transfer to your calculator. Use this method only if you want to build NDgraph from source or modify the project.
>
> **Source ZIP:** Use the separate v0.61 source ZIP linked below. The repository's `Code → Download ZIP` archive is an older source snapshot and is not the v0.61 source package.


### 1. What you'll need

- A **TI-Nspire CX II CAS** with compatible [Ndless](https://github.com/ndless-nspire/Ndless) already installed.
- A **Windows PC** and USB data cable.
- [TNS Tool Portable](https://github.com/acewalt/tns-tool-wasm/releases) — a free Windows program that builds a calculator app from NDgraph's source code.
- [TI-Nspire CX II Connect](https://nspireconnect.ti.com/) — to transfer the finished app.

**Important:** Download **TNS Tool Portable for Windows x64**, NOT “Ndless Web Compiler.”

**How it works:**

`NDgraph source ZIP` → `TNS Tool Portable` → `NDgraph.tns` → `TI-Nspire calculator`

### 2. Download the source

1. Open the [v0.61 release](https://github.com/hello758934/NDgraph/releases/tag/Release_6.1).
2. Download the [v0.61 source ZIP](https://github.com/user-attachments/files/35184126/NDgraph_v0.61_Windows_Build.zip).
3. Save and extract the ZIP on your computer. Do not transfer the source ZIP directly to your calculator.

If TNS Tool cannot import the source ZIP, create a new ZIP containing the files inside the extracted `NDgraph-*` folder (not the folder itself).

The `.tnsproject.json` file must be at the top level of the ZIP.

### 3. Compile NDgraph

1. Download and extract [TNS Tool Portable for Windows x64](https://github.com/acewalt/tns-tool-wasm/releases).
2. Run `TNS Tool Portable.exe`.
3. Open **Syntax Doctor** in the sidebar.
4. Click the green **+ File** button inside Syntax Doctor.
5. Select **Open Ndless Project**.
6. Choose the NDgraph source ZIP.
7. Click **Build TNS**.
8. If compilation succeeds, save the resulting `NDgraph.tns`.

**Note:** The File menu at the very top of the application may contain only **Exit**. That's not the project importer.

### 4. Transfer NDgraph to your calculator

1. Back up your calculator files.
2. Make sure Ndless is compatible with your calculator's OS.
3. Connect your calculator to your PC using USB.
4. Open [TI-Nspire CX II Connect](https://nspireconnect.ti.com/).
5. Select **File Transfer → To Calculator**.
6. Transfer the compiled `NDgraph.tns`.
7. Open the file on your calculator.

Try these equations:

**Real mode:** `y=x`

**Imaginary mode:** `z^4=1`

Press **Esc** to exit.

And you're done!

## Quick controls

| Key | Action |
| --- | --- |
| **Catalog (book)** | Switch between Graph and Functions |
| **Tab** | Display intersection results (v0.61) |
| **Enter** | Edit or confirm a graph |
| **H** | Open / close Help |
| **T** | Trace a graph |
| **F** | Auto-fit |
| **R** | Equation history |
| **S** | Settings |
| **Esc** | Back / Exit |

The bottom strip displays the event log, with only `H Help` shown as a shortcut.

See [USAGE.md](USAGE.md) for more controls, examples, and limitations.

## Troubleshooting

| Problem | Solution |
| --- | --- |
| Downloaded Ndless Web Compiler | Download TNS Tool Portable instead. |
| File menu only shows Exit | Use Syntax Doctor → green + File. |
| ZIP file is rejected | Choose Open Ndless Project instead of the regular file picker. |
| Compilation fails | Save the error log and [report the issue](https://github.com/hello758934/NDgraph/issues). |
| Only have a ZIP | The compiled v0.61 ZIP contains a `.tns` file you can transfer directly. The separate source ZIP must be compiled before transferring it. |

## About this project

**License:** [MIT License](LICENSE)

**Status:** Experimental. The latest release (v0.61) includes both a compiled `.tns` ZIP and a separate source ZIP. The compiled build has been verified on hardware, but compatibility on every calculator OS/setup has not been independently verified. Older compiled downloads for v0.1, v0.2, v0.31, and v0.41 remain available. Important: the repository's current `main` branch and `Release_6.1` tag still contain an older source snapshot (including v0.31 interface labels); use the linked v0.61 source ZIP when building the latest release. Some graphing and function-detection results are numerical approximations.

**Third-party software:** See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for Ndless and nSDL licensing information.

**Contributing:** Bug reports and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md).

**Credits:** Made by Carlos (2026), with AI-assisted development.

Not affiliated with Texas Instruments.
