# llama server on mac with Qwen3-4B

Go to -> `Documents/forges/open/llama.cpp/build/bin`

Then run,

```zsh
./llama-server -ngl 99 --port 8080 --no-webui -c 2048 --log-disable --slots --parallel 1 -m ../../../models/Qwen3-4B-Q4_K_M.gguf
```
