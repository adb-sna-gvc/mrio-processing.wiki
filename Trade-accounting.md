[Under construction]

## Introduction

Value-added trade accounting involves decomposing export flows into distinct value-added categories. One such category, direct exports, corresponds to the textbook understanding of trade as domestic value-added flowing to and being consumed by an importer. Actual trading in the age of global value chains (GVCs) is more complicated. For example, if imported inputs are used in the production of export goods, then a portion of exports will contain foreign value-added. By identifying the value-added makeup of exports, the very definition of GVCs is made possible. 

In the framework presented here, exports are decomposed into five value-added categories: direct exports (`DAVAX`), re-exports (`REX`), reflection (`REF`), foreign value-added (`FVA`), and pure double-counting (`PDC`). This is primarily based on Borin and Mancini (2019). An alternative framework due to Wang, Wei, and Zhu (2018) that has been used in ADB publications is also presented for comparison. Finally, parallelisms between this trade-based framework and the production-based framework of Wang, et al. (2017) are explored in the last section. 

## The framework

### Derivation

| Term | Formula | Description |
| ---- | ------- | ----------- |
| `DAVAX1` | $\mathbf{v}\_s \mathbf{B}^{(s)}\_{ss} \mathbf{y}_{sr}$ | DVA completed in $s$ and sent to $r$ |
| `DAVAX2` | $\mathbf{v}\_s \mathbf{B}^{(s)}\_{ss} \mathbf{A}\_{sr} \mathbf{B}^d\_{rr} \mathbf{y}\_{rr}$ | DVA in intermediates sent to, completed by, and absorbed in $r$ |
| `REX1` | $\mathbf{v}\_s \mathbf{B}^{(s)}\_{ss} \mathbf{A}\_{sr} \mathbf{B}^d_{rr} \sum_{u \neq r,s} \mathbf{y}\_{ru}$ | DVA in intermediates sent to and completed by $r$ then exported to third economy |
| `REX2` | $\mathbf{v}\_s \mathbf{B}^{(s)}\_{ss} \mathbf{A}\_{sr} \mathbf{B}^d_{rr} \sum_{u \neq r,s} \mathbf{A}\_{ru} \sum_k \sum_{\ell \neq s,r} \mathbf{B}\_{uk} \mathbf{y}\_{k\ell}$ | DVA in intermediates sent to and re-exported by $r$ and eventually absorbed in third economy |
| `REX3` | $\mathbf{v}\_s \mathbf{B}^{(s)}\_{ss} \mathbf{A}\_{sr} \mathbf{B}^d_{rr} \sum_{u \neq r,s} \mathbf{A}\_{ru} \sum_k \mathbf{B}\_{uk} \mathbf{y}\_{kr}$ | DVA in intermediates sent to and re-exported by $r$ and eventually absorbed in $r$ |
| `REF1` | $\mathbf{v}\_s \mathbf{B}^{(s)}\_{ss} \mathbf{A}\_{sr} \mathbf{B}^d_{rr} \mathbf{y}\_{rs}$ | DVA in intermediates sent to and completed by $r$ then exported to $s$ |
| `REF2` | $\mathbf{v}\_s \mathbf{B}^{(s)}\_{ss} \mathbf{A}\_{sr} \mathbf{B}^d_{rr} \sum_{u \neq r} \mathbf{A}\_{ru} \sum_k \mathbf{B}\_{uk} \mathbf{y}\_{ks}$ | DVA in intermediates sent to and re-exported by $r$ and eventually absorbed in $s$ |
| `FVA` | $\sum_{t \neq s} \mathbf{v}\_t \mathbf{B}^{(s)}\_{ts} \mathbf{e}\_{sr}$ | FVA in gross exports |
| `PDC1` | $\mathbf{v}\_s \mathbf{B}^{(s)}\_{ss} \sum_{s \neq u} \mathbf{A}\_{su} \mathbf{B}\_{us} \mathbf{e}\_{sr}$ | PDC of domestic origin |
| `PDC2` | $\sum_{t \neq s} \mathbf{v}\_t \mathbf{B}^{(s)}\_{ts} \sum_{s \neq u} \mathbf{A}\_{su} \mathbf{B}\_{us} \mathbf{e}\_{sr}$ | PDC of foreign origin |

### Implementation in Python

[`trade-accounting.ipynb`](https://github.com/adb-sna-gvc/mrio-processing/blob/main/codes/03-trade-accounting.ipynb)