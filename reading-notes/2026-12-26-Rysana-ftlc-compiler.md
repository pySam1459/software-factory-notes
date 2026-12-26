---
title: "FTLC, a fast C and C++ compiler with vendor-only speed claims (@Rysana)"
date: 2026-12-25
source: https://x.com/Rysana/status/2136552385015349402
author: ["@Rysana", "@RysanaFTLC", "@jrysana"]
tags: [ci-speed-and-cost, vendor-pitch, self-reported]
status: current
---

# FTLC, a fast C and C++ compiler with vendor-only speed claims (@Rysana)

Source: [@Rysana, 25 Dec 2026, 19:59 Europe/London](https://x.com/Rysana/status/2136552385015349402), a Christmas Day launch post with a 156-second video, followed by two thread posts with videos: the [film demo](https://x.com/Rysana/status/2136552387531706473) and the [live notebook demo](https://x.com/Rysana/status/2136552389498859680). @Rysana is the company account for Rysana, which makes FTLC, and @RysanaFTLC and @jrysana post about it too, so treat the posts, the videos, the site and the repo as vendor material. When I read the post on 26 Dec at about 18:03 Europe/London it had 3,007 likes, 2,929 bookmarks, 100 replies and 92 quotes. That is reach, not a result.

The descriptions of the three videos below come from a video-model analysis of each file, not from watching them myself. I checked the three still frames by eye.

## The claim

"Meet FTLC, the Faster Than Light Compiler. It reliably compiles C and C++ programs with far lower latency than GCC and Clang, and yet usually achieves superior runtime performance in a smaller executable. Out now, our Christmas gift to you."

**Main video (156 s): a CGI teaser.** The video-model analysis describes a 3D animated Christmas film: a snowy village, an explosion in space, a golden shape morphing into tools, rusty gears, a snow globe, a spacecraft and a wormhole, ending on a retro CRT showing "RYSANA BIOS 2.0" and the FTLC logo. There is no code, terminal, chart or benchmark on screen. Every technical claim is in the voiceover: "The first new production-grade C and C++ compiler in decades", "Over a billion checks passed, across many millions of programs", "It compiles serious projects hundreds to a thousand times faster than GCC and Clang", "the programs it makes are smaller and faster, too", and "Your agents can rebuild dozens of times before the old compilers finish once." It also frames compilers as the bottleneck for "brilliant, tireless agents, waiting around for hours".

**Thread post 2, the film (94 s).** @Rysana says every visible frame and every 1/60th of a second of audio in the film is "a separate C++ program cold-compiled and ran in real time". The analysis describes a 3D space and ocean animation that pulls back to show that each of the 5,616 frames is its own roughly 394-line C++ program, compiled, run once and thrown away. A chart then races three compilers building the film's frames, with final counts of FTLC 221, GCC 13 4 and Clang 18 3.

![Rendered galaxy frame beside its C++ source, frame_2303.cpp, labelled "394 lines of C++, written for this one picture"](2026-12-26-Rysana-ftlc-compiler-film-code.jpg)

*From the film demo at about 0:45. The rendered frame sits beside the C++ program that produced it, `frame_2303.cpp`, at "program 2,700 of 5,616".*

![Chart of finished programs: FTLC 222, GCC 13 4, Clang 18 3](2026-12-26-Rysana-ftlc-compiler-speed-chart.jpg)

*From the film demo at about 0:57. "Three compilers build this film's frames. Each square is one finished program." At this moment the counter reads FTLC 222, GCC 13 4 and Clang 18 3, at program 3,444 of 5,616. The video-model analysis gives the final counts as 221, 4 and 3.*

**Thread post 3, the notebook (91 s).** @Rysana: "A live C++ notebook that runs your code in 0.01 seconds as you type, complete with JS, Lua, and SQL all *also* compiled by FTLC in the same app." The analysis describes cells that recompile and rerun on each keystroke, showing "compiled + ran" times of about 12 to 54 ms: a live plot, a savings slider whose output can be dragged to reverse-solve the input, a trajectory plot, a Collatz replay, a 40,000-particle animation and a 3D surface. A multi-language section has a C++ cell generating 1,000,000 taxi ride rows, a SQL cell averaging tips by hour and a JavaScript cell drawing a bar chart, followed by a Lua animation. It ends with the voiceover: "FTLC compiled hundreds of programs in this video in under 10 seconds. GCC would take almost 4 minutes."

![FTLC Notebook with the rides table, a SQL cell, a JavaScript cell and a bar chart, captioned "C++, SQL and JavaScript, sharing data"](2026-12-26-Rysana-ftlc-compiler-notebook.jpg)

*From the notebook demo at about 0:53. The C++ cell that generated the 1,000,000 rows has scrolled off the top, leaving the `rides` table. Below it are the SQL cell ("ran 13 ms") and the JavaScript cell ("ran 1 ms") with its bar chart.*

## What checks out

**The compiler is real and the source is published.** [rysana-os/ftlc](https://github.com/rysana-os/ftlc) on GitHub holds the source, docs and releases. The README describes a C23 and C++23 compiler with its own runtime and library, zero dependencies, static executables, optimising by default, compiling on all cores, and plugins. It says FTLC is "tested against GCC and Clang on tens of millions of programs and real-world projects", which is a vendor claim.

**Licence.** The [LICENSE](https://github.com/rysana-os/ftlc/blob/main/LICENSE) is the MIT licence with a runtime exception: programs compiled by FTLC, including the parts of its runtime and library that end up in them, carry no notice or condition of the licence. A few math routines come from LLVM libc and Arm Optimized Routines under Apache 2.0 with LLVM exceptions.

**Releases.** [changes.md](https://github.com/rysana-os/ftlc/blob/main/docs/changes.md) lists 0.4.22 on 25 Dec 2026 as the first release, 0.4.23 on 26 Dec adding executables for arm64 Linux and arm64 macOS, and 0.4.24 on 26 Dec with "various bug fixes and performance improvements". @RysanaFTLC posted that 0.4.24 is "closing roughly 2/3 of all previous issues", which I did not check.

**Platform matrix.** From [targets.md](https://github.com/rysana-os/ftlc/blob/main/docs/targets.md):

| Target | Status |
|---|---|
| x86-64 Linux | stable; the released binary |
| arm64 Linux | experimental; a released binary |
| macOS (Apple silicon) | experimental; a released binary |
| Windows (x64) | experimental; built from source |
| WebAssembly (WASI, 32 and 64 bit) | experimental; built from source |

Each target is its own compiler binary, with no `-target` option. "Experimental" means it passes FTLC's tests but has had little real use. On macOS, Apple's framework headers do not compile, and FTLC cannot use dylibs or other compilers' objects.

**Documented incompatibilities.** [differences.md](https://github.com/rysana-os/ftlc/blob/main/docs/differences.md) lists deliberate differences from GCC and Clang:
- The output is one executable. There are no shared libraries, and `dlopen` returns null.
- FTLC links only what it compiles: no prebuilt `.o`, `.a` or `.so`. Library sources go on the command line.
- Unknown `-f` options are errors, and `-ffast-math` has no effect.
- On Linux and Windows executables load at a fixed address (no PIE).
- Without `-g` there is no symbol table, so debuggers see no function names.
- No OpenMP, no `--coverage`, and no sanitizers except `-fsanitize=undefined`.
- Library differences: `rand()` and seeded `<random>` distributions give different sequences, `std::vector<bool>` stores one byte per element, `std::regex` is ECMAScript only, locales are limited to C, POSIX and C.UTF-8, `std::chrono` time zones are UTC only, and there is no DNS lookup beyond numeric addresses, `localhost` and `/etc/hosts`.

These matter for any real project that links prebuilt libraries or uses shared objects.

**The speed claims are the vendor's own, and the comparison is uneven.** [rysana.com/ftlc](https://rysana.com/ftlc) claims 405x faster to build, 1.21x faster to run and 1.74x smaller binaries, "against GCC 16 at -O3", with headline figures as geometric means. The same page says its RocksDB demo is "a clean -O3 build", with "GCC and Clang on one thread". The README says FTLC "compiles on all cores". So the headline compares multi-core FTLC with single-threaded GCC and Clang. Replies noticed this too (see below). There is no independent benchmark, and I did not run FTLC myself.

**Hype.** "Faster than light", "the first new production-grade C and C++ compiler in decades", "over a billion checks passed" and "hundreds to a thousand times faster" are marketing. @jrysana was more careful in a reply: FTLC is "remarkably stable for self-contained idiomatic (for FTLC's way of building - basically unity builds are best) C and mainstream C++ projects", and "definitely not prod ready on *all* projects out there".

**Installer.** The README and site install with `curl -fsSL https://ftlc.sh | bash`, which runs an unreviewed remote script. Releases do publish `checksums.txt`.

## Useful replies

Read on 26 Dec at about 18:05 Europe/London.

- **Incremental builds.** [@EmilTheBonobo](https://x.com/EmilTheBonobo/status/2136810631437156448) says it is "slower on incremental builds because it's whole program optimization", that they had to patch a C++20 codebase heavily, and that it "couldn't build our pure-C deps". @jrysana replied asking for details on the pure-C failures and said their benchmarks show FTLC "on average more reliable on pure C" than most popular compilers. [@DoctorGester](https://x.com/DoctorGester/status/2136801732860527014) reports 2x faster compiles on their project, but worse runtime (often by 2x), "critical bugs and miscompiles", no Windows build, and incremental compiles "about the same as full compiles (it basically does a unity build)". The same account later said there is no free lunch in C++ compiler performance and "2x gains is potentially realistic".
- **Miscompiles and failures.** Besides @DoctorGester, [@cswatts3](https://x.com/cswatts3/status/2136851565428547904) says that on their work it was "more than 10x slower than clang". [@isakambarov](https://x.com/isakambarov/status/2136732780717293889) says "405x faster, with GCC on one thread?", that someone got 16x on SQLite, and that it could not compile half of fmt's tests. [@tomholz](https://x.com/tomholz/status/2136677555541278920) had an agent try to build Qt Core and [filed a round of issues](https://x.com/tomholz/status/2136702518516232298); @jrysana said some were fixed in 0.4.24.
- **Memory.** [@ImLitWoL](https://x.com/ImLitWoL/status/2136738269282926992): "this thing OOMd on my machine when compiling openssl, eating over 50G or something."
- **Positive small-project tests.** [@duhonedd](https://x.com/duhonedd/status/2136646216196968469) compiled a small utility 15x faster and it still worked, but still had questions about incremental builds. [@heuristics](https://x.com/heuristics/status/2136713853899559410) tried 0.4.23 on a C++23 Metal and macOS game engine: 133 of 140 pure C++23 translation units parsed cleanly, and a tool compiled and matched Clang output byte for byte. Their main blocker was Mach-O object and dylib interop, or `-framework` linking. [@anoromi_andrii](https://x.com/anoromi_andrii/status/2136837345009963397) benchmarked it against their own version and found FTLC "way better", with runtime the most interesting part.
- **Fair comparison and method.** [@Rexx7Dzn](https://x.com/Rexx7Dzn/status/2136782351950549442): "gcc and clang are single threaded, ftlc is multithreaded. what is this comparison??" [@thebasedcapital](https://x.com/thebasedcapital/status/2136578082823946526) asks what corpus was used, whether the builds were clean or incremental, and how correctness was checked. [@Steven_XiangBo](https://x.com/Steven_XiangBo/status/2136860090212995438) asks whether incremental builds and full C++20 and fmt conformance are on the roadmap.
- **Installer and platforms.** [@mulkey_bill](https://x.com/mulkey_bill/status/2136629023346442624) warns: "For the brave - just run unreviewed bash file". [@DefeasibleLogic](https://x.com/DefeasibleLogic/status/2136624840207372439) found that 0.4.22 had no arm64 macOS binary; 0.4.23 added one.
- **CI bills.** [@allisonology](https://x.com/allisonology/status/2136555412145176770) asks "Will this help my CI bill", and [@calvintelos](https://x.com/calvintelos/status/2136555962609848679) guesses build minutes "could easily drop 10x. Maybe even 100x", with no figures.

## Related notes

- [OpenClaw's CI cut, turned into a 46-technique agent playbook (@yonasbe)](2026-11-24-yonasbe-openclaw-ci-playbook.md): CI speed-ups measured on a real pipeline.
- [A prompt to get CI under two minutes (@pontusab)](2026-11-15-pontusab-ci-under-2-minutes.md): faster feedback for agent loops.
- [CI and sandbox costs (@CalvinGrunewald)](2026-11-07-CalvinGrunewald-ci-sandbox-costs.md): where CI bills come from.
- [GitHub Actions rounds every job up to a whole minute (@DanielLockyer)](2026-11-02-daniellockyer-actions-minute-rounding.md): why shaving seconds off short jobs may not cut the bill.
- [A pair-agent monitor for long runs: gains on the vendor's own 12-hour benchmark (@antinuous_)](2026-12-16-antinuous_-monitor-long-horizon-pair-agent.md): another vendor launch whose headline numbers are self-reported.

## Copilot mapping

This is a proposed view for Sam's GitHub Copilot factory, with a Python backend and a React and TypeScript frontend, built with pstack, GitHub Actions and the Copilot CLI and app. It is not a product claim.

1. **Low direct relevance.** FTLC compiles C and C++. Our Python and TypeScript code does not go through it, so it will not speed up our builds or CI directly. It could matter only for native Python extensions or C and C++ dependencies built from source in CI.
2. **Do not adopt yet.** It is days old (0.4.22 to 0.4.24), the speed figures are vendor-only and compare multi-core FTLC with single-threaded GCC 16, and replies report miscompiles, slow incremental builds and a 50 GB+ out-of-memory failure on OpenSSL. The documented gaps (no shared libraries, no prebuilt objects, no PIE, few sanitizers) rule out many real projects.
3. **If we ever try it, sandbox it.** Do not pipe `curl | bash` into a GitHub Actions job or an agent sandbox. Download a pinned release, check it against `checksums.txt`, and run it in a throwaway job beside the normal GCC or Clang build.
4. **Check correctness, not just speed.** Compare test results and outputs between FTLC and GCC or Clang builds, and keep the existing compiler as the release build until they match over time.
5. **Measure the agent loop, not the headline.** If native builds ever slow down Copilot coding agent iterations, time clean and incremental builds separately, and record memory use.
6. **Borrow the idea, not the tool.** The useful point is that compile and build latency is part of the agent feedback loop. For our stack, the same goal is served by fast Python test runs, TypeScript type checks and cached GitHub Actions jobs.
