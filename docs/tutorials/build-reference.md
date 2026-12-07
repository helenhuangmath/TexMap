# Build a reference from real data

The bundled `examples/tex_atlas` is a synthetic-but-biologically-styled demonstrator. Replace it
with a real reference using `build-reference`.

## From a CSV or .h5ad

```bash
texmap build-reference \
  --counts my_counts.csv \        # cells as rows, genes as columns (or .h5ad)
  --metadata my_meta.csv \        # optional; first column = cell id
  --label-column cell_type \      # metadata column to use as the label
  --out examples/my_atlas

texmap serve --config examples/my_atlas/config.yaml
```

`.h5ad` input requires `anndata` (`pip install anndata`). CSV input needs nothing beyond the core.

## What it produces

| File | Contents |
| --- | --- |
| `reference_embedding.csv` | 2-D layout (the `.h5ad` UMAP if it has one, else the Terminality × Exhaustion axis layout) + the six axes |
| `reference_scaling.json` | per-gene mean/sd and per-axis range, so queries are scored on the reference scale |
| `reference_markers.csv` | marker-panel expression (color-by-gene + regulatory recovery) |
| `reference_metadata.csv` | passthrough metadata incl. the label column |
| `tex_pathways.tsv` | default exhaustion programs |
| `config.yaml` | ready to `texmap serve` |

## Tips

- Find a real CD8-exhaustion dataset via the [CELLxGENE tutorial](cellxgene.md), download its
  `.h5ad`, and point `--counts` at it.
- `--label-column` names a column of the metadata file or of the `.h5ad` `obs`; if it does not
  exist the build stops. Leave the option out to use `cell_type` when present, otherwise the
  derived `tex_state`.
- For an `.h5ad`, `layers["counts"]` is used when present, `obs` supplies metadata, and
  `obsm["X_umap"]` becomes the 2-D layout. Without a UMAP the layout is computed from the Tex
  axes (an axis layout, not a UMAP).
- The generated `config.yaml` has no query, so it is for `texmap serve`. Add `input.counts`
  to run the batch pipeline on a query.
