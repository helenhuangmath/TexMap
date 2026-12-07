# Integration methods & TexBench

## Choosing a method

In **Project your data → Integration method**, pick one of:

`TexMap axis projection` (default) · `scVI` · `scANVI` · `scGPT zero-shot` · `scGPT fine-tune` ·
`Harmony` · `Seurat`.

Only **TexMap axis projection** is implemented: kNN label and coordinate transfer in Tex-axis
space. The other six are **planned** and shown as such in the menu. Selecting one does not run
that method; it runs the axis engine, and the result says so:

```python
from texmap import integration
integration.methods_payload()["methods"]   # [{key, label, requires, implemented, ...}, ...]
res = integration.run("project_query", "scVI", counts, atlas)
res["method_requested"], res["method_used"]   # ("scVI", "texmap_axis")
res["note"]                                    # "scVI is not implemented yet; ran TexMap axis-space projection instead."
```

An unknown method or query-mode name is an error (HTTP 400 from the server).

## How a query is scaled

A reference stores its scaling in `reference_scaling.json` (per-gene mean and sd, per-axis
range). Queries are scored with it, so a cell gets the same axes and label whether it is
uploaded alone or with other cells; values outside the reference range are clipped to 0..1.
The result reports `scaling: "reference"`. A reference without that file (built by an older
version) falls back to scaling the query against itself, reports `scaling: "query"`, and adds a
warning. Cells with no marker-gene signal are labelled `unassigned` with confidence 0.

## TexBench

Click **TexBench** (top bar) for a dashboard that aggregates:

- **Cell-state projection accuracy** (leave-one-out kNN label recovery).
- **Clinical metrics** (AUROC and hazard ratio for the Exhaustion axis).
- **Integration methods** — which are implemented and which are planned.

On the synthetic demo atlas the accuracy card is labelled "synthetic demo atlas": its 100% only
shows that the generated programs are separable.

![TexBench](../figures/screenshot_texbench.png)

```bash
curl http://127.0.0.1:8000/api/texbench
```

See also: [Clinical translation](clinical-translation.md).
