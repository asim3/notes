## bench (CPU vs GPU)
```bash
# CPU only
/app/llama-bench -m "models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf" -dev none -ngl 0 -t 6,12 -p 512 -n 128 -r 5

# every layer on the GPU
/app/llama-bench -m "models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf" -dev Vulkan0 -ngl 99 -t 6 -p 512 -n 128 -r 5

```
