# Aerial Framework

This project keeps its memory in `.groundwork/` with [Groundwork](https://github.com/ramesesbarria/groundwork): where things stand, where things are, what was decided, and what was learned. Any session, tool or model resumes from it.

## Project
A real-time signal processing framework for 5G/6G radio access networks (v0.1.0, a copy of NVIDIA's Aerial Framework). Algorithms are written in Python (JAX, PyTorch, NumPy) or C++/CUDA, lowered to TensorRT engines, and run on a C++20 runtime with microsecond deadlines.

## Commands
- Install: `bash container/setup_container.sh` (dev container; needs Docker and an NVIDIA GPU), then `cmake --preset clang-release`
- Test: `ctest --preset clang-release -LE requires_nic` (without a NIC); Python only: `ctest --preset clang-release -R py_ran_test`
- Lint: `PRESETS=clang-release SKIP_CLEAN=1 CHECK_FORMAT_ONLY=1 ./scripts/ci_pipeline.sh`
- Build: `cmake --build out/build/clang-release`
- Run: `cmake --build out/build/clang-release --target phy_ran_app` builds the full PHY app; running it needs a GPU, a NIC and the MAC and RU emulators

## Project memory
1. **Start every session with `npx groundwork-ai brief`**, unless your tool already showed it. It prints the handoff (`.groundwork/HANDOFF.md`), how far it can be trusted, the decisions in force, the rules and the map.
2. **Where the handoff and the code disagree, the code is right.** The brief lists what changed since the handoff was written.
3. **Save when a step finishes and before you stop:** `npx groundwork-ai checkpoint --now "<what is in progress>" --next "<the very next step>"`. It records the commit, branch and time; you write only what git can't know.
4. **Record decisions:** `npx groundwork-ai decide "<title>"`. Don't reopen one in force without the human.
5. **Record a lesson** when a mistake could repeat: `npx groundwork-ai lesson "<name>" --origin "<what went wrong>"`.
6. **Keep `.groundwork/MAP.md` true** when you move or add things.
7. **One writer per handoff.** Parallel workers each get their own: see `.groundwork/memory.md`, which explains all of this.
8. **Secrets** (passwords, keys, private details) go only in `.groundwork/private/`, which git ignores.

## Rules
<!-- Promoted from .groundwork/LESSONS.md. Each rule keeps its lesson ID so its origin can be traced.
     Keep this list short: `groundwork doctor` measures this file against the token budget. -->
