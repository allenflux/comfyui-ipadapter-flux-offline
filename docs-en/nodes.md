# IPAdapter Flux · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### InstantXNodes

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply IPAdapter Flux Model](ports-01.md#node-1) | `ApplyIPAdapterFlux` | 6 / 0 | `MODEL` |
| [Apply IPAdapter Flux Model (Advanced)](ports-01.md#node-2) | `ApplyIPAdapterFluxAdvanced` | 8 / 0 | `MODEL` |
| [Load IPAdapter Flux Model](ports-01.md#node-3) | `IPAdapterFluxLoader` | 3 / 0 | `IP_ADAPTER_FLUX_INSTANTX` |
| [Load IPAdapter Flux Model (Advanced)](ports-01.md#node-4) | `IPAdapterFluxLoaderAdvanced` | 3 / 0 | `IP_ADAPTER_FLUX_INSTANTX` |
