## run
```bash
docker run --rm -it --device /dev/dri -v "$PWD/models:/app/models:ro" --entrypoint "/bin/bash" ghcr.io/ggml-org/llama.cpp:full-vulkan-v1.1.1
```


## bench a small model
```bash
/app/llama-bench -m "models/qwen2.5-1.5b-instruct-q4_k_m.gguf"
# warp size: 64 | shared memory: 65536
# | model                          | ngl |            test |                  t/s |
# | ------------------------------ | --: | --------------: | -------------------: |
# | qwen2 1.5B Q4_K - Medium       |  -1 |           pp512 |        412.76 ± 2.34 |
# | qwen2 1.5B Q4_K - Medium       |  -1 |           tg128 |         36.00 ± 0.00 |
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


## bench 50
```bash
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

## How to read the output
> - `pp512` is prompt processing: how fast it reads your prompt, in tokens per second.
> - `tg128` is text generation: how fast it writes the answer. This is the speed you feel in a chat.
> - `t/s` is the average of the 5 runs, followed by ± and how much the runs varied.
> - `-t 6,12` gives one row for each thread count, so you can see whether 12 threads beat 6.



## bench (CPU vs GPU)
```bash
# CPU only
/app/llama-bench -m "models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf" -dev none -ngl 0 -t 6,12 -p 512 -n 128 -r 5

# every layer on the GPU
/app/llama-bench -m "models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf" -dev Vulkan0 -ngl 99 -t 6 -p 512 -n 128 -r 5

```
