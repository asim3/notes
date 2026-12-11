[github repo](https://github.com/ggml-org/llama.cpp)
[docker docs](https://github.com/ggml-org/llama.cpp/blob/master/docs/docker.md)


## run CPU only
```bash
docker run --rm -it -v "$PWD/models:/app/models:ro" --entrypoint "/bin/bash" ghcr.io/ggml-org/llama.cpp:full-vulkan-v1.1.1


/app/llama-cli --version
# version: 1.1.1-dev (build 12977, commit 1579b0254)
# built with GNU 15.2.0 for Linux x86_64

/app/llama-cli --list-devices
# Available devices:
#   (none)
```


## download a model
```bash
ls -al /app/models/
# total 4
# drwxr-xr-x 2 root root   40 Dec 11 16:35 .
# drwxr-xr-x 1 root root 4096 Dec 11 16:40 ..


# download a model: 2 parts, 4.68 GB
HF=https://huggingface.co/Qwen/Qwen2.5-7B-Instruct-GGUF/resolve/main
curl -L --output-dir models -O $HF/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
curl -L --output-dir models -O $HF/qwen2.5-7b-instruct-q4_k_m-00002-of-00002.gguf


ls -al /app/models/
# total 69701424
# drwxrwxr-x 3 ubuntu ubuntu        4096 Dec 11 13:21 .
# drwxr-xr-x 1 root   root          4096 Dec 11 20:28 ..
# -rw-rw-r-- 1 ubuntu ubuntu  8709518112 Dec 11 12:40 Qwen3-8B-Q8_0.gguf
# -rw-rw-r-- 1 ubuntu ubuntu  4280406144 Dec 11 10:50 Qwen3VL-4B-Instruct-Q8_0.gguf
# -rw-rw-r-- 1 ubuntu ubuntu  8709519456 Dec 11 12:36 Qwen3VL-8B-Instruct-Q8_0.gguf
# -rw-r--r-- 1 ubuntu ubuntu  9742354752 Dec 11 13:19 flux-2-klein-9b-Q8_0.gguf
# -rw-rw-r-- 1 ubuntu ubuntu   168120878 Dec 11 12:40 flux2-klein-9b-vae.safetensors
# -rw-r--r-- 1 ubuntu ubuntu  5991726400 Dec 11 12:00 flux3-image-klein-Q8_0.gguf
# -rw-rw-r-- 1 ubuntu ubuntu   336211292 Dec 11 10:54 flux3-image-klein-ae.safetensors
# -rw-rw-r-- 1 ubuntu ubuntu   168121390 Dec 11 12:36 ideogram-4.6-vae.safetensors
# -rw-r--r-- 1 ubuntu ubuntu 10140666976 Dec 11 12:04 ideogram_4.6-Q8_0.gguf
# -rw-rw-r-- 1 ubuntu ubuntu    12210709 Dec 10 20:30 ming-image-0.2-tokenizer.json
# -rw-r--r-- 1 ubuntu ubuntu  6542476288 Dec 10 20:53 ming_image_0.2_design-Q8_0.gguf
# -rw-rw-r-- 1 ubuntu ubuntu 10518620224 Dec 10 21:21 ming_image_0.2_ling_mini_2.0-Q4_K.gguf
# -rw-rw-r-- 1 ubuntu ubuntu   253816696 Dec 10 20:30 ming_image_vae_bf16.safetensors
# -rw-rw-r-- 1 ubuntu ubuntu  1117320736 Dec 10 16:56 qwen2.5-1.5b-instruct-q4_k_m.gguf
# -rw-rw-r-- 1 ubuntu ubuntu  3993201344 Dec  5 15:55 qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
# -rw-rw-r-- 1 ubuntu ubuntu   689872288 Dec  5 15:56 qwen2.5-7b-instruct-q4_k_m-00002-of-00002.gguf
# drwxrwxr-x 7 ubuntu ubuntu        4096 Dec 11 10:00 tts
```


## chat CPU only
```bash
/app/llama-cli -m "models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf"
# Loading model...  
# ▄▄ ▄▄
# ██ ██
# ██ ██  ▀▀█▄ ███▄███▄  ▀▀█▄    ▄████ ████▄ ████▄
# ██ ██ ▄█▀██ ██ ██ ██ ▄█▀██    ██    ██ ██ ██ ██
# ██ ██ ▀█▄██ ██ ██ ██ ▀█▄██ ██ ▀████ ████▀ ████▀
#                                     ██    ██
#                                     ▀▀    ▀▀
#
# build      : b12977-1579b0254
# model      : models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
# ftype      : Q4_K - Medium
# modalities : text
#
#
# available commands:
#   /exit or Ctrl+C     stop or exit
#   /regen              regenerate the last response
#   /clear              clear the chat history
#   /read <file>        add a text file
#   /glob <pattern>     add text files using globbing pattern
#
#
# > hi
# Hello! How can I assist you today?
#
# [ Prompt: 5.4 t/s | Generation: 6.0 t/s ]
#
#
# > fetch this page google.com
# I'm sorry, but I don't have the capability to open web pages or access the internet directly. However, I can provide you with information or help you with tasks related to the content of the page if you tell me what you need or if you have any specific questions about Google or its services. Is there something particular you'd like to know or do?
#
# [ Prompt: 23.2 t/s | Generation: 8.0 t/s ]
#
#
# > /clear
# Chat history cleared.
#
#
# > /context
# It seems like you might have started to ask something but didn't complete the query. Could you please provide more details or clarify what you're looking for? For example, are you asking about a specific topic, need help with a particular task, or have a question related to a certain context?
#
# [ Prompt: 17.6 t/s | Generation: 8.0 t/s ]
#
#
# > /exit
#
#
# Exiting...
```


## run CPU & GPU
```bash
docker run --rm -it --device /dev/dri -v "$PWD/models:/app/models:ro" --entrypoint "/bin/bash" ghcr.io/ggml-org/llama.cpp:full-vulkan-v1.1.1


/app/llama-cli --list-devices
# Available devices:
#   Vulkan0: AMD Radeon Graphics (RADV RENOIR) (9757 MiB, 9410 MiB free)
```

> `Vulkan` is a cross-platform GPU computing API that allows applications
> like `llama.cpp` to use your AMD Radeon GPU for AI model inference instead 
> of relying entirely on your CPU.



## chat CPU & GPU
```bash
# -ngl 99   every layer on the GPU
/app/llama-cli -m "models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf" -ngl 99
```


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
