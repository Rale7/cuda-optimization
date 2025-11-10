CUDA_COMPILE ?= /usr/local/cuda/bin/nvcc
CUDA_PATH ?= /usr/local/cuda

CXXFLAGS ?= -O3 -std=c++17

LDFLAGS ?= -lcufft

WARNINGS ?= off
ifeq ($(WARNINGS),off)
	WARN_FLAGS := -diag-suppress=1650 -diag-suppress=1866 -diag-suppress=1868
else
	WARN_FLAGS :=
endif

EXTRA_FLAGS ?= 

TARGET = gauss_laguerre
SRC = gauss_laguerre.cu

all: $(TARGET)

$(TARGET): $(SRC)
	$(CUDA_COMPILE) $(CXXFLAGS) $(WARN_FLAGS) $(EXTRA_FLAGS) $< -o $@ $(LDFLAGS)

clean:
	rm -f $(TARGET)

.PHONY: clean