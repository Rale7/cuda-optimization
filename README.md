# CUDA Optimization Project

This repository contains CUDA-accelerated implementations of several computational algorithms, demonstrating performance optimization techniques through GPU parallelization.

## Project Overview

This project includes optimized CUDA implementations of the following programs:

- **`gauss_laguerre`** — Gauss-Laguerre quadrature with FFT operations (uses cuFFT library)
- **`sgemm`** — Single-precision General Matrix Multiplication
- **`tpacf`** — Two-Point Angular Correlation Function

Each program compares CPU baseline performance against CUDA-accelerated GPU implementations and reports execution times along with correctness verification.

## Prerequisites

- **CUDA Toolkit** (version 11.0 or later recommended)
- **NVIDIA GPU** with compute capability 3.5+
- **GCC/G++** compiler
- **Make** build tool

## Project Structure

```
cuda-optimization/
├── gauss_laguerre/
│   ├── gauss_laguerre.cu
│   ├── makefile
│   └── run.sh
├── sgemm/
│   ├── sgemm.cu
│   ├── makefile
│   ├── run.sh
│   └── data/
│       ├── small/
│       └── medium/
├── tpacf/
│   ├── tpacf.cu
│   ├── makefile
│   ├── run.sh
│   └── data/
└── README.md
```

## Build Instructions

### Setting NVCC Path

All makefiles use the CUDA compiler (`nvcc`) located at `/usr/local/cuda/bin/nvcc` by default. If your CUDA installation is in a different location, you can override it:

```bash
# Override NVCC path globally
export CUDA_COMPILE=/path/to/your/nvcc
export CUDA_PATH=/path/to/cuda

# Or specify per-build
make CUDA_COMPILE=/path/to/your/nvcc
```

### Building Individual Programs

Navigate to each program's directory and run `make`:

```bash
# Build gauss_laguerre
cd gauss_laguerre
make

# Build sgemm
cd ../sgemm
make

# Build tpacf
cd ../tpacf
make
```

### Build Options

Each makefile supports several build options:

```bash
# Standard optimized build
make

# Clean build artifacts
make clean

# Force rebuild
make clean && make
```

### Building All Programs

From the root directory:

```bash
# Build all programs
for dir in gauss_laguerre sgemm tpacf; do
    make -C $dir
done
```

## Running Programs

Each program directory contains a `run.sh` script that executes the program with predefined test cases.

### Run Scripts

```bash
# Run gauss_laguerre tests
cd gauss_laguerre
./run.sh

# Run sgemm tests
cd ../sgemm
./run.sh

# Run tpacf tests
cd ../tpacf
./run.sh
```

### Manual Execution

You can also run programs manually with custom parameters:

```bash
# gauss_laguerre: <order> <lower_bound> <upper_bound> <output_prefix>
./gauss_laguerre 99 -10 10 custom_test

# sgemm: <matrix1> <matrix2_transposed> <output>
./sgemm data/small/input/matrix1.txt data/small/input/matrix2t.txt result.txt

# tpacf: (parameters depend on implementation)
./tpacf
```

## Understanding Output

Each program produces output with the following information:

### Timing Results

Programs report execution times in the following format:

```
Sequential Time: 123.45 s
Parallel Time: 12.34 s
Speedup: 10.01x
```

- **Sequential Time** — Baseline execution time on the host CPU
- **Parallel Time** — Accelerated execution time on the CUDA device
- **Speedup** — Ratio of CPU time to GPU time (higher is better)

### Correctness Verification

After execution, programs verify results by comparing CPU and GPU outputs:

```
Test: PASSED ✓
```
or
```
Test: FAILED ✗
Max error: 1.23e-05
```

- **PASSED** — GPU results match CPU results within acceptable tolerance
- **FAILED** — Discrepancy detected; maximum error is reported

### Output Files

Some programs generate output files:

- **`gauss_laguerre`** — Creates files with prefix specified (e.g., `ccn_o99_*.txt`)
- **`sgemm`** — Writes result matrix to specified output file
- **`tpacf`** — Produces correlation function data

## Troubleshooting

### Common Build Errors

**Error: `undefined reference to cufftDestroy`**
- Solution: Ensure `-lcufft` is in `LDFLAGS` (already configured in `gauss_laguerre/makefile`)

**Error: `nvcc: command not found`**
- Solution: Add CUDA bin directory to PATH or set `CUDA_COMPILE` variable:
  ```bash
  export PATH=/usr/local/cuda/bin:$PATH
  ```

**Error: Compilation warnings**
- Solution: Build with `WARNINGS=off` flag:
  ```bash
  make WARNINGS=off
  ```

### Runtime Errors

**Error: `no CUDA-capable device detected`**
- Ensure you have an NVIDIA GPU installed
- Check driver installation: `nvidia-smi`

**Error: `out of memory`**
- Reduce problem size or test with smaller datasets
- Check available GPU memory: `nvidia-smi`

## Performance Notes

- GPU speedup varies depending on problem size (larger problems show better speedup)
- Memory transfer overhead can dominate for small datasets
- Optimize GPU architecture with `-arch=sm_XX` flag matching your GPU

Check your GPU compute capability:
```bash
nvidia-smi --query-gpu=compute_cap --format=csv
```

## License

Educational project for MUPS course.

## Author

Project developed as part of MUPS (Multiprocessor Systems) coursework.
