# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

VSAG is a high-performance vector indexing library for similarity search, written in C++ with Python bindings (pyvsag). It implements multiple indexing algorithms optimized for various scales and use cases, with a focus on performance and memory efficiency.

## Build System

VSAG uses CMake with a Makefile wrapper for common development tasks. All build commands should be run from the repository root.

### Development Commands

```bash
# Build with debug options
make debug

# Build and run all tests (unittests, functests, mockimpl tests)
make test

# Run tests with filters
make test CASE="[test-name]"

# Build with AddressSanitizer
make asan

# Run tests with ASAN
make test_asan

# Build with ThreadSanitizer
make tsan

# Run tests with TSAN
make test_tsan

# Format code (requires clang-format-13+)
make fmt

# Build with code coverage
make cov

# Build release version
make release

# Build Python wheel for specific version
make pyvsag PY_VERSION=3.10

# Build wheels for all supported Python versions
make pyvsag-all

# Install release build
make install

# Clean build directory
make clean

# Clean release build directory
make clean-release
```

### Running Specific Tests

Tests are located in three directories:
- `./build/tests/unittests` - Unit tests for core functionality
- `./build/tests/functests` - Functional/integration tests
- `./build/mockimpl/tests_mockimpl` - Mock implementation tests

Run a specific test with: `./build/tests/unittests -d yes "[test-name]"`

### CMake Options

The build system supports various CMake options (see CMakeLists.txt:51-73):
- `ENABLE_ASAN` - AddressSanitizer (default: OFF)
- `ENABLE_TSAN` - ThreadSanitizer (default: OFF)
- `ENABLE_COVERAGE` - Code coverage (default: OFF)
- `ENABLE_CXX11_ABI` - Use C++11 ABI (default: ON)
- `ENABLE_INTEL_MKL` - Enable Intel MKL on x86 (default: ON)
- `ENABLE_TESTS` - Build tests (default: ON)
- `ENABLE_EXAMPLES` - Build examples (default: ON)
- `ENABLE_TOOLS` - Build tools (default: OFF)

## Architecture

### Index Types

VSAG supports multiple indexing algorithms, each optimized for different use cases:

1. **HNSW** (`src/index/hnsw.cpp`) - Hierarchical Navigable Small World graph-based index
   - Best for: High-dimensional vectors, good balance of speed and accuracy
   - Supports: Dynamic updates, incremental additions, deletions

2. **HGraph** (`src/algorithm/hgraph.cpp`) - VSAG's optimized graph-based index
   - Best for: Large-scale datasets, superior performance
   - Supports: Conjugate graph optimization, feedback mechanism

3. **DiskANN** (`src/index/diskann.cpp`) - Disk-based approximate nearest neighbor search
   - Best for: Datasets too large for memory
   - Supports: Product quantization (PQ), disk-based storage

4. **IVF** (`src/algorithm/ivf.cpp`) - Inverted file index with quantization
   - Best for: Large-scale datasets with partitioning
   - Supports: Multiple partition strategies

5. **Pyramid** (`src/algorithm/pyramid.cpp`) - Multi-resolution index
   - Best for: Special use cases requiring hierarchical search

6. **SINDI** (`src/algorithm/sindi/sindi.cpp`) - Sparse vector index for maximum inner product search
   - Best for: Sparse high-dimensional vectors

7. **BruteForce** (`src/algorithm/brute_force.cpp`) - Exact search baseline
   - Best for: Small datasets, ground truth computation

### Core Components

**Factory Pattern** (`include/vsag/factory.h`)
- Entry point for creating indexes via `Factory::CreateIndex(name, parameters, allocator)`
- Index names: "hnsw", "diskann", "hgraph", "ivf", "pyramid", "fresh_hnsw", "brute_force", "sparse_index", "sindi"

**Index Interface** (`include/vsag/index.h`)
- Common API for all index types: Build, Add, Remove, KnnSearch, RangeSearch
- Serialization/deserialization via BinarySet or file streams
- Statistics and memory management methods

**Datacell Architecture** (`src/datacell/`)
- Modular storage layer for graph structures, vectors, and metadata
- Types: graph_datacell, flatten_datacell, bucket_datacell, sparse_*_datacell
- Abstraction allows swapping storage implementations

**Algorithm Layer** (`src/algorithm/`)
- Core search algorithms and graph construction logic
- SIMD-optimized distance computations (SSE, AVX, AVX512, NEON, SVE)
- Parameter validation and optimization

**Filter System** (`src/impl/filter/`, `include/vsag/filter.h`)
- Pre-filtering during search via bitsets or lambda functions
- Attribute-based filtering with expression support
- Iterator-based filtering for complex queries

**Allocator Abstraction** (`include/vsag/allocator.h`, `src/impl/allocator/`)
- Custom memory allocators for resource control
- Default, safe, and wrapper implementations

### SIMD Optimization

VSAG automatically detects and uses available SIMD instructions:
- x86: SSE, AVX, AVX2, AVX512, AVX512VPOPCNTDQ
- ARM: NEON, SVE

Force-disable specific instruction sets via CMake options (DISABLE_*_FORCE).

### Testing Architecture

Tests use Catch2 framework and are organized as:
- Algorithm tests: `src/algorithm/*_test.cpp`
- Index tests: `src/index/*_test.cpp`
- Functional tests: `tests/test_*.cpp`
- Test fixtures: `tests/fixtures/`

Test naming convention uses Catch2 tags: `TEST_CASE("description", "[tag]")`
Daily/long-running tests use `[daily]` tag and are skipped in CI.

## Python Bindings

**Location**: `python_bindings/binding.cpp`
- Built with pybind11
- Package: `python/pyvsag/`
- Examples: `examples/python/`

Build wheels using `make pyvsag` or use cibuildwheel for multiple platforms.

## Code Style

- Follows Google C++ Style Guide with modifications:
  - 4-space indentation
  - `.cpp` file extension
  - 100-character line length
- Format with: `make fmt` (uses clang-format-13+)
- Lint with: `make lint` (uses clang-tidy)

## Development Workflow

1. **Making Changes**
   - Build with: `make debug`
   - Run relevant tests: `make test CASE="[specific-test]"`
   - Format code: `make fmt`
   - Ensure code coverage >= 90%: `make cov`

2. **Testing**
   - Always run ASAN builds for memory issues: `make test_asan`
   - For concurrency changes, run TSAN: `make test_tsan`
   - Check specific components using test filters

3. **Adding New Index Types**
   - Implement Index interface from `include/vsag/index.h`
   - Add factory registration in factory implementation
   - Create parameter validation class
   - Add comprehensive tests following existing patterns
   - Update examples in `examples/cpp/`

4. **Performance Considerations**
   - Use SIMD utilities from `src/simd/` for distance computations
   - Profile with tools built via `ENABLE_TOOLS=ON`
   - Consider memory allocator impact for large-scale operations
   - Test with ann-benchmarks datasets (download via `scripts/download_annbench_datasets.sh`)

## Important Paths

- Public headers: `include/vsag/`
- Index implementations: `src/index/`
- Algorithm implementations: `src/algorithm/`
- Storage layer: `src/datacell/`
- Tests: `tests/` and `src/*/` (*_test.cpp files)
- Examples: `examples/cpp/` and `examples/python/`
- Third-party deps: `extern/` (managed via CMake ExternalProject)
- Build output: `build/` (debug) or `build-release/` (release)

## Dependencies

Major external dependencies (auto-fetched by CMake):
- nlohmann/json - JSON parsing
- spdlog/fmt - Logging and formatting
- Catch2 - Testing framework
- Boost - Various utilities
- OpenBLAS or Intel MKL - BLAS operations
- DiskANN - Disk-based ANN functionality
- pybind11 - Python bindings

Install system dependencies:
- Ubuntu: `./scripts/deps/install_deps_ubuntu.sh`
- CentOS: `./scripts/deps/install_deps_centos.sh`

## Troubleshooting

**Build Issues**
- Ensure GCC >= 9.4.0 or Clang >= 13.0.0
- Check CMake >= 3.18.0
- Try clean rebuild: `make clean && make debug`

**ASAN/TSAN Issues**
- ASAN and TSAN cannot be enabled together
- TSAN may report false positives in OpenMP (suppressed via `.tsan-suppressions` or environment variables)

**Python Wheel Issues**
- Ensure correct Python version: `make pyvsag PY_VERSION=X.Y`
- Check ABI compatibility: `scripts/release/check-cpp-abi.sh`

## CI/CD Notes

- CircleCI configuration handles multi-platform builds
- Code coverage uploaded to Codecov
- Distribution builds test both pre-C++11 and C++11 ABIs
- Python wheels built via cibuildwheel for manylinux2014

## DCO Requirement

All commits must include `Signed-off-by` line:
```bash
git commit -s -m "Your commit message"
```
