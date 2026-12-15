# IPAdapter Flux

[简体中文](README.md) · English

## About

Guide FLUX with an image reference. Load the adapter once and vary its weight to compare how much visual detail carries over.

**Features**

- Select adapter weights, vision encoder, and execution provider separately
- Control reference strength with `weight`
- Limit guidance to a sampling interval with `start_percent` and `end_percent`

<details>
<summary>Supported options for common parameters</summary>

- [Load IPAdapter Flux Model](docs-en/ports-01.md#node-3) · `provider`  
  `cuda` · `cpu` · `mps`

</details>

<a name="catalog"></a>

[Browse all 4 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Compare reference image weights</summary>

Nodes · [Load IPAdapter Flux Model](docs-en/ports-01.md#node-3) · [Apply IPAdapter Flux Model](docs-en/ports-01.md#node-1)

![Compare reference image weights (Chinese diagram)](docs-cn/art/workflow.svg)

![Load IPAdapter Flux Model wiring diagram](docs-cn/art/node-003.svg)

</details>

## ComfyUI workflow

Start with [Load IPAdapter Flux Model](docs-en/ports-01.md#node-3).

1. Load the image adapter.
2. Connect the reference image.
3. Set the adapter weight.
4. Sample and compare visual styles.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-ipadapter-flux-offline@1.0.7 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Apply IPAdapter Flux Model`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
