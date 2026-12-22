<div align="center">

<a href="https://clover-notebook.github.io/IDE_website/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/header-dark.svg">
    <img src="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/header-light.svg" alt="CLOVER Notebook" width="100%">
  </picture>
</a>

<br>

**A complete C development environment that runs in your browser.**

Open the page, write C, run it. Nothing to install, no account, and your code stays on your computer.

<a href="https://clover-notebook.github.io/IDE_website/"><img src="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/open-clover.svg" alt="Open Clover" height="48"></a>

[Source code](https://github.com/clover-notebook/IDE_website) · [Report a problem](https://github.com/clover-notebook/IDE_website/issues) · [MIT License](https://github.com/clover-notebook/IDE_website/blob/main/LICENSE)

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/project-dark.webp">
  <img src="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/project-light.webp" alt="A C project with several folders open in Clover, with the program's output in the terminal" width="100%">
</picture>

## Built for real C projects

Clover brings a compiler, an editor and analysis tools together in one page. It is made for projects with many files and folders, the way you would work in a desktop IDE.

- **Compile with Clang 22.** Choose C90, C99, C11 or C17, set the optimization level and warnings, and link several source files into one program.
- **Edit with confidence.** Code completion, function signatures, go to definition, references, a rename that shows every change first, and formatting with clang-format.
- **See what your code does.** Follow a program step by step, watch variables, measure code coverage and find slow functions.
- **Use the terminal.** Programs can ask for input while they run, and can read the other files in your project.
- **Start with libraries included.** cJSON, stb_ds, raymath and plotting are ready to use, along with parts of raylib and SDL3 for 2D graphics.
- **Make it yours.** Light, dark and Monokai Soft themes, with your own colors on top.

## Notebooks, in C

A `.ccnb` notebook mixes text, C code and results in one document. Run one cell or all of them, plot your data, and keep the output with the code.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/notebook-dark.webp">
  <img src="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/notebook-light.webp" alt="A Clover notebook where a C code cell draws two curves on a chart" width="100%">
</picture>

Paste this into a code cell to draw your first chart:

```c
#include "plot.h"

for (int x = -10; x <= 10; x++)
    plot("x squared", x, x * x);
```

## Your code stays with you

Clover compiles and runs your programs inside the browser, so your source code is never sent to a server. Your work is saved in that browser as you type. Clearing the site's data deletes it, so choose **File → Export workspace ZIP** to keep a backup.

The first build downloads about 29 MB of compiler files. After that, Clover can also work offline.

## Good to know

- Clover supports C only for now. C++ is planned for later, and C23 is on hold until its library is complete.
- Programs run as WebAssembly, so threads, signals and direct access to your hardware are not available.
- A desktop app is planned once the web version is ready.

## Take part

Clover is free and open source. [Report a bug or suggest an idea](https://github.com/clover-notebook/IDE_website/issues), or read [how the code is organized](https://github.com/clover-notebook/IDE_website/blob/main/AGENTS.md) before you open a pull request.

| Repository | What it contains |
| --- | --- |
| [IDE_website](https://github.com/clover-notebook/IDE_website) | The Clover web IDE and its documentation |
| [.github](https://github.com/clover-notebook/.github) | This welcome page |

<br>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/icon-on-dark.svg">
  <img src="https://raw.githubusercontent.com/clover-notebook/.github/main/profile/images/icon-on-light.svg" alt="" height="40">
</picture>

</div>
