## run
```bash
docker run --rm -it --device /dev/dri -v "$PWD/models:/app/models:ro" --entrypoint "/bin/bash" ghcr.io/ggml-org/llama.cpp:full-vulkan-v1.1.1
```

## How to read the output
> - `pp512` is prompt processing: how fast it reads your prompt, in tokens per second.
> - `tg128` is text generation: how fast it writes the answer. This is the speed you feel in a chat.
> - `t/s` is the average of the 5 runs, followed by ± and how much the runs varied.
> - `-t 6,12` gives one row for each thread count, so you can see whether 12 threads beat 6.


## bench a `1B` model
```bash
/app/llama-bench -m "models/qwen2.5-1.5b-instruct-q4_k_m.gguf"
# | model                          |       size |     params | backend    | ngl |            test |                  t/s |
# | ------------------------------ | ---------: | ---------: | ---------- | --: | --------------: | -------------------: |
# | qwen2 1.5B Q4_K - Medium       |   1.04 GiB |     1.78 B | Vulkan     |  -1 |           pp512 |        407.71 ± 1.19 |
# | qwen2 1.5B Q4_K - Medium       |   1.04 GiB |     1.78 B | Vulkan     |  -1 |           tg128 |         34.76 ± 0.50 |
```


## bench CPU only
CPU only, with 6 threads and then 12
```bash
/app/llama-bench -m "models/qwen2.5-1.5b-instruct-q4_k_m.gguf" -dev none -ngl 0 -t 6,12
# | model                          | ngl | threads | dev          |            test |                  t/s |
# | ------------------------------ | --: | ------: | ------------ | --------------: | -------------------: |
# | qwen2 1.5B Q4_K - Medium       |   0 |       6 | none         |           pp512 |        124.37 ± 0.76 |
# | qwen2 1.5B Q4_K - Medium       |   0 |       6 | none         |           tg128 |         33.82 ± 0.40 |
# | qwen2 1.5B Q4_K - Medium       |   0 |      12 | none         |           pp512 |        157.02 ± 2.18 |
# | qwen2 1.5B Q4_K - Medium       |   0 |      12 | none         |           tg128 |         29.23 ± 2.76 |
```


## bench GPU
every layer on the GPU
```bash
/app/llama-bench -m "models/qwen2.5-1.5b-instruct-q4_k_m.gguf" -dev Vulkan0 -ngl 99
# | model                          | ngl | dev          |            test |                  t/s |
# | ------------------------------ | --: | ------------ | --------------: | -------------------: |
# | qwen2 1.5B Q4_K - Medium       |  99 | Vulkan0      |           pp512 |        412.41 ± 1.05 |
# | qwen2 1.5B Q4_K - Medium       |  99 | Vulkan0      |           tg128 |         35.70 ± 0.29 |
```


## bench 18
```bash
/app/llama-bench -m "models/qwen2.5-1.5b-instruct-q4_k_m.gguf" -dev Vulkan0 -ngl 18 -t 3,6,12
# | model                          | ngl | threads | dev          |            test |                  t/s |
# | ------------------------------ | --: | ------: | ------------ | --------------: | -------------------: |
# | qwen2 1.5B Q4_K - Medium       |  18 |       3 | Vulkan0      |           pp512 |        384.86 ± 9.11 |
# | qwen2 1.5B Q4_K - Medium       |  18 |       3 | Vulkan0      |           tg128 |         31.70 ± 0.32 |
# | qwen2 1.5B Q4_K - Medium       |  18 |       6 | Vulkan0      |           pp512 |        373.57 ± 9.19 |
# | qwen2 1.5B Q4_K - Medium       |  18 |       6 | Vulkan0      |           tg128 |         30.53 ± 0.73 |
# | qwen2 1.5B Q4_K - Medium       |  18 |      12 | Vulkan0      |           pp512 |       347.01 ± 12.64 |
# | qwen2 1.5B Q4_K - Medium       |  18 |      12 | Vulkan0      |           tg128 |         29.40 ± 0.37 |



/app/llama-bench -m "models/qwen2.5-1.5b-instruct-q4_k_m.gguf" -dev Vulkan0 -ngl 50 -t 3,6,12
# | model                          | ngl | threads | dev          |            test |                  t/s |
# | ------------------------------ | --: | ------: | ------------ | --------------: | -------------------: |
# | qwen2 1.5B Q4_K - Medium       |  50 |       3 | Vulkan0      |           pp512 |        411.84 ± 2.95 |
# | qwen2 1.5B Q4_K - Medium       |  50 |       3 | Vulkan0      |           tg128 |         35.02 ± 0.74 |
# | qwen2 1.5B Q4_K - Medium       |  50 |       6 | Vulkan0      |           pp512 |        406.16 ± 0.50 |
# | qwen2 1.5B Q4_K - Medium       |  50 |       6 | Vulkan0      |           tg128 |         35.70 ± 0.09 |
# | qwen2 1.5B Q4_K - Medium       |  50 |      12 | Vulkan0      |           pp512 |        400.35 ± 1.62 |
# | qwen2 1.5B Q4_K - Medium       |  50 |      12 | Vulkan0      |           tg128 |         35.53 ± 0.07 |
```


## bench a `8B` model
```bash
/app/llama-bench -m "models/Qwen3-8B-Q8_0.gguf"
# | model                          | ngl |            test |                  t/s |
# | ------------------------------ | --: | --------------: | -------------------: |
# | qwen3 8B Q8_0                  |  -1 |           pp512 |         81.21 ± 0.60 |
# | qwen3 8B Q8_0                  |  -1 |           tg128 |          4.76 ± 0.04 |
```


## bench large CPU only
CPU only, with 6 threads and then 12
```bash
/app/llama-bench -m "models/Qwen3-8B-Q8_0.gguf" -dev none -ngl 0 -t 6,12
# | model                          | ngl | threads | dev          |            test |                  t/s |
# | ------------------------------ | --: | ------: | ------------ | --------------: | -------------------: |
# | qwen3 8B Q8_0                  |   0 |       6 | none         |           pp512 |         16.39 ± 0.71 |
# | qwen3 8B Q8_0                  |   0 |       6 | none         |           tg128 |          4.34 ± 0.18 |
# | qwen3 8B Q8_0                  |   0 |      12 | none         |           pp512 |         21.10 ± 0.43 |
# | qwen3 8B Q8_0                  |   0 |      12 | none         |           tg128 |          4.13 ± 0.14 |
```


## bench large GPU
every layer on the GPU
```bash
/app/llama-bench -m "models/Qwen3-8B-Q8_0.gguf" -dev Vulkan0 -ngl 99
# | model                          | ngl | dev          |            test |                  t/s |
# | ------------------------------ | --: | ------------ | --------------: | -------------------: |
# | qwen3 8B Q8_0                  |  99 | Vulkan0      |           pp512 |         79.95 ± 1.75 |
# | qwen3 8B Q8_0                  |  99 | Vulkan0      |           tg128 |          4.75 ± 0.02 |
```


## bench large 18
half of the 36 layers on the GPU, the rest on the CPU
```bash
/app/llama-bench -m "models/Qwen3-8B-Q8_0.gguf" -dev Vulkan0 -ngl 18 -t 3,6,12
# | model                          | ngl | threads | dev          |            test |                  t/s |
# | ------------------------------ | --: | ------: | ------------ | --------------: | -------------------: |
# | qwen3 8B Q8_0                  |  18 |       3 | Vulkan0      |           pp512 |         76.02 ± 0.94 |
# | qwen3 8B Q8_0                  |  18 |       3 | Vulkan0      |           tg128 |          4.17 ± 0.04 |
# | qwen3 8B Q8_0                  |  18 |       6 | Vulkan0      |           pp512 |         76.67 ± 0.64 |
# | qwen3 8B Q8_0                  |  18 |       6 | Vulkan0      |           tg128 |          4.29 ± 0.01 |
# | qwen3 8B Q8_0                  |  18 |      12 | Vulkan0      |           pp512 |         72.93 ± 1.56 |
# | qwen3 8B Q8_0                  |  18 |      12 | Vulkan0      |           tg128 |          3.80 ± 0.33 |
```
