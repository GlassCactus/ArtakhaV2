<div align="center">

# 🧶 ArtakhaV2 🧶
<sup><i>/arr-TOCK-ah/</i></sup>
### Real-Time Stitch-Level Knit Simulation

<img width="1920" height="1080" alt="Neighbor_Aware_Relaxation" src="https://github.com/user-attachments/assets/1d596fc4-3008-486a-af47-2e1f43b66af5" />

</div>

<div align="left">

**ArtakhaV2** is a real-time stitch-level knit simulation and rendering system. It constructs stitch meshes, relaxes them under knit-mechanics energy models,
and generates procedural yarn geometry by sweeping Catmull-Rom splines into
tubular strands using parallel-transport frames.

Relaxed swatches can be exported as `.smobj` and `.bcc` files for use in
other yarn-level cloth tools.

![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-4.1%20core-5586A4?logo=opengl&logoColor=white)
![GLSL](https://img.shields.io/badge/GLSL-410-5586A4)
![CMake](https://img.shields.io/badge/CMake-3.26%2B-064F8C?logo=cmake&logoColor=white)
![Eigen](https://img.shields.io/badge/Eigen-5.0-8E44AD)
![ImGui](https://img.shields.io/badge/Dear%20ImGui-panel-F26430)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows-lightgrey)

</div>

**Contents** — [Features](#features) · [Gallery](#gallery) · [Dependencies](#dependencies) · [Building](#building) · [Command line](#headless-export--command-line) · [Controls](#controls) · [Relaxation Solvers](#the-relaxation-solvers) · [Variable stitch sizes](#variable-stitch-sizes) · [Export](#export-smobj--bcc) · [Project layout](#project-layout) · [Acknowledgments](#acknowledgments) · [References](#references)

---

## Features

| Feature | Description |
| :--- | :--- |
| **Procedural stitch mesh**<br>![mesh](https://img.shields.io/badge/mesh-27AE60?style=for-the-badge) | Configurable rows/columns, course/wale rest lengths, built on a quad grid with a dual graph for neighbor-aware forces. |
| **Two relaxation solvers**<br>![solver](https://img.shields.io/badge/solver-8E44AD?style=for-the-badge) | Swappable at runtime:<br>• *Original* — Per-vertex Newton step (stretch, shear, wale-bend springs).<br>• *Neighbor-Aware* — Global sparse Newton solve over the dual graph (kernel/boundary springs, shear, bend, slide energies) via `Eigen::ConjugateGradient`. |
| **Procedural yarn geometry**<br>![yarn](https://img.shields.io/badge/yarn-BE0000?style=for-the-badge) | Per-stitch template curves (knit, purl, cast-on, bind-off, left/right selvage) sampled with Catmull-Rom splines and swept into tubes with parallel-transport frames. |
| **Variable stitch sizes**<br>![size](https://img.shields.io/badge/size-16A085?style=for-the-badge) | Per-stitch rest lengths: smooth random jitter, hand-painted sizes, random sizes in k×k patches, and row bands for mixed-gauge sheets (e.g. half / full gauge). See [Variable stitch sizes](#variable-stitch-sizes). |
| **Mesh morphing**<br>![morph](https://img.shields.io/badge/morph-F39C12?style=for-the-badge) | Bends, twists, stretches, shears, or wraps the swatch onto a sphere for garment-shaping previews before relaxation. |
| **One-click export**<br>![i/o](https://img.shields.io/badge/i%2Fo-546E7A?style=for-the-badge) | relax to convergence and write out `.smobj` + `.bcc` for the current swatch. |

## Gallery

<div align="center">


| Sheared | Solved |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/c9c0eebe-151c-4b52-8408-e0debe7028a2" width="480" alt="App screenshot"> | <img src="https://github.com/user-attachments/assets/6988093c-62b1-4767-ad84-9d1658cad503" width="480" alt="App screenshot"> |

<img width="1292" height="827" alt="Denoised" src="https://github.com/user-attachments/assets/2adca42b-b22b-4ff5-9963-50608883127b" />

</div>

## Dependencies

| Library | | Purpose |
| :--- | :---: | :--- |
| [GLFW](https://www.glfw.org/) | ![window](https://img.shields.io/badge/window-1E88E5) | Windowing, input |
| [GLAD](https://glad.dav1d.de/) | ![loader](https://img.shields.io/badge/loader-5586A4) | OpenGL core loader (generated for 3.3, vendored in `external/`) |
| [Dear ImGui](https://github.com/ocornut/imgui) | ![ui](https://img.shields.io/badge/ui-F26430) | Control panel UI |
| [stb_image / stb_image_write](https://github.com/nothings/stb) | ![i/o](https://img.shields.io/badge/i%2Fo-546E7A) | Texture loading, screenshot PNG export |
| [GLM](https://github.com/g-truc/glm) | ![math](https://img.shields.io/badge/math-27AE60) | Math (vectors, matrices, transforms) |
| [Eigen](https://eigen.tuxfamily.org/) 5.0 | ![solve](https://img.shields.io/badge/solve-8E44AD) | Sparse linear solves for the neighbor-aware relaxer |
| [cyCodeBase](https://www.cemyuksel.com/cyCodeBase/) (`cyTriMesh`) | ![mesh](https://img.shields.io/badge/mesh-9E9E9E) | OBJ mesh loading *(unused for now)* |

## Building

Builds on **macOS** and **Windows** from the same `CMakeLists.txt`. Everything is
either vendored in this repo (GLAD, ImGui, GLM, stb) or fetched automatically on
the first configure (GLFW 3.4, Eigen 5.0.0) — there is no per-developer setup, so
a fresh clone builds as-is. The first configure needs an internet connection.

**macOS** (requires CMake 3.26+ and the Xcode command line tools):

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/ArtakhaV2
```

**Windows** (Visual Studio 2022): `File → Open → Folder…` and pick this folder.
VS configures from `CMakeLists.txt` automatically, then `Build → Build All`.
Or from the command line:

```sh
cmake -S . -B build
cmake --build build --config Release
```

Asset paths (`res/`, `output/`, `screenshots/`) are relative to the working directory.
The build copies `res/` next to the executable, so the viewer runs when launched from
either the project root or the build folder; launch from the project root to have
exports and screenshots land in this repo's `output/` and `screenshots/`.

> [!NOTE]
> Targets **OpenGL 4.1 core / GLSL 410** on both platforms — macOS caps out there, so
> it's one shader set and one GLAD loader rather than a per-platform split.

## Headless Export & Command Line

For Windows users, `build.bat` can also be used to configure, build, and launch the Release executable automatically.

```sh
./build.bat
```

Every tuning parameter in the ImGui panel can also be set from the command line, so a
swatch can be configured — or exported — without touching the UI. (The one exception is
hand-painted stitch sizes, which are viewer-only; `--size-rows` covers row bands.)

```sh
./build/ArtakhaV2 --rows 16 --cols 16 --rest-course 0.6    # viewer, preconfigured
./build/ArtakhaV2 --rows 16 --cols 16 --export             # relax, write both files, quit
./build/ArtakhaV2 --rows 24 --cols 24 --size-rows 0-12 2 1.5 --export          # bottom half at a bigger gauge
./build/ArtakhaV2 --rows 24 --cols 24 --rand-size-w 2 --rand-size-h 1.5 --rand-size-patch 6 --seed 5
```

| Flag | | Default |
| :--- | :---: | :--- |
| `--export` | ![action](https://img.shields.io/badge/action-BE0000) | relax to convergence, write both files, exit |
| `--rows` `--cols` | ![mesh](https://img.shields.io/badge/mesh-27AE60) | `8` `8` — a 1-stitch border is added on each side, as in the viewer (`--rows 24` builds 26 rows) |
| `--stitch-width` `--stitch-height` | ![mesh](https://img.shields.io/badge/mesh-27AE60) | `1.0` `1.0` |
| `--rest-course` `--rest-wale` | ![mesh](https://img.shields.io/badge/mesh-27AE60) | `0.75` `0.75` |
| `--solver` | ![solver](https://img.shields.io/badge/solver-8E44AD) | `neighbor`, or `original` for the per-vertex solve |
| `--k-stretch` `--k-shear` `--k-wale` | ![solver](https://img.shields.io/badge/solver-8E44AD) | `5.0` `0.2` `2.0` — original solver |
| `--kernel-spring` `--bound-spring` | ![solver](https://img.shields.io/badge/solver-8E44AD) | `2.0` `1.0` — neighbor-aware |
| `--e-shear` `--e-bend` `--e-slide` | ![solver](https://img.shields.io/badge/solver-8E44AD) | `2.0` `30.0` `5.0` — neighbor-aware |
| `--jitter` `--seed` | ![size](https://img.shields.io/badge/size-16A085) | `0.0` `67` — smooth random rest-length jitter (0–1); `--seed` also drives `--rand-size-*` |
| `--rand-size-w` `--rand-size-h` | ![size](https://img.shields.io/badge/size-16A085) | `1.0` `1.0` (off) — random stitch size from 1× up to this max; width and height move together |
| `--rand-size-patch` | ![size](https://img.shields.io/badge/size-16A085) | `1` — stitches share one random size per k×k block (`1` = every stitch independent) |
| `--size-rows a-b W H`<br>`--size-cols a-b W H` | ![size](https://img.shields.io/badge/size-16A085) | none — rows `a`–`b` (inclusive, `0` = bottom, border rows count) get size `W`×`H` across the full width; `--size-cols` does the same for columns (`0` = left); repeatable |
| `--time-step` `--iters` `--tol` | ![converge](https://img.shields.io/badge/converge-F39C12) | `0.1` `60000` `1e-6` — `--iters` is a ceiling; `--tol` stops it early |
| `--out-smobj` `--out-bcc` | ![i/o](https://img.shields.io/badge/i%2Fo-546E7A) | `output/relaxed_stitch.smobj` `output/relaxed_yarn.bcc` |

`--export` exits `0` when the relaxation converged and `1` when it hit `--iters` first, so
sweeps are just shell loops:

```sh
printf '%s\n' 0.6 0.7 0.8 | xargs -P 8 -I{} \
  ./build/ArtakhaV2 --export --rows 32 --cols 32 --rest-course {} \
    --out-smobj output/rc{}.smobj --out-bcc output/rc{}.bcc
```

> [!NOTE]
> `--export` opens no window and reads nothing from `res/` — the whole relax-and-export
> path is CPU only, so it runs over SSH and parallelises freely.

## Controls

| Input | Action |
| :---: | :--- |
| ![WASD](https://img.shields.io/badge/W%20A%20S%20D-30363D) | Fly camera (move / up / down) |
| ![Scroll](https://img.shields.io/badge/Scroll-1E88E5) ![QE](https://img.shields.io/badge/Q%20E-30363D)| Move forward/back along view direction |
| ![Mouse](https://img.shields.io/badge/Mouse-1E88E5) | Look around | 
| ![Alt](https://img.shields.io/badge/Alt-30363D) | Toggle quad-preview mode + UI cursor mode |
| ![Click + drag](https://img.shields.io/badge/Click%20%2B%20drag-1E88E5) | *(UI cursor mode)* Select stitches, replacing the selection |
| ![R + click + drag](https://img.shields.io/badge/R%20%2B%20click%20%2B%20drag-1E88E5) | *(UI cursor mode)* Add to the selection, or remove if the first stitch was already selected |
| ![Ctrl + mouse drag](https://img.shields.io/badge/Ctrl%20%2B%20mouse%20drag-1E88E5) | Orbit the light around the mesh |
| ![F5](https://img.shields.io/badge/F5-30363D) | Save a screenshot to `screenshots/` |
| ![Esc](https://img.shields.io/badge/Esc-BE0000) | Quit | | |

## The Relaxation Solvers

The stitch mesh starts as a flat grid and is relaxed towards a physically
plausible knit shape:

| Solver | Method |
| :--- | :--- |
| **Original** (`Relax`)<br>![local](https://img.shields.io/badge/local-1E88E5?style=for-the-badge) | Solves a local per-vertex Newton step using stretch springs (course, wale, and both diagonals) and shear terms across each quad face, plus a wale-bending term across three vertically-stacked rows. |
| **Neighbor-Aware** (`RelaxNeighbor`)<br>![global](https://img.shields.io/badge/global-8E44AD?style=for-the-badge) | Builds a full sparse Hessian over the *dual graph* (one node per stitch face) with kernel/boundary springs, bilinear shear, a cosine bending energy, and a slide energy. The sparse system is solved at once with a conjugate-gradient solver. Vertex positions are recovered from the relaxed dual nodes via a weighted average of the four (or fewer, at boundaries) surrounding stitch centers and phantom nodes. |

Both are exposed live in the ImGui panel so you can compare convergence
behavior and tune spring/energy constants per run.

## Variable Stitch Sizes

Each stitch's rest lengths are the global `--rest-course` / `--rest-wale` times a
per-stitch **jitter** factor times a per-stitch **size** factor. Only the
**Neighbor-Aware** solver reads the per-stitch factors; the Original solver uses the
global rest lengths everywhere.

| Source | How to set it | What it does |
| :--- | :--- | :--- |
| **Jitter** | *Rest Jitter* / *Jitter Seed*, `--jitter` `--seed` | Smooth random noise in row and column bands. Area-preserving and symmetric (width `e^s`, height `e^-s`, about 0.67×–1.5×), so stitches change shape, not yarn length. Fades out over the outer two rings. |
| **Hand-painted size** | Select stitches, set *Size Width* / *Size Height*, press **Set Size** | Applies live, no regenerate needed. Cleared by **Regenerate Knit**, like Knit / Purl. Viewer only. |
| **Random size** | *Random Size W / H (max)*, *Random Size Patch*, `--rand-size-w` `--rand-size-h` `--rand-size-patch` | Each k×k patch of interior stitches draws one size between 1× and the max (outer two rings stay 1×). |
| **Row / column bands** | `--size-rows a-b W H`, `--size-cols a-b W H` (repeatable) | Whole rows or columns set to `W`×`H`, e.g. a half-gauge bottom (or left) half. Applied after random sizes, so bands win where they cover. |

Jitter and random-size sliders apply on **Regenerate Knit**. With every size at 1 and
jitter at 0, output is identical to a plain swatch.

> [!NOTE]
> The relaxation smooths sizes toward their neighbours, so isolated per-stitch
> differences mostly average out (with `--rand-size-patch 1` only ~17% of the
> random variation survives on a 24×24 swatch, vs ~46% for 6×6 patches). The mesh also
> stays planar, so a mixed-gauge sheet fans out in-plane rather than ruffling, and
> neighbouring bands pull each other's widths toward a compromise. Half-gauge sizes
> such as `2 1.5` above are placeholders, not calibrated values.

## Export: .smobj / .bcc

Clicking **Export Relaxed (smobj + bcc)** relaxes a *copy* of the current
mesh to convergence (max per-vertex delta below tolerance, or a max
iteration cap), then writes the following into the output folder:

| *File* | Contents |
| :--- | :--- |
| [`relaxed_stitch.smobj`](output/relaxed_stitch.smobj)<br>![topology](https://img.shields.io/badge/topology-27AE60?style=for-the-badge) | The stitch-mesh topology in the [augmented stitch mesh format](https://github.com/textiles-lab/smobj) (vertices, quad faces, a typed face library distinguishing cast-on, bind-off, left/right selvage and per-course knit direction, and edge-to-edge connectivity derived from the grid's shared vertices). |
| [`relaxed_yarn.bcc`](output/relaxed_yarn.bcc)<br>![curves](https://img.shields.io/badge/curves-BE0000?style=for-the-badge) | Yarn centerlines in Cem Yuksel's [Binary Curve Collection format](https://www.cemyuksel.com/research/yarnmodels/), sampled per stitch template (knit/purl/cast-on/bind-off/selvage) as open Catmull-Rom curves, up-axis Y. |

> [!NOTE]
> `.smobj` is topology, `.bcc` is geometry — so no `.sf` library is needed to use them.
> Knitting runs top-to-bottom here (cast-on is the highest row), which inverts loop
> edges relative to `faces/knitout.sf`.

## Project layout

<details>
<summary><b>📂 Project structure</b> — click to collapse</summary>

<pre>
ArtakhaV2/
├── <a href="README.md">README.md</a>
├── <a href="build.bat">build.bat</a>
├── <a href="CMakeLists.txt">CMakeLists.txt</a>          # macOS + Windows build, fetches GLFW + Eigen
├── <a href=".gitignore">.gitignore</a>
├── <a href="external">external/</a>               # vendored GLAD
│   ├── <a href="external/include/glad/glad.h">include/glad/glad.h</a>
│   ├── <a href="external/include/KHR/khrplatform.h">include/KHR/khrplatform.h</a>
│   └── <a href="external/src/glad.c">src/glad.c</a>
├── <a href="res">res/</a>
│   ├── <a href="res/shaders">shaders/</a>            # GLSL 410
│   │   ├── <a href="res/shaders/yarn.shader">yarn.shader</a>
│   │   ├── <a href="res/shaders/light.shader">light.shader</a>
│   │   ├── <a href="res/shaders/shadow.shader">shadow.shader</a>
│   │   └── <a href="res/shaders/cubemap.shader">cubemap.shader</a>
│   ├── <a href="res/models/teapot.obj">models/teapot.obj</a>
│   └── <a href="res/textures">textures/</a>           # 5 skybox cubemaps
├── <a href="output">output/</a>                 # written by Export Relaxed
│   ├── <a href="output/relaxed_stitch.smobj">relaxed_stitch.smobj</a>
│   └── <a href="output/relaxed_yarn.bcc">relaxed_yarn.bcc</a>
└── <a href="src">src/</a>
    ├── <a href="src/Source.cpp">Source.cpp</a>          # app, render loop, solvers, morphing, export
    ├── <a href="src/StitchMesh.h">StitchMesh.h</a>        # stitch mesh + dual graph
    ├── <a href="src/Mesh.h">Mesh.h</a>
    ├── <a href="src/Shader.h">Shader.h</a> / <a href="src/Shader.cpp">.cpp</a>     # shader parse, compile, uniforms
    ├── <a href="src/Texture.h">Texture.h</a> / <a href="src/Texture.cpp">.cpp</a>
    ├── <a href="src/FrameBuffer.h">FrameBuffer.h</a> / <a href="src/FrameBuffer.cpp">.cpp</a> # shadow map target
    ├── <a href="src/VertexArray.h">VertexArray.h</a> / <a href="src/VertexArray.cpp">.cpp</a>
    ├── <a href="src/VertexBuffer.h">VertexBuffer.h</a> / <a href="src/VertexBuffer.cpp">.cpp</a>
    ├── <a href="src/VertexBufferLayout.h">VertexBufferLayout.h</a>
    ├── <a href="src/IndexBuffer.h">IndexBuffer.h</a> / <a href="src/IndexBuffer.cpp">.cpp</a>
    ├── <a href="src/cyCore.h">cyCore.h</a> · <a href="src/cyVector.h">cyVector.h</a> · <a href="src/cyTriMesh.h">cyTriMesh.h</a>
    └── vendor/             # Dear ImGui, GLM, stb
</pre>

</details>

## Acknowledgments

- Yarn-level cloth modeling and the BCC file format:
  [Cem Yuksel — Yarn-Level Cloth Models](https://www.cemyuksel.com/research/yarnmodels/)
- Stitch mesh topology format: [textiles-lab/smobj](https://github.com/textiles-lab/smobj)

## References

1. C. Yuksel et al. (2012).  
   [*Stitch Meshes for Modeling Knitted Clothing with Yarn-Level Detail*](https://doi.org/10.1145/2185520.2185533).  
   ACM Transactions on Graphics, 31(4).

2. Y. Hwang et al. (2025).  
   [*Neighbor-Aware Data-Driven Relaxation of Stitch Mesh Models for Knits*](https://doi.org/10.1145/3757377.3763890).  
   SIGGRAPH Asia 2025 Conference Papers.
