# dory2-cuda-build

Build instructions only: a manually started GitHub Actions workflow that compiles [`shan18/llama.cpp`](https://github.com/shan18/llama.cpp/tree/nemotron-academia) (branch `nemotron-academia`, commit `98738892f86939ae07284cf42bee617f5e3fa748`) for Windows x64 with CUDA 13.5, for RTX 50-series (Blackwell) GPUs.

That is the revision named on NVIDIA's [Dory2.0 4B NVFP4-GGUF model card](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-NVFP4-GGUF), for use until [ggml-org/llama.cpp#32766](https://github.com/ggml-org/llama.cpp/pull/32766) is merged. The source is not modified. This is a personal build with no support or warranty. llama.cpp is MIT licensed.
