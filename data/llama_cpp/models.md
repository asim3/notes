[Qwen2.5 model](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct-GGUF)
[multimodal docs](https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal.md)
[TTS docs](https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal/tts.md)
[stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp)
[whisper.cpp](https://github.com/ggml-org/whisper.cpp)


## text to text
```bash
docker run --rm -it --device /dev/dri -v "$PWD/models:/app/models:ro" --entrypoint "/bin/bash" ghcr.io/ggml-org/llama.cpp:full-vulkan-v1.1.1

/app/llama-cli -m "models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf" -ngl 99
```


## text to speech
```bash
docker run --rm -it --device /dev/dri -v "$PWD/audio:/app/audio" --entrypoint "/bin/bash" ghcr.io/ggml-org/llama.cpp:full-vulkan-v1.1.1

# -hf   download the model from Hugging Face
/app/llama-tts -hf ggml-org/Qwen3-TTS-12Hz-1.7B-Base-GGUF -p "Hello world" --output "audio/hello.wav"
# Downloading mmproj-Qwen3-TTS-12Hz-1.7B-Base-Q8_0.gg… ─────────────── 100%
# Downloading Qwen3-TTS-12Hz-1.7B-Base-Q4_K_M.gguf ─────────────────── 100%
# ...
# 3.03.742.818 I generated 13 frames, 49964 bytes of WAV audio (24000 Hz)
# 3.03.742.827 I timings: prompt eval 0.21s + generation 1.51s + vocoder 1.09s = total 2.82s
# 3.03.742.828 I          output audio = 1.04s (audio time = 0.37x process time)
# 3.03.743.171 I wrote audio/hello.wav
```


## text to image
```bash
docker run --rm -it --device /dev/dri -v "$PWD/models:/sd.cpp/models:ro" -v "$PWD/imagess:/sd.cpp/images" --entrypoint "/bin/sh" ghcr.io/leejet/stable-diffusion.cpp:master-vulkan@sha256:b1ce407a1209c9de14b0a0e5850d4820ee2251746b963b1b0e1662578fbf37e6


/sd-cli --diffusion-model "models/ming_image_0.2_design-Q8_0.gguf" --llm "models/ming_image_0.2_ling_mini_2.0-Q4_K.gguf" --vae "models/ming_image_vae_bf16.safetensors" --tokenizer "models/ming-image-0.2-tokenizer.json" --backend te=cpu --mmap --attn-type off --steps 12 --cfg-scale 1.0 --sampling-method euler --vae-tiling -p "a cat on a chair" -o "images/cat.png"
# [I] vae_decode completed in 15.60 s --- executor.cpp:249
# [I] save result image 0 to 'images/cat.png' (success) --- main.cpp:480
# [I] 1/1 images saved --- main.cpp:556
```


## speech to text
```bash
docker run --rm -it --device /dev/dri -v "$PWD/models:/app/models:ro" -v "$PWD/audioo:/app/audio" --entrypoint "/bin/bash" ghcr.io/ggml-org/whisper.cpp:main-vulkan


/usr/local/bin/whisper-cli -m "models/ggml-large-v3-turbo-q8_0.bin" -f "audio/my_voice.ogg" -l en
# error: failed to read audio file 'audio/my_voice.ogg'


# -l ar   the spoken language
/usr/local/bin/whisper-cli -m "models/ggml-large-v3-turbo-q8_0.bin" -f "audio/test-najdi.mp3" -l ar
# main: processing 'audio/test-najdi.mp3' (2.9 sec), lang = ar, task = transcribe
# [00:00:00.000 --> 00:00:02.760]   يا هلا والله يا عبد الله عساك بخير
# whisper_print_timings:    total time =  3976.99 ms
```


## image to text
```bash
# download the vision part of Qwen3-VL 4B
curl -L --output-dir models -O "https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct-GGUF/resolve/main/mmproj-Qwen3VL-4B-Instruct-Q8_0.gguf"


docker run --rm -it --device /dev/dri -v "$PWD/models:/app/models:ro" -v "$PWD/images:/app/images:ro" --entrypoint "/bin/bash" ghcr.io/ggml-org/llama.cpp:full-vulkan-v1.1.1


# in the chat: /image images/cat.png, then ask about it
/app/llama-mtmd-cli -m "models/Qwen3VL-4B-Instruct-Q8_0.gguf" --mmproj "models/mmproj-Qwen3VL-4B-Instruct-Q8_0.gguf" -ngl 99
```


## image to image
```bash
docker run --rm -it --device /dev/dri -v "$PWD/models:/sd.cpp/models:ro" -v "$PWD/images:/sd.cpp/images" --entrypoint "/bin/sh" ghcr.io/leejet/stable-diffusion.cpp:master-vulkan@sha256:b1ce407a1209c9de14b0a0e5850d4820ee2251746b963b1b0e1662578fbf37e6


# -r   the image to start from
/sd-cli --diffusion-model "models/flux3-image-klein-Q8_0.gguf" --llm "models/Qwen3VL-4B-Instruct-Q8_0.gguf" --vae "models/flux3-image-klein-ae.safetensors" --steps 16 --cfg-scale 1.0 --sampling-method euler --vae-tiling -r "images/cat.png" -p "make it night" -o "images/cat_night.png"
```


## text to embedding
```bash
# download Qwen3-Embedding 0.6B
curl -L --output-dir models -O "https://huggingface.co/Qwen/Qwen3-Embedding-0.6B-GGUF/resolve/main/Qwen3-Embedding-0.6B-Q8_0.gguf"


docker run --rm -it --device /dev/dri -v "$PWD/models:/app/models:ro" --entrypoint "/bin/bash" ghcr.io/ggml-org/llama.cpp:full-vulkan-v1.1.1


/app/llama-embedding -m "models/Qwen3-Embedding-0.6B-Q8_0.gguf" -p "hello"
```

> An embedding turns a text into a list of numbers. Texts with close meanings get close numbers, so search and RAG are built on it.
