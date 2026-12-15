# IPAdapter Flux · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply IPAdapter Flux Model](#node-1) | `ApplyIPAdapterFlux` | 6 / 0 | `MODEL` |
| [Apply IPAdapter Flux Model (Advanced)](#node-2) | `ApplyIPAdapterFluxAdvanced` | 8 / 0 | `MODEL` |
| [Load IPAdapter Flux Model](#node-3) | `IPAdapterFluxLoader` | 3 / 0 | `IP_ADAPTER_FLUX_INSTANTX` |
| [Load IPAdapter Flux Model (Advanced)](#node-4) | `IPAdapterFluxLoaderAdvanced` | 3 / 0 | `IP_ADAPTER_FLUX_INSTANTX` |

<a name="node-1"></a>

### Apply IPAdapter Flux Model

Workflow ID `ApplyIPAdapterFlux` · Menu `InstantXNodes`

![Apply IPAdapter Flux Model · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter_flux` | `IP_ADAPTER_FLUX_INSTANTX` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1.0 to 5.0 |
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-2"></a>

### Apply IPAdapter Flux Model (Advanced)

Workflow ID `ApplyIPAdapterFluxAdvanced` · Menu `InstantXNodes`

![Apply IPAdapter Flux Model (Advanced) · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter_flux` | `IP_ADAPTER_FLUX_INSTANTX` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight_start` | `FLOAT` | -1.0 to 5.0 |
| Required | `weight_end` | `FLOAT` | -1.0 to 5.0 |
| Required | `steps` | `INT` | 1 to 100 |
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-3"></a>

### Load IPAdapter Flux Model

Workflow ID `IPAdapterFluxLoader` · Menu `InstantXNodes`

![Load IPAdapter Flux Model · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ipadapter` | `COMBO` | Dropdown |
| Required | `clip_vision` | `COMBO` | Dropdown |
| Required | `provider` | `COMBO` | Dropdown |
| Output 1 | `ipadapterFlux` | `IP_ADAPTER_FLUX_INSTANTX` | — |

<a name="node-4"></a>

### Load IPAdapter Flux Model (Advanced)

Workflow ID `IPAdapterFluxLoaderAdvanced` · Menu `InstantXNodes`

![Load IPAdapter Flux Model (Advanced) · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ipadapter` | `COMBO` | Dropdown |
| Required | `clip_vision` | `COMBO` | Dropdown |
| Required | `provider` | `COMBO` | Dropdown |
| Output 1 | `ipadapterFlux` | `IP_ADAPTER_FLUX_INSTANTX` | — |

[Node index](nodes.md)
