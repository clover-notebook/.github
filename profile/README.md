<div align="center">

<a href="https://clover-notebook.net/">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/banner-dark-still.webp">
    <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/banner-light-still.webp">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/banner-dark.webp">
    <img src="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/banner-light.webp" alt="Clover Notebook: write C/C++ and run it in your browser. clover-notebook.net" width="100%">
  </picture>
</a>

<br>

**Clover Notebook is a complete C/C++ development environment on a web page:**<br>
editor, Clang compiler, terminal, notebooks and more than 20 libraries.<br>
It runs **every version of C, from C90 to C23,** and of C++, from C++98 to C++26.<br>
It’s free and open source, with nothing to install and no account.

<a href="https://clover-notebook.net/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/visit-website-dark.svg"><img src="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/visit-website-light.svg" alt="Visit the website" height="48"></picture></a>
&nbsp;
<a href="https://ide.clover-notebook.net/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/start-coding-dark.svg"><img src="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/start-coding-light.svg" alt="Start coding" height="48"></picture></a>

[Features](https://clover-notebook.net/#features) · [Libraries](https://clover-notebook.net/#libraries) · [Download](https://clover-notebook.net/get.html) · [Why?](https://clover-notebook.net/story.html)

</div>

## Notebooks, for C

Write text, C and results in one document, and run it piece by piece. Change a number, run that cell again, and the chart follows.

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/clover-notebook/website-homepage/c4691b139125016ac2236aaea8f2a8eda7d3c1eb36cfa424cadddbafe1c48ebc/site/media/notebook-still.webp">
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/clover-notebook/website-homepage/c4691b139125016ac2236aaea8f2a8eda7d3c1eb36cfa424cadddbafe1c48ebc/site/media/notebook-light-still.webp">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/clover-notebook/website-homepage/c4691b139125016ac2236aaea8f2a8eda7d3c1eb36cfa424cadddbafe1c48ebc/site/media/notebook.webp">
  <img src="https://raw.githubusercontent.com/clover-notebook/website-homepage/c4691b139125016ac2236aaea8f2a8eda7d3c1eb36cfa424cadddbafe1c48ebc/site/media/notebook-light.webp" alt="A notebook with text, a cell of C and a chart of six clovers. A number is changed, the cell runs again and the clovers get more leaves." width="100%">
</picture>

## Projects with many files

Press Run on the file with `main`. Clover Notebook finds the other `.c` files that the program needs and links them. The result appears beside your code.

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/clover-notebook/website-homepage/c4691b139125016ac2236aaea8f2a8eda7d3c1eb36cfa424cadddbafe1c48ebc/site/media/run-still.webp">
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/clover-notebook/website-homepage/c4691b139125016ac2236aaea8f2a8eda7d3c1eb36cfa424cadddbafe1c48ebc/site/media/run-light-still.webp">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/clover-notebook/website-homepage/c4691b139125016ac2236aaea8f2a8eda7d3c1eb36cfa424cadddbafe1c48ebc/site/media/run.webp">
  <img src="https://raw.githubusercontent.com/clover-notebook/website-homepage/c4691b139125016ac2236aaea8f2a8eda7d3c1eb36cfa424cadddbafe1c48ebc/site/media/run-light.webp" alt="A C project with several files. Pressing Run compiles it, and a pattern of clovers appears beside the code." width="100%">
</picture>

## And there’s more

- **Follow a program step by step,** forwards or backwards, with its call stack and the value of each variable.
- **Use libraries in one click:** SQLite, raylib, SDL3, neural networks and more. Write the `#include` and press Run.
- **Work with GitHub:** open a repository, edit it and commit without leaving the page.
- **Make it yours,** with light and dark themes, your own colors and your choice of fonts.

[See everything it can do](https://clover-notebook.net/#features)

## Your code stays with you

Programs are compiled and run in your browser, and your files are saved there as you type. Your code only leaves your computer if you connect your own GitHub account.

## Repositories

| Repository | What’s in it |
| --- | --- |
| [website-ide](https://github.com/clover-notebook/website-ide) | The online IDE |
| [web-ide-libraries](https://github.com/clover-notebook/web-ide-libraries) | The C libraries and their documentation |
| [website-homepage](https://github.com/clover-notebook/website-homepage) | The website and its ASCII animations |

Found a bug or have an idea? [Open an issue](https://github.com/clover-notebook/website-ide/issues). Want to help? Start with [how the code is organized](https://github.com/clover-notebook/website-ide/blob/main/AGENTS.md).

## For the curious

The technical details, for those who want them.

<details>
<summary><b>Compiler, and every version of C and C++</b></summary>

<br>

- Clang 22 runs in the browser and builds WebAssembly programs (wasm32-wasi).
- **C:** C90, C99, C11, C17 and C23, with or without the GNU extensions. C17 is what a new user starts with, and one click changes it.
- **C++:** C++98, C++03, C++11, C++14, C++17, C++20, C++23 and C++26, with or without the GNU extensions. C++23 is the default.
- C23 comes with its new library functions. [C23_compat](https://github.com/S-L-A-K-E-R/C23_compat) adds the ones that the C library still lacks. The IDE’s README lists [what doesn’t work yet](https://github.com/clover-notebook/website-ide#compiler-settings).
- You choose the optimization level, extra warnings, the program’s arguments and how long it may run.
- The first build downloads about 29 MB of compiler files. After that, building also works offline.

</details>

<details>
<summary><b>Editor and analysis tools</b></summary>

<br>

- Completion, function signatures, go to definition, find references and formatting with clang-format.
- A rename that covers all connected files and shows every change first.
- Code coverage, a profiler, variable watches and a step-by-step visualizer.
- All of them are explained in the [IDE’s README](https://github.com/clover-notebook/website-ide#readme).

</details>

<details>
<summary><b>Libraries</b></summary>

<br>

- SQLite, KANN, miniaudio, stb, cJSON, KISS FFT, TinySoundFont, microui, raymath and Unity are compiled from their original source.
- raylib and SDL3 are subsets: they cover a part of their 2D functions.
- Clover Notebook adds small headers of its own for charts, pictures, sound and statistics.
- [Documentation of every library](https://github.com/clover-notebook/web-ide-libraries/blob/main/docs/README.md) · [Add your own library](https://github.com/clover-notebook/website-ide/blob/main/docs/libraries.md)

</details>

<details>
<summary><b>The notebook format</b></summary>

<br>

A `.ccnb` file is plain JSON with the text, the code and its results. Its format is [documented](https://github.com/clover-notebook/website-ide/blob/main/docs/ccnb.md). Paste this into a code cell to draw your first chart:

```c
#include "plot.h"

for (int x = -10; x <= 10; x++)
    plot("x squared", x, x * x);
```

</details>

<details>
<summary><b>Storage and browser limits</b></summary>

<br>

- Files are stored in the browser. Clearing the site’s data deletes them, so export a ZIP or sync with a private GitHub repository to keep a copy.
- Threads work in C23 and C++, and take turns on one processor core. Signals and `setjmp` need C23 or C++ too.
- Direct access to hardware isn’t available in a browser. A desktop app, written in Rust, is planned for what a browser can’t do.

</details>

<details>
<summary><b>Build it yourself</b></summary>

<br>

With Git, Node.js 24 and npm:

```sh
git clone https://github.com/clover-notebook/website-ide.git
cd website-ide
npm ci
npm run dev
```

It’s built with Clang and LLVM, WASI libc, CodeMirror and React, among others. Their licenses are in the [third-party notices](https://ide.clover-notebook.net/third-party/notices.txt).

</details>

<br>

<div align="center">

<a href="https://clover-notebook.net/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/icon-on-dark.svg">
    <img src="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/icon-on-light.svg" alt="Clover Notebook website" height="40">
  </picture>
</a>

[clover-notebook.net](https://clover-notebook.net/) · [MIT License](https://github.com/clover-notebook/website-ide/blob/main/LICENSE)

</div>
