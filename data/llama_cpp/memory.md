## memory
> on the CPU, `--no-repack` saves 3 GB at the same speed
```bash
# RssAnon 3.21 -> 0.30 GiB, same speed
/app/llama-cli -m "models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf" -ngl 99 --no-repack
# > explain this Dockerfile code: `FROM nginx:stable-alpine3.17-slim`
#
# [ Prompt: 59.4 t/s | Generation: 8.3 t/s ]
# [ Prompt: 65.3 t/s | Generation: 8.4 t/s ]


# not mapped: every weight in its own memory
/app/llama-cli -m "models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf" -ngl 99 -lm none
#
# [ Prompt: 65.8 t/s | Generation: 8.3 t/s ]


# the KV cache is taken in full at start
/app/llama-cli -m "models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf" -ngl 99 -c 32768
#
# [ Prompt: 66.7 t/s | Generation: 8.4 t/s ]


# q8_0 KV cache: about half of f16
/app/llama-cli -m "models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf" -ngl 99 -c 32768 -ctk q8_0 -ctv q8_0
#
# [ Prompt: 65.4 t/s | Generation: 8.3 t/s ]
```
