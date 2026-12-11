[HTTP Server](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)


## run server
```bash
/app/llama-server
# 0.00.001.556 I srv  llama_server: initializing ...
# 0.00.047.412 I cmn  common_param: common_params_print_info: verbosity = 3 (adjust with the `-lv N` CLI arg)
# 0.00.047.421 I srv  server_run_r: starting server in router mode. models will be automatically loaded on-demand
# 0.00.053.604 I srv    operator(): Available models (0):
# 0.00.053.614 I srv    operator():   no models found on the system (visit https://llama.app/models for suggestions)
# 0.00.054.301 W srv  server_setup: security: no API key is set and CORS allows all origins (see https://github.com/ggml-org/llama.cpp/pull/25655)
# 0.00.054.323 W srv  server_setup: security: router mode enabled - do not expose to untrusted environments
# 0.00.056.247 I srv  server_on_li: listening on http://127.0.0.1:9931
```
