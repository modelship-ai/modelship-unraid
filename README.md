# modelship-unraid

Unraid Docker templates for [modelship](https://github.com/modelship-ai/modelship), a self-hosted, OpenAI-compatible inference server: chat and reasoning models, embeddings, speech-to-text, text-to-speech and image generation.

This repo holds only the template XML files. The application lives in the [modelship](https://github.com/modelship-ai/modelship) repo.

## 1. Pick a template

| Template | Image | For |
| --- | --- | --- |
| `modelship-cuda` | `ghcr.io/modelship-ai/modelship:latest-cuda` | NVIDIA GPU. Needs the NVIDIA Driver plugin and NVIDIA Container Toolkit on Unraid. |
| `modelship-vulkan` | `ghcr.io/modelship-ai/modelship:latest-vulkan` | AMD or Intel GPU. The GPU's driver must be loaded on the host so `/dev/dri` exists, for example through the Radeon TOP or Intel GPU TOP plugin. llama.cpp and stable-diffusion.cpp run on the GPU; vLLM and Diffusers don't. |
| `modelship-cpu` | `ghcr.io/modelship-ai/modelship:latest-cpu` | Any box, no GPU. |

Don't use the plain `:latest` image: it is the thin coordinator image and has no compute.

## 2. Install the template

Unraid has no field for a template repository URL any more, so you copy the XML file onto the box yourself. The files are at `https://raw.githubusercontent.com/modelship-ai/modelship-unraid/main/templates/<template>.xml`.

**Plain Docker:** save the file into `/boot/config/plugins/dockerMan/templates-user/` (keep its name), then open the Docker tab → **Add Container** → pick the template from the **Template** dropdown.

**Community Applications:** save it into `/boot/config/plugins/community.applications/private/<your-username>/` instead. It then shows up under Apps, tagged "Private".

Both are local to your box. Plain Docker is the simpler of the two and the one to use if you edit the container later (see [Troubleshooting](#troubleshooting)).

## 3. Choose your models

A fresh install runs `start` and nothing else. The API is up but serves no models: `curl http://<unraid-ip>:8000/modelship/v1/models` returns an empty list. You add models in **Post Arguments** (edit the container, toggle **Advanced View**), either on the command line or from a file.

### On the command line

```
start --model lmstudio-community/Qwen3-8B-GGUF:'*Q4_K_M.gguf' --model.loader llama_server --model.usecase generate
```

- On `modelship-cuda` and `modelship-vulkan`, add `--model.num-gpus 1` to the end, or the model runs on the CPU.
- Each `--model.<key>` flag sets a key of the model before it, at any depth, for example `--model.llama-server-config.n-ctx 8192`.
- Repeat `--model`, each with its own flags, to run several models.
- The weights download into the Data folder on first start, so the first start is slow. Watch the container log.

### From a file

Put `models.yaml` in the **Config Folder** (default `/mnt/user/appdata/modelship/config/`) and set **Post Arguments** to:

```
start --config /modelship/config/models.yaml
```

The same model as a file:

```yaml
models:
  - name: qwen3-8b
    model: "lmstudio-community/Qwen3-8B-GGUF:*Q4_K_M.gguf"
    usecase: generate
    loader: llama_server
    num_gpus: 1   # GPU templates only
```

`--model` and `--config` can't be mixed. The full reference is [docs/model-configuration.md](https://github.com/modelship-ai/modelship/blob/main/docs/model-configuration.md), and [config/examples/](https://github.com/modelship-ai/modelship/tree/main/config/examples) has working files for every backend.

## vLLM and Diffusers

The images carry llama.cpp, stable-diffusion.cpp, whisper.cpp and sherpa-onnx. vLLM and Diffusers are installed when you ask for them: set `MSHIP_EXTRA_LOADERS` to `vllm`, `diffusers` (cuda only) or both, comma-separated. The first start downloads them into the Data folder, several GB for vLLM on cuda; later starts find them there and start at once. A loader stays installed when you take it out of the variable; delete its folder under `node-cache/envs/` in the Data folder to remove it.

Two containers of the same template on different modelship versions must not share a Data folder: each would update the other's loaders to its own version.

## Secrets

A config never holds a token. A model's MCP server refers to one by name, `authorization: {secret: ha_mcp_token}`, and the value goes in `secrets.yaml` in the Config Folder:

```yaml
# /mnt/user/appdata/modelship/config/secrets.yaml
ha_mcp_token: "<token>"
```

The template's `MSHIP_SECRETS_FILE` already points at that file. Quote a value that YAML could read as a number. The file is read again whenever it changes, so adding a secret needs no restart. A deploy that names a secret the file lacks fails with `unknown secret`.

Needs modelship 0.13.0 or newer. If you installed the template before that, add the variable to your container yourself: `MSHIP_SECRETS_FILE=/modelship/config/secrets.yaml`.

## Updating an older container

Unraid doesn't apply a template's changes to a container you already have. A container installed before the Data folder existed has a **Model Cache** path at `/.cache`, which the image no longer reads. Edit the container: remove Model Cache, add a Path with container path `/data` and host path `/mnt/user/appdata/modelship`, and add a Variable `MSHIP_EXTRA_LOADERS` if you run vLLM or Diffusers. The weights you already have are in `/mnt/user/appdata/modelship/cache`, which the new path finds at `/data/cache`.

## Settings

| Setting | Shown | What it does |
| --- | --- | --- |
| WebUI Port (8000) | always | The OpenAI-compatible API. |
| Config Folder | always | Holds `models.yaml` and `secrets.yaml`. Optional. |
| Data | always | Downloaded weights (`cache/`), compiled kernels and the loaders `MSHIP_EXTRA_LOADERS` installs (`node-cache/`). Keep it outside the container so they survive updates. |
| `MSHIP_EXTRA_LOADERS` | always | The loaders to install at start, see [vLLM and Diffusers](#vllm-and-diffusers). |
| `HF_TOKEN` | always | Only for gated Hugging Face models. |
| Metrics Port (8079), `MSHIP_METRICS` | advanced | Prometheus metrics. |
| `MSHIP_LOG_LEVEL` | advanced | `TRACE`, `DEBUG`, `INFO` or `WARNING`. |
| `MSHIP_SECRETS_FILE` | advanced | Path of the secrets file, see [Secrets](#secrets). |
| `NVIDIA_VISIBLE_DEVICES`, `NVIDIA_DRIVER_CAPABILITIES` | advanced, `cuda` only | Which GPUs the container sees. |

Cluster options (gateway name, state store, worker nodes, tracing, dashboard and so on) are left out because a single container doesn't need them. You can add any of them as an extra Variable.

### Shared memory

**Extra Parameters** sets `--shm-size=8g`, the memory Ray uses to pass data between models. For bigger or more models, raise it to about 30% of the RAM you want modelship to have. On a box with little free RAM, keep it low: a value far above what the host has isn't an error at start, but real use of it ends in an out-of-memory kill.

## No authentication

modelship has no API keys. Anyone who can reach the API port can use it, so keep it on a trusted network or put an authenticating reverse proxy in front.

## Troubleshooting

**Edits to the container "don't stick".** Unraid's Edit form often shows stale values after you click Apply, even though the change was saved. Check the running container instead:

```sh
docker inspect modelship --format '{{range .Config.Env}}{{println .}}{{end}}'
```

If it shows your value, the edit worked: hard-refresh the page (Ctrl+Shift+R). If it doesn't, two things can revert a container:

- A container installed from a Community Applications "Private" template can have the source template merged back over your edits, which brings back variables you deleted. Reinstall it as plain Docker.
- A leftover `my-*.xml` in `templates-user/` from an earlier install can shadow the container you're editing. Keep only the ones for containers that exist (`docker ps -a`). `templates-user/my-<name>.xml` is the live container's config; deleting it orphans the container.

**`unrecognized arguments: --loader …`.** Post Arguments from before modelship 0.12.0 use the old flags. Put `model.` in front of each model setting, after the `--model` it belongs to: `--loader` becomes `--model.loader`, `--num-gpus` becomes `--model.num-gpus`, and so on. `--no-preflight` becomes `--model.preflight false`.

## Icon

The templates use [`icon.png`](icon.png). Unraid doesn't render SVG icons, so `icon.svg` is only the source design.

## License

Apache 2.0, matching [modelship](https://github.com/modelship-ai/modelship).
