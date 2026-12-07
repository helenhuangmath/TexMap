# Multiomic & cross-species mapping

## scATAC (multiome)

Peaks are collapsed to gene activity via a peak→gene link table, then projected onto the shared
map. Enable it in the config:

```yaml
scatac:
  enabled: true
  peaks: scatac_peaks.csv
  metadata: scatac_metadata.csv
  peak_gene_links: scatac_peak_gene_links.csv
```

Running `texmap run` writes `tables/scatac_projection.csv` and adds `scATAC_query` points to the
integrated embedding.

## Bulk RNA

```yaml
bulk_rna:
  enabled: true
  expression: bulk_expression.csv
```

Bulk samples are log-normalized, scored on the Tex axes on the reference scale, and placed on
the reference by kNN in axis space (`tables/bulk_rna_projection.csv`). scATAC gene activity
goes through the same engine but is scaled within the ATAC cells, because accessibility counts
are not on the RNA scale; with only a handful of peaks per axis, treat those labels as rough.

## Cross-species

Cross-species support is **case-insensitive gene-symbol matching**: a mouse-cased query (e.g.
`Tox`, `Pdcd1`) maps onto the atlas. There is no orthologue table yet, so a mouse gene whose
symbol differs from the human one beyond case is ignored.


```python
from texmap import TexMap
from texmap.io import read_counts
tm = TexMap.from_config("examples/tex_atlas/config.yaml")
tm.project(read_counts("examples/tex_atlas/crossspecies_mouse_query.csv"), source="mouse")
```

The bundled atlas carries a `species` field, so you can color the map by species to see conserved
vs. species-specific structure.
