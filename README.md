### Hi, I'm SomeAssemblyRequired 👋

Independent developer working on emulation, binary translation and systems tools, mostly in Rust.

#### 🎓 Education

- Degree in Clinical and Industrial Psychology
- Honours in Counselling Psychology, with a major in Research Methodology
- Master's-level study in Research Psychology (not completed)
- PGCE (Postgraduate Certificate in Education)

#### ⚙️ [Ounce-Core](https://github.com/hffgzktbcc-blip/ounce-core)

Ounce-Core runs supported ARM64 (AArch64) programs on three CPU engines: an interpreter, a Tier-3 block engine and a Tier-4 native recompiler. It compares their results with references recorded on real ARM64 hardware, so you can see where an emulator, compiler or library goes wrong.

- Runs Linux ARM64 ELF programs, static or dynamically linked (`ounce-core run-elf`). It is not designed to load commercial software, firmware or keys
- The runtime is safe Rust: `src/` forbids `unsafe`, and the two small crates that need it are kept apart. The default build needs no C system libraries
- Writes `ounce.run.v1` JSON reports (`--report-json`) and has a typed Rust library API
- It is a testing tool, not a fast emulator. Test evidence and known limits, including what the results do *not* show, are documented in the repo

[Quick start](https://github.com/hffgzktbcc-blip/ounce-core/blob/main/docs/QUICKSTART.md) · [Latest release](https://github.com/hffgzktbcc-blip/ounce-core/releases/latest) · [Limits](https://github.com/hffgzktbcc-blip/ounce-core/blob/main/docs/LIMITS.md)

#### Other projects

- [assay](https://github.com/hffgzktbcc-blip/assay): checks a paper's numbers against real data and gives a rerunnable receipt
- [ounce-artifacts](https://github.com/hffgzktbcc-blip/ounce-artifacts): the logs, data and receipts behind ounce-core
- [deckstream](https://github.com/hffgzktbcc-blip/deckstream): on-demand virtual filesystem runtime and launcher for SteamOS handhelds
- [orca-handoff](https://github.com/hffgzktbcc-blip/orca-handoff): Git-ref snapshots and expiring claims, so a coding-agent worker that dies mid-task loses no work

Ounce-Core is not affiliated with Nintendo or NVIDIA.
