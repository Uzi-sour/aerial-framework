# Map

<!-- Where things are, so a session doesn't rediscover the codebase. Keep it under about 40 lines: name
     folders and files in `backticks` (doctor reports ones that no longer exist), mark each item found or
     guessed, and update it when things move. It is a map, not documentation: link, don't explain. -->

Found by reading the repo and its docs; nothing has been built or run yet.

## Layout
- `framework/`: general C++/CUDA runtime: `task` (real-time scheduler), `pipeline`, `net` (DPDK/DOCA), `tensorrt`, `tensor`, `memory`, `log`, `utils`
- `ran/runtime/`: 5G on top of it: `pusch`, `ldpc`, `fronthaul`, `oran`, `fapi`, `driver`, `message_adapter`, `phy_ran_app`
- `ran/py/src/ran/`: Python PHY: `phy` (NumPy reference; JAX, lowered to TensorRT), `mlir_trt_wrapper`, `trt_plugins`, `datasets`
- `cmake/`: options, dependencies, repo checks. Options: `cmake/ProjectOptions.cmake`
- `docs/`: Sphinx; start at `docs/developer_guide/`. Tutorials are Python files in `docs/tutorials/src/`

## Entry points
- Build: `CMakeLists.txt`, `CMakePresets.json`; output in `out/build/<preset>`
- Full PHY app: `ran/runtime/phy_ran_app/samples/src/phy_ran_app.cpp`
- Fronthaul app: `ran/runtime/fronthaul/samples/fronthaul_app.cpp`
- CI: `scripts/ci_pipeline.sh`; engines: `scripts/build_trt_engines.py`

## Tests
- C++: a tests folder beside each module. Python: `ran/py/tests/`. Vectors: `ran/test_data/`
- Run with `ctest --preset <preset>`; pick by label (`-L integration`, `-LE requires_nic`). See `docs/developer_guide/test.rst`

## Traps
- Images, HDF5 vectors, TensorRT engines and shared libraries are Git LFS (`.gitattributes`); without LFS they are pointer stubs
- Ignore Groundwork's advice to add "*.png binary" rules: they turn off LFS diff and merge here. If `groundwork-ai upgrade` adds them, remove them
- `scripts/ci_pipeline.sh` wipes the preset's build and install folders unless `SKIP_CLEAN=1`
- `datasets` (Sionna) can't share a process with MLIR-TensorRT (`ran/py/pyproject.toml`)
- Tutorial notebooks are generated: edit `docs/tutorials/src/`
- New source files need an SPDX header, and C++ headers an include guard: CI checks both
