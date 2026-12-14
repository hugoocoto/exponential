**Best with:** C and systems programming • Compilers and interpreters (LLVM IR, QBE, flex/bison, re2c/Lemon) • HPC (MPI malleability, OpenMP, LibMalleable) • Linux/POSIX API • Python, Bash, Lua  
**Familiar with:** C++ (working on improving it) • Zig, Rust, Java, Scheme, Typst • Wayland, libffi, Make • Automation (GitHub Actions CI/CD)

> 💡 **TL;DR** – I’m a Spanish CS engineering student who loves building the things other programs stand on: compilers, interpreters, and small C libraries.  
> Won **HackUDC 2026**, researching malleable **MPI** applications at USC, and co-authored a preprint on top-K selection up to **259× faster** than `qsort`. I publish everything as open source. Looking for a **225h curricular internship (Feb–Jun 2027)** and a **full-time compiler engineering role from July/Sep 2027**, anywhere in Europe.

---

## About Hugo

Santiago de Compostela-based “builder from scratch.” I’m in my final year of Computer Science Engineering at the Universidade de Santiago de Compostela (2023–2027, expected). Compilers and programming languages are what I love most, and I’m working toward a career as a compiler engineer. Today I split my time between my thesis research on HPC, open-source C tools, and learning C++ properly. You can read more about me [on my webpage](https://hugocoto.com) and see my code on [GitHub](https://github.com/hugoocoto).

---

### Main Achievements

- **HackUDC 2026 – 1st place (10 teams).** Built real-time observability with Grafana dashboards on public Camino de Santiago tourism data.
- **Rolling Min Tree – Preprint (with D. Sanchez Miguez).** Fixed-size heap top-K selection up to **259× faster** than a full `qsort` at 10⁹ elements on FinisTerrae III (CESGA), with $O(N + K \log K \log(N/K))$ average time and $O(K)$ memory. [Code & Paper](https://github.com/hugoocoto/RMinT)
- **Conf.h: The JQuery of Lua – Preprint.** Design rationale and evaluation of my Lua configuration library for C, benchmarked against the raw Lua C API. [Code & Paper](https://github.com/hugoocoto/conf.h-paper)
- **Academic researcher, USC (Sep 2026–present).** Thesis on how hardware performance counters can improve runtime resizing policies for malleable MPI applications.

### Most-Prideful Builds

| Project | Role & Stack | Why it matters |
|---------|--------------|----------------|
| [**Lu**](https://github.com/hugoocoto/lang) | Creator • C, re2c, Lemon, LLVM | A compiled language with static typing and a symbol table that emits LLVM IR—compile to native binaries with Clang or JIT-execute with `lli`. |
| [**vicel**](https://github.com/hugoocoto/vicel) | Creator • C (only glibc) | Terminal spreadsheet built from scratch with its own ANSI/termios renderer, formula evaluator, Vim keybindings, and mouse support. |
| [**pm**](https://github.com/hugoocoto/pm) | Creator • C, Lua, POSIX threads | Lua-configured package manager that downloads, builds, and installs my software in parallel. |
| [**malpp**](https://github.com/hugoocoto/malpp) | Creator • C, flex, bison | Source-to-source preprocessor that turns a standard loop into a malleable MPI loop from a single annotation comment. |
| [**yaci**](https://github.com/hugoocoto/yaci) | Creator • C, flex, bison, libffi | Calculator and scripting interpreter with a GNU readline REPL, lists, type conversions, and FFI calls to shared C libraries. |

*More builds:* [conf.h](https://github.com/hugoocoto/conf.h), [flag.h](https://github.com/hugoocoto/flag.h), [bt.h](https://github.com/hugoocoto/bt.h), and [timeslice.h](https://github.com/hugoocoto/timeslice.h) (single-header C libraries), [zrun](https://github.com/hugoocoto/zrun) (minimal app launcher in Zig), [xemelgo-etse](https://github.com/hugoocoto/xemelgo-etse) (Typst thesis template for ETSE-USC).

### Experience (TL;DR)

- **Academic researcher, USC (Sep 2026–)** – Extended LibMalleable to dynamically load user-defined resizing policies via `dlopen`, built the benchmarking and instrumentation harness, and created `malpp`. Now exploring the impact of real-time performance estimators on policies. Everything measured in the Finisterrae 3 supercomputer.
- **Computer Science Engineering (BSc), ETSE-USC (2023–2027, expected)** – Focused on Compilers, Operating Systems, Networks, Data Structures & Algorithms, and Parallel Systems.  
- **Open source** – Tools, compilers, and zero-dependency C libraries published on GitHub.  
- **Languages** – Spanish and Galician (native), English (professional working proficiency).

---

## How I Work

- **Gets me pumped:** understanding how things work under the hood • making code run faster • free software • kind, curious people  
- **Disappoints me:** over-engineering and bloat • closed, unmaintained software  
- **Strengths:** building from scratch to understand • minimal dependencies • measuring with benchmarks and hardware instrumentation • sharing work as open source  
- **Improvement points:** still sharpening my C++ • I push for clean, optimal code almost every time, even when a quick hack would do  
- **Known behaviours:** simple setups • Neovim • lives in the terminal  

---

## Other

### Some personal stuff

- Native Spanish and Galician speaker, based in Santiago de Compostela.  
- Values Curiosity, Simplicity and Consistency.  
- Into sports, the gym, and reading.  

### My vision

Next up: master modern C++ and land a compiler engineering role. Over the next 5 years I want to establish myself as a compiler engineer—contributing to real compiler toolchains and runtimes—while keeping close ties to systems programming and HPC performance engineering, and being known for open-source tools I build from the ground up.
