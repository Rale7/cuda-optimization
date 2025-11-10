CUDA_COMPILE ?= /usr/local/cuda/bin/nvcc
CUDA_PATH ?= /usr/local/cuda

CXXFLAGS ?= -O3 -std=c++17
WARN_FLAGS ?= --diag-suppress=2464

TARGET = tpacf
SRC = tpacf.cu

all: $(TARGET)

$(TARGET): $(SRC)
	$(CUDA_COMPILE) $(CXXFLAGS) $(WARN_FLAGS) $< -o $@

clean:
	rm -f $(TARGET)

.PHONY: clean