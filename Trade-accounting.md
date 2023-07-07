[Under construction]

Value-added trade accounting involves decomposing export flows into distinct value-added categories. One such category, direct exports, corresponds to the textbook understanding of trade as domestic value-added flowing to and being consumed by an importer. Actual trading in the age of global value chains (GVCs) is more complicated. For example, if imported inputs are used in the production of export goods, then a portion of exports will contain foreign value-added. By identifying the value-added makeup of exports, the very definition of GVCs is made possible. 

In the framework presented here, exports are decomposed into five value-added categories: direct exports (`DAVAX`), re-exports (`REX`), reflection (`REF`), foreign value-added (`FVA`), and pure double-counting (`PDC`). This is primarily based on Borin and Mancini (2019). An alternative framework due to Wang, Wei, and Zhu (2018) that has been used in ADB publications is also presented for comparison. Finally, parallelisms between this trade-based framework and the production-based framework of Wang, et al. (2017) are explored in the last section. 

The notations and conventions established in [MRIO overview](https://github.com/adb-sna-gvc/mrio-processing/wiki/MRIO-overview) carry over here.

1. [The framework](#the-framework)
    - [Derivation](#derivation)
    - [Implementation in Python](#implementation-in-python)

# The framework

Early attempts to extract GVC-related quantities from exports include Hummels, Ishii, and Yi (2001) and Johnson and Noguera (2012), but it was Koopman, Wang, and Wei (2014) who first proposed a framework for exhaustively decomposing exports at the country level. An extension to the sector level by Wang, Wei and Zhu (WWZ; 2013, revised 2018) was adopted by the ADB *Key Indicators* series when it began publishing GVC statistics in 2015. Further refinements to the framework were introduced by Borin and Mancini (2019), whose approach was used in the GVC-themed 2020 edition of the World Bank's *World Development Report*. Beginning with *Key Indicators* 2021, Borin and Mancini is now also the main approach used by the ADB GVC team.

Figure 1 maps out how bilateral exports are decomposed. At the first level, exports from $s$ to $r$ are divided into those whose value-added originated domestically (DVA), those that originated from foreign sources (FVA), and those that did not originate from value-added at all. This last, called pure double-counting (PDC), occurs when value-added crosses the same border twice or more, causing it to be duplicated in trade data. DVA, in turn, is divided into those that are directly absorbed by the importer (DAVAX), those that the importer re-exports and which are eventually absorbed abroad (REX), and those that the importer re-exports and which are eventually absorbed returned to and absorbed by the original exporter $s$ (REF). These five major categories — DAVAX, REX, REF, FVA, and PDC — can each be divided into finer categories.

```mermaid
flowchart TD;
    E((("Gross exports
    from s to r"))) --> DVA["Domestic value-added
        (DVA)"]
    E --> FVA["Foreign value-added
        (FVA)"]
    E --> PDC["Pure double-counting
        (PDC)"]
    DVA --> DAVAX["Directly
        absorbed by r
        (DAVAX)"]
    DAVAX --> DAVAX1[As final goods]
    DAVAX --> DAVAX2[As intermediates]
    DVA --> REX["Re-exported by r
        (REX)"]
    DVA --> REF["Re-exported by r
        and eventually
        absorbed by s
        (REF)"]
    subgraph GVCs
        REX --> REX1["Eventually
            absorbed by r"]
        REX --> REX2["Eventually
            absorbed by
            other economies"]
        REF
        FVA
        PDC --> PDC1[Of domestic origin]
        PDC --> PDC2[Of foreign origin]
    end
```

The following shows the mathematical derivation of the framework and demonstrates how it is implemented in Python` using the ADB Multi-Regional Input–Output Database.

## Derivation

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