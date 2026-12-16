[![Yurii Bakurov — Full-stack engineering, systems and applied AI](assets/portfolio.png)](https://yurii201811.github.io/)

I build full-stack applications, data pipelines and local AI tools. I like problems where a small error can slip through an otherwise successful run, like a caption that changes a price or two stock counts that cancel each other out.

**[Explore my portfolio](https://yurii201811.github.io/)** · [Test a caption](https://yurii201811.github.io/projects/cuedecimal/#compare) · [Compare stock counts](https://yurii201811.github.io/demos/recount-relay/) · [Browse merged contributions](https://yurii201811.github.io/open-source/)

## Selected work

| Project | What you can do |
| --- | --- |
| [CueDecimal](https://github.com/Yurii201811/cuedecimal) | Catch “50 pence” becoming “50 pounds” in captions with the same Rust engine on the command line and in WebAssembly. [Listen to both readings](https://yurii201811.github.io/#work) or [check the benchmark and its misses](https://yurii201811.github.io/projects/cuedecimal/#evaluation). |
| [Recount Relay](https://github.com/Yurii201811/recount-relay) | Find stock changes that cancel across bins. [Make a blind worksheet](https://yurii201811.github.io/projects/recount-relay/) so a second person can recount without seeing the expected quantities. |
| [TaskSignal](https://github.com/Yurii201811/tasksignal) | [Trace an idea](https://yurii201811.github.io/projects/tasksignal/#walkthrough) to its original sources and share a [printable review](https://yurii201811.github.io/demos/tasksignal/). Built with Next.js, FastAPI and PostgreSQL. |
| [MetroPulse](https://github.com/Yurii201811/metropulse-lakehouse) | Replay simulated transit data in DuckDB. [Compare two 45-day periods](https://yurii201811.github.io/demos/metropulse/) to see why revenue fell by $627 while revenue per trip rose. |
| [BalanceDocket](https://github.com/Yurii201811/closeproof) | Check the dates and arithmetic behind a proposed adjustment. [See where the local model participates](https://yurii201811.github.io/projects/balancedocket/#evaluation) and what a person decides. |
| [Paperless Review Companion](https://github.com/Yurii201811/paperless-review-companion) | Resume an interrupted batch and [compare two tagging runs](https://yurii201811.github.io/demos/paperless/). Both score 4/5. See which document now has an unnecessary action flag. |
| [TriageLens](https://github.com/Yurii201811/TriageLens) | [Retest a bug on two builds](https://yurii201811.github.io/demos/triagelens/) without giving the tester your expected answer. The [worked example](https://github.com/Yurii201811/TriageLens/blob/master/docs/retest.md#reproduce-the-inventory-example) follows a real counting bug in Recount Relay. |

## Open source

[142 merged pull requests across 94 external repositories](https://yurii201811.github.io/open-source/) through 15 December 2026. Here are four of those contributions.

- **[TinyGo · Go](https://github.com/tinygo-org/tinygo/pull/7124)** — Preserved source context when the interpreter reads the volatile flag on an LLVM memory copy.
- **[Taskwarrior · C++](https://github.com/GothenburgBitFactory/taskwarrior/pull/4229)** — Stopped a quoted OR filter from setting unintended defaults on new tasks.
- **[SwiftLint · Swift](https://github.com/realm/SwiftLint/pull/6824)** — Added an option to allow explicit `unowned(unsafe)` captures while preserving the default rule.
- **[Sotto · Rust](https://github.com/getsotto/sotto/pull/964)** — Made custom theme names from the list work at the command line even when the configuration contained extra spaces.

In [this TaskSignal review](https://github.com/Yurii201811/tasksignal/pull/9), I worked with a contributor through testing and approval. The portfolio’s [Go verifier](https://github.com/Yurii201811/Yurii201811.github.io#verify-the-published-evidence) checks the project links, test runs and contribution history against GitHub.
