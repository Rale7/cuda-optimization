CUDA_PATH ?= /usr/local/cuda
CUDA_COMPILE ?= /usr/local/cuda/bin/nvcc

all: sgemm.cu
	$(CUDA_COMPILE) -o sgemm sgemm.cu -I$(CUDA_PATH)/include -L$(CUDA_PATH)/lib64 -lcudart

clean:
	rm -f sgemm

.PHONY: clean