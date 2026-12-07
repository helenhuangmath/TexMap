# Regulatory networks

TexMap builds a transcription-factor → target network from Pearson co-expression among the
marker-panel genes of the reference (|r| ≥ 0.30, top 8 partners per TF). It is a correlation
network, not GENIE3 or SCENIC: an edge is called "activation" for a positive correlation and
"repression" for a negative one, and its direction only means "the TF is the source". Edges are
grouped into exhaustion programs by axis. Thirteen of the sixteen listed TFs are in the marker
panel and can appear.

![Regulatory network](../figures/screenshot_regulatory_network.png)

## In the explorer

Open **Regulatory network → Show network graph**. Nodes are colored by program; TFs are larger
and labeled; blue edges are activating, red repressive (width ∝ |correlation|). Use the
**gene focus** box to isolate one gene's regulators and targets, and **Export** to download the
network as JSON or the graph as PNG.

## Programmatically / REST

```python
from texmap import TexMap
tm = TexMap.from_config("examples/tex_atlas/config.yaml")
net = tm.regulatory_network()       # {nodes, edges, programs, ...}
tm.regulators_of("TOX")             # regulators + targets of TOX
```

```bash
curl "http://127.0.0.1:8000/api/regulatory?gene=TOX"
```

On the demo atlas this recovers, e.g., **TOX → PDCD1 / LAG3 / TIGIT / ENTPD1** (the
inhibitory-receptor program) and **TBX21 ⊣ TOX**.

!!! note
    Edges are co-expression based. Link them to ATAC accessibility and TF motifs (the
    [multiomic tutorial](multiomic-crossspecies.md)) to move from association toward
    gene→enhancer→TF mechanism.
