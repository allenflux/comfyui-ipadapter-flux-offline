# IPAdapter Flux

简体中文 · [English](README.en.md)

## 简介

把参考图的视觉特征接入 FLUX 模型。

**主要功能**

- 可单独选择 IP-Adapter 权重、视觉编码器和执行后端
- 用 `weight` 调整参考图对生成结果的影响
- 用 `start_percent` 和 `end_percent` 限定生效区间

<details>
<summary>常用参数的可选值</summary>

- [Load IPAdapter Flux Model](docs-cn/ports-01.md#node-3) · `provider`  
  `cuda` · `cpu` · `mps`

</details>

<a name="catalog"></a>

[查看全部 4 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>比较参考图的引导权重</summary>

相关节点　[Load IPAdapter Flux Model](docs-cn/ports-01.md#node-3) · [Apply IPAdapter Flux Model](docs-cn/ports-01.md#node-1)

![比较参考图的引导权重](docs-cn/art/workflow.svg)

![Load IPAdapter Flux Model 接线图](docs-cn/art/node-003.svg)

</details>

## ComfyUI 工作流

在画布上添加 [Load IPAdapter Flux Model](docs-cn/ports-01.md#node-3)。

把参考图的视觉特征传给生成模型，用权重调整参考图的影响。保留同一组提示词和采样参数，分别比较不同权重下的构图与风格。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-ipadapter-flux-offline@1.0.7 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Apply IPAdapter Flux Model`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-ipadapter-flux-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-IPAdapter-Flux](https://github.com/Shakker-Labs/ComfyUI-IPAdapter-Flux) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `8` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
