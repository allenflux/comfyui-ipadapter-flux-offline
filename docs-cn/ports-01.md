# IPAdapter Flux · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Apply IPAdapter Flux Model](#node-1) | `ApplyIPAdapterFlux` | 6 / 0 | `MODEL` |
| [Apply IPAdapter Flux Model (Advanced)](#node-2) | `ApplyIPAdapterFluxAdvanced` | 8 / 0 | `MODEL` |
| [Load IPAdapter Flux Model](#node-3) | `IPAdapterFluxLoader` | 3 / 0 | `IP_ADAPTER_FLUX_INSTANTX` |
| [Load IPAdapter Flux Model (Advanced)](#node-4) | `IPAdapterFluxLoaderAdvanced` | 3 / 0 | `IP_ADAPTER_FLUX_INSTANTX` |

<a name="node-1"></a>

### Apply IPAdapter Flux Model

工作流标识 `ApplyIPAdapterFlux`　·　菜单 `InstantXNodes`

![Apply IPAdapter Flux Model · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `ipadapter_flux` | `IP_ADAPTER_FLUX_INSTANTX` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `weight` | `FLOAT` | -1.0 ～ 5.0 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-2"></a>

### Apply IPAdapter Flux Model (Advanced)

工作流标识 `ApplyIPAdapterFluxAdvanced`　·　菜单 `InstantXNodes`

![Apply IPAdapter Flux Model (Advanced) · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `ipadapter_flux` | `IP_ADAPTER_FLUX_INSTANTX` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `weight_start` | `FLOAT` | -1.0 ～ 5.0 |
| 必填 | `weight_end` | `FLOAT` | -1.0 ～ 5.0 |
| 必填 | `steps` | `INT` | 1 ～ 100 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-3"></a>

### Load IPAdapter Flux Model

工作流标识 `IPAdapterFluxLoader`　·　菜单 `InstantXNodes`

![Load IPAdapter Flux Model · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ipadapter` | `COMBO` | 下拉选项 |
| 必填 | `clip_vision` | `COMBO` | 下拉选项 |
| 必填 | `provider` | `COMBO` | 下拉选项 |
| 输出 1 | `ipadapterFlux` | `IP_ADAPTER_FLUX_INSTANTX` | — |

<a name="node-4"></a>

### Load IPAdapter Flux Model (Advanced)

工作流标识 `IPAdapterFluxLoaderAdvanced`　·　菜单 `InstantXNodes`

![Load IPAdapter Flux Model (Advanced) · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ipadapter` | `COMBO` | 下拉选项 |
| 必填 | `clip_vision` | `COMBO` | 下拉选项 |
| 必填 | `provider` | `COMBO` | 下拉选项 |
| 输出 1 | `ipadapterFlux` | `IP_ADAPTER_FLUX_INSTANTX` | — |

[返回节点索引](../README.md#catalog)
