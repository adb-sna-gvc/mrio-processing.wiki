[Under construction]

Value-added trade accounting involves decomposing export flows into distinct value-added categories. One such category, direct exports, corresponds to the textbook understanding of trade as domestic value-added flowing to and being consumed by an importer. Actual trading in the age of global value chains (GVCs) is more complicated. For example, if imported inputs are used in the production of export goods, then a portion of exports will contain foreign value-added. By identifying the value-added makeup of exports, the very definition of GVCs is made possible. 

In the framework presented here, exports are decomposed into five value-added categories: direct exports (`DAVAX`), re-exports (`REX`), reflection (`REF`), foreign value-added (`FVA`), and pure double-counting (`PDC`). This is primarily based on Borin and Mancini (2019). Two alternative frameworks are also discussed: one is an earlier attempt at exports decomposition by Wang, Wei, and Zhu (2018) that has been used in past ADB publications; another is the production-based (as opposed to trade-based) framework of Wang, et al. (2017).

The notations and conventions established in [Input–output overview](https://github.com/adb-sna-gvc/mrio-processing/wiki/Input%E2%80%93output-overview) carry over here.

### Contents

1. [The framework](#the-framework)
    - [Derivation](#derivation)
    - [Implementation in Python](#implementation-in-python)
    - [Sector breakdowns](#sector-breakdowns)
1. [Alternative frameworks](#alternative-frameworks)
    - [WWZ decomposition](#wwz-decomposition)
    - [Value-added production accounting](#value-added-production-accounting)

# The framework

Early attempts to extract GVC-related quantities from exports include Hummels, Ishii, and Yi (2001) and Johnson and Noguera (2012), but it was Koopman, Wang, and Wei (2014) who first proposed a framework for exhaustively decomposing exports at the country level. An extension to the sector level by Wang, Wei and Zhu (WWZ; 2013, revised 2018) was adopted by the ADB *Key Indicators* series when it began publishing GVC statistics in 2015. Further refinements to the framework were introduced by Borin and Mancini (2019), whose approach was used in the GVC-themed [2020 edition](https://www.worldbank.org/en/publication/wdr2020) of the World Bank's *World Development Report*. Beginning with [*Key Indicators* 2021](https://www.adb.org/publications/key-indicators-asia-and-pacific-2021), Borin and Mancini is now also the main approach used by the ADB GVC team.

The diagram below maps out how bilateral exports are decomposed. At the first level, exports from $s$ to $r$ are divided into those whose value-added originated domestically (`DVA`), those that originated from foreign sources (`FVA`), and those that did not originate from value-added at all. This last, called pure double-counting (`PDC`), occurs when value-added crosses the same border twice or more, causing it to be duplicated in trade data. `DVA`, in turn, is divided into those that are directly absorbed by the importer (`DAVAX`), those that the importer re-exports and which are eventually absorbed abroad (`REX`), and those that the importer re-exports and which are eventually absorbed returned to and absorbed by the original exporter $s$ (`REF`). These five major categories — `DAVAX`, `REX`, `REF`, `FVA`, and `PDC` — can each be divided into finer categories.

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
    subgraph Indirect trade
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

The value-added trade accounting framework considers a pair of trading partners $s$ and $r$, with $s$ exporting the quantity $E_{sr}$ to $r$. Perform a VB decomposition of this to distinguish its value-added origins:

$$ E_{sr} = \mathbf{v}\_s \mathbf{B}\_{ss} \mathbf{e}\_{sr} + \sum_{t\neq s} \mathbf{v}\_t \mathbf{B}\_{ts} \mathbf{e}\_{sr}. $$

The value-added behind exports comes either from domestic ($s$) or foreign ($t \neq s$) sources. 

These quantities are somewhat inflated because they include value-added that cross the border between $s$ and $r$ more than once. For example, $s$ might send goods to $r$, who processes them and sends them back to $s$, who processes them further and sends them again to $r$. When decomposing the value-added makeup of $s$'s cumulative exports to $r$, one finds that some $s$ value-added was counted twice. Such pure double-counting (`PDC`) is indicative of deep production-sharing arrangements and must be classified separately.

The Borin and Mancini (2019) methodology for doing so first defines $\mathbf{A}^{(s)}$ as the matrix $\mathbf{A}$ with all $\mathbf{A}\_{su}$, $s \neq u$, set to zero. This depicts the pattern of global input use if economy $s$ did not export any intermediates. Using the three-economy, two-sector example,

$$
\mathbf{A}^{(C)} =
    \begin{bmatrix}
      \mathbf{A}\_{CC} & 0               & 0               \\
      \mathbf{A}\_{JC} & \mathbf{A}\_{JJ} & \mathbf{A}\_{JU} \\
      \mathbf{A}\_{UC} & \mathbf{A}\_{UJ} & \mathbf{A}\_{UU} \\
    \end{bmatrix}.
$$

Define $\mathbf{A}^s$ as the complement of $\mathbf{A}^{(s)}$ so that

$$ \mathbf{A}^{(s)} = \mathbf{A} - \mathbf{A}^s. $$

The matrix $\mathbf{B}^{(s)} \equiv (\mathbf{I} - \mathbf{A}^{(s)})^{-1}$ is a modification of the global Leontief inverse under a particular input use structure. In this case, it assumes no economy besides $s$ can use $s$ intermediate inputs, though $s$ can still use every other economy's inputs. This precludes $s$ using imported inputs embedded with its own value-added to make its exports, thereby excluding pure double-counting. Plugging this into the above will therefore give

$$ E_{sr} = \mathbf{v}\_s \mathbf{B}^{(s)}\_{ss} \mathbf{e}\_{sr} + \sum_{t\neq s} \mathbf{v}\_t \mathbf{B}^{(s)}\_{ts} \mathbf{e}\_{sr} + \text{Pure double-counting}. $$

To get an expression for PDC, write

$$ \mathbf{I} = \mathbf{B}^{(s)} (\mathbf{I} - \mathbf{A}^{(s)}), $$

which follows by definition of matrix inversion. Inserting the expression for $\mathbf{A}^{(s)}$ gives

$$
  \begin{align*}
    \mathbf{I} &= \mathbf{B}^{(s)} (\mathbf{I} - \mathbf{A} + \mathbf{A}^s) \\
               &= \mathbf{B}^{(s)} (\mathbf{I} - \mathbf{A}) + \mathbf{B}^{(s)} \mathbf{A}^s.
  \end{align*}
$$

Post-multiplying both sides by $\mathbf{B}$ gives

$$ \mathbf{B} = \mathbf{B}^{(s)} + \mathbf{B}^{(s)} \mathbf{A}^s \mathbf{B},$$

for which the $t$-th block matrix on the $s$-th column is

$$ \mathbf{B}\_{ts} = \mathbf{B}^{(s)}\_{ts} + \mathbf{B}^{(s)}\_{ts} \sum_{s \neq u} \mathbf{A}\_{su} \mathbf{B}\_{us}. $$

This may then be used on $E_{sr}$ to get

$$ E_{sr} = \underbrace{\mathbf{v}\_s \mathbf{B}^{(s)}\_{ss} \mathbf{e}\_{sr}}\_{DVA} + \underbrace{\sum_{t \neq s} \mathbf{v}\_t \mathbf{B}^{(s)}\_{ts} \mathbf{e}\_{sr}}\_{FVA} + \underbrace{\sum_t \mathbf{v}\_t \mathbf{B}^{(s)}\_{ts} \sum_{s \neq u} \mathbf{A}\_{su} \mathbf{B}\_{us} \mathbf{e}\_{sr}}\_{PDC}. $$

Domestic value-added (`DVA`) is divided into those directly absorbed by $r$ and those re-exported by $r$. Recall from [MRIO overview](https://github.com/adb-sna-gvc/mrio-processing/wiki/MRIO-overview) that exports and output can be expressed as

$$ \mathbf{e} = \mathbf{A}^f \mathbf{x} + \mathbf{y}^f $$
$$ \mathbf{x} = \mathbf{B}^d (\mathbf{y}^d + \mathbf{e} $$

Rewrite these in bilateral terms and combine to get

$$ \mathbf{e}\_{sr} = \mathbf{y}\_{sr} + \mathbf{A}\_{sr} \mathbf{B}^d\_{rr} \mathbf{y}\_{rr} + \mathbf{A}\_{sr} \mathbf{B}^d\_{rr} \mathbf{e}_{r*}. $$

This states that all exports to $r$ must be either final goods consumed by $r$ or intermediates used by $r$. Output in the latter may in turn be absorbed by $r$ or re-exported and absorbed elsewhere. Using this to expand DVA gives

$$ {DVA}\_{sr} = \mathbf{v}\_s \mathbf{B}^{(s)}\_{ss} \Big[ \mathbf{y}\_{sr} + \mathbf{A}\_{sr} \mathbf{B}^d\_{rr} \mathbf{y}\_{rr} + \mathbf{A}\_{sr} \mathbf{B}^d\_{rr} \mathbf{e}\_{r\*} \Big]. $$

The first two terms comprise exports to $r$ that are absorbed in $r$ without passing through any other border. These are termed "directly absorbed value-added exports" or `DAVAX`. Economy $r$'s re-exports, $\mathbf{A}\_{sr} \mathbf{B}^d\_{rr} \mathbf{e}\_{r\*}$, may be broken down into those that ultimately end up back in economy $s$, called "reflection" (`REF`) following Koopman, Wang, and Wei (2014), and those that end up elsewhere (`REX`). It is also helpful to extract from the latter those that are ultimately absorbed by the direct importer $r$. 

$$
  \begin{align}
    {DVA}\_{sr} &= \underbrace{\mathbf{v}\_s \mathbf{B}^{(s)}\_{ss} \Big[ \mathbf{y}\_{sr} + \mathbf{A}\_{sr} \mathbf{B}^d\_{rr} \mathbf{y}\_{rr} \Big] }\_{DAVAX} \\
     & \qquad + \underbrace{ \mathbf{v}\_s \mathbf{B}^{(s)}\_{ss} \mathbf{A}\_{sr} \mathbf{B}^d\_{rr} \Big[ \sum_{u \neq r,s} \mathbf{y}\_{ru} + \sum_{u \neq r} \mathbf{A}\_{ru} \Big( \sum_k \sum_{\ell \neq s,r} \mathbf{B}\_{uk} \mathbf{y}\_{k\ell} + \sum_k \mathbf{B}\_{uk} \mathbf{y}\_{kr} \Big) \Big]}\_{REX} \\
     & \qquad + \underbrace{\mathbf{v}\_s \mathbf{B}^{(s)}\_{ss} \mathbf{A}\_{sr} \mathbf{B}^d\_{rr} \Big[ \mathbf{y}\_{rs} + \sum_{u \neq r} \mathbf{A}\_{ru} \sum_k \mathbf{B}\_{uk} \mathbf{y}\_{ks} \Big]}\_{REF}.
  \end{align}
$$

Each term has two or more sub-terms, referred to sequentially as `DAVAX1`, `DAVAX2`, and so on. This decomposition may also be done on `FVA` but is omitted here.

These equations comprise the value-added trade accounting framework. A full description of each term is given in the table below. Overall, there are five broad categories — `DAVAX`, `REX`, `REF`, `FVA`, and `PDC` — that may be elaborated into ten finer categories. Gross exports less DAVAX comprise indirect trading, which, in Borin and Mancini's framework, is equivalent to GVC trade.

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

## Implementation in Python

The notebook [`trade-accounting.ipynb`](https://github.com/adb-sna-gvc/mrio-processing/blob/main/codes/03-trade-accounting.ipynb) uses NumPy and some [custom functions](https://github.com/adb-sna-gvc/mrio-processing/wiki/custom-functions) to implement the trade decomposition methodology outlined above. This section goes through the code step by step. First load the necessary packages:

```python
import numpy as np
import pandas as pd
from functions import subset, asvector, zeroout, diagvec, diagmat, diagrow
```

Extracting the primitive vectors and matrices of the MRIO is described [here](https://github.com/adb-sna-gvc/mrio-processing/wiki/MRIO-overview#extracting-key-values). Once that is done, the following code is executed for each `s`. First, $\mathbf{E}\_{s\*}$ and $\mathbf{B}^{(s)}$ are defined as

```python
Exports = np.sum(subset(E, s, -s), axis=0)
Bnots = np.linalg.inv(np.eye(G*N) - zeroout(A, s, -s))
```

Next, compute $\mathbf{v}\_s \mathbf{B}^{(s)}\_{ss}$ and $\sum_{t \neq s} \mathbf{v}\_t \mathbf{B}^{(s)}\_{ts}$, which are pre-multiplied to all the terms. Call them `VB_DC` and `VB_FC`, respectively.

```python
VB_DC = subset(v, s) @ subset(Bnots, s, s)
VB_FC = subset(v, -s) @ subset(Bnots, -s, s)
```

It helps to visualize the matrices to understand what is happening in the code. Consider the three-economy example. The $\mathbf{v}$ vector and $\mathbf{B}^{(s)}$ matrix are partitioned by `subset()` to get the desired operation:

$$
    \texttt{VB\\_DC} \qquad 
    \begin{bmatrix}
        \textcolor{blue}{\mathbf{v}\_C} & \mathbf{v}\_J & \mathbf{v}\_U \\
    \end{bmatrix}
    \begin{bmatrix}
        \textcolor{red}{\mathbf{B}^{(C)}\_{CC}} & \mathbf{0} & \mathbf{0} \\
        \mathbf{B}^{(C)}\_{JC} & \mathbf{B}^{(C)}\_{JJ} & \mathbf{B}^{(C)}\_{JU} \\
        \mathbf{B}^{(C)}\_{UC} & \mathbf{B}^{(C)}\_{UJ} & \mathbf{B}^{(C)}\_{UU} \\
    \end{bmatrix} = 
    \begin{bmatrix}
        \textcolor{blue}{\mathbf{v}\_C} \textcolor{red}{\mathbf{B}^{(C)}\_{CC}} \\
    \end{bmatrix}
$$

$$
    \texttt{VB\\_FC} \qquad 
    \begin{bmatrix}
        \mathbf{v}\_C & \textcolor{blue}{\mathbf{v}\_J} & \textcolor{blue}{\mathbf{v}\_U} \\
    \end{bmatrix}
    \begin{bmatrix}
        \mathbf{B}^{(C)}\_{CC} & \mathbf{0} & \mathbf{0} \\
        \textcolor{red}{\mathbf{B}^{(C)}\_{JC}} & \mathbf{B}^{(C)}\_{JJ} & \mathbf{B}^{(C)}\_{JU} \\
        \textcolor{red}{\mathbf{B}^{(C)}\_{UC}} & \mathbf{B}^{(C)}\_{UJ} & \mathbf{B}^{(C)}\_{UU} \\
    \end{bmatrix} = 
    \begin{bmatrix}
        \textcolor{blue}{\mathbf{v}\_J} \textcolor{red}{\mathbf{B}^{(J)}\_{JC}} & \textcolor{blue}{\mathbf{v}\_U} \textcolor{red}{\mathbf{B}^{(U)}\_{UC}} \\
    \end{bmatrix}
$$

The results are vectors of length $N$. 

To get `DAVAX1`, the `VB_DC` term is multiplied by $\mathbf{y}\_{sr}$ for each trading partner $r$:

$$
\begin{bmatrix}
    \textcolor{blue}{\mathbf{v}\_{C} \mathbf{B}^{(C)}\_{CC}} \\
\end{bmatrix}
\begin{bmatrix}
    \mathbf{y}\_{CC} & \textcolor{red}{\mathbf{y}\_{CJ}} & \textcolor{red}{\mathbf{y}\_{CU}} \\
    \mathbf{y}\_{JC} & \mathbf{y}\_{JJ} & \mathbf{y}\_{JU} \\
    \mathbf{y}\_{UC} & \mathbf{y}\_{UJ} & \mathbf{y}\_{UU} \\
\end{bmatrix} = 
\begin{bmatrix}
    \textcolor{blue}{\mathbf{v}\_{C} \mathbf{B}^{(C)}\_{CC}} \textcolor{red}{\mathbf{y}\_{CJ}} & 
        \textcolor{blue}{\mathbf{v}\_{C} \mathbf{B}^{(C)}\_{CC}} \textcolor{red}{\mathbf{y}\_{CU}} \\
\end{bmatrix}
$$

The result is a vector of length $G-1$ that gives the `DAVAX1` exports of $s$ to each of its trading partners. Implementing this in Python,

```python
DAVAX1 = VB_DC @ subset(Y, s, -s)
```

`DAVAX2` is obtained through the same partitioning technique:

```python
DAVAX2 = VB_DC @ subset(A, s, -s) @ subset(Bd, -s, -s) @ subset(Yd, -s, -s)
```
Visualizing,

$$
\begin{bmatrix}
    \textcolor{blue}{\mathbf{v}\_{C} \mathbf{B}^{(C)}\_{CC}} \\
\end{bmatrix}
\begin{bmatrix}
    \mathbf{A}\_{CC} & \textcolor{red}{\mathbf{A}\_{CJ}} & \textcolor{red}{\mathbf{A}\_{CU}} \\
    \mathbf{A}\_{JC} & \mathbf{A}\_{JJ} & \mathbf{A}\_{JU} \\
    \mathbf{A}\_{UC} & \mathbf{A}\_{UJ} & \mathbf{A}\_{UU} \\
\end{bmatrix}
\begin{bmatrix}
    \mathbf{B}^d\_{CC} & \mathbf{0} & \mathbf{0} \\
    \mathbf{0} & \textcolor{blue}{\mathbf{B}^d\_{JJ}} & \textcolor{blue}{\mathbf{0}} \\
    \mathbf{0} & \textcolor{blue}{\mathbf{0}} & \textcolor{blue}{\mathbf{B}^d\_{UU}} \\
\end{bmatrix}
\begin{bmatrix}
    \mathbf{y}\_{CC} & \mathbf{0} & \mathbf{0} \\
    \mathbf{0} & \textcolor{red}{\mathbf{y}\_{JJ}} & \textcolor{red}{\mathbf{0}} \\
    \mathbf{0} & \textcolor{red}{\mathbf{0}} & \textcolor{red}{\mathbf{y}\_{UU}} \\
\end{bmatrix}
$$

The `REX` and `REF` terms require a bit of maneuvering. They are all pre-multiplied by  $\mathbf{v}\_s \mathbf{B}^{(s)}\_{ss} \mathbf{A}\_{sr} \mathbf{B}^d\_{rr}$. This is straightforward to calculate and gives a $1 \times (G-1)N$ vector. The terms it is multiplied to, however, need to be rearranged to conform with this. For `REX1`, the vector $\sum_{u\neq r,s} \mathbf{y}\_{ru}$ must be broken up as follows:

$$
\begin{bmatrix}
    \sum_{u\neq C,J} \mathbf{y}\_{Ju} & 0 \\
    0 & \sum_{u\neq C,U} \mathbf{y}\_{Uu} \\
\end{bmatrix}
$$

To get this, begin with `np.sum(subset(Yf, -s, -s), axis=1)`. This must then be arranged into a "fat" diagonal matrix where vectors instead of scalars are on the diagonal:

$$
\begin{bmatrix}
    \times \\
    \times \\
    \times \\
    \times \\
\end{bmatrix} \rightarrow
\begin{bmatrix}
    \times & 0 \\
    \times & 0 \\
    0 & \times \\
    0 & \times \\
\end{bmatrix}
$$

This is done with the [`diagvec()`](https://github.com/adb-sna-gvc/mrio-processing/wiki/Custom-functions#diagvec) function. `REX1` is then computed as

```python
REX1 = VB_DC @ subset(A, s, -s) @ subset(Bd, -s, -s) @ diagvec(np.sum(subset(Yf, -s, -s), axis=1))
```

To get `REX2` and `REX3`, consider the matrix operation `subset(Af, -s, 0) @ B @ subset(Y, 0, -s)`:

$$
\begin{bmatrix}
    \mathbf{0} & \mathbf{A}\_{CJ} & \mathbf{A}\_{CU} \\
    \textcolor{blue}{\mathbf{A}\_{JC}} & \textcolor{blue}{\mathbf{0}} & \textcolor{blue}{\mathbf{A}\_{JU}} \\
    \textcolor{blue}{\mathbf{A}\_{UC}} & \textcolor{blue}{\mathbf{A}\_{UJ}} & \textcolor{blue}{\mathbf{0}} \\
\end{bmatrix}
\begin{bmatrix}
    \mathbf{B}\_{CC} & \mathbf{B}\_{CJ} & \mathbf{B}\_{CU} \\
    \mathbf{B}\_{JC} & \mathbf{B}\_{JJ} & \mathbf{B}\_{JU} \\
    \mathbf{B}\_{UC} & \mathbf{B}\_{UJ} & \mathbf{B}\_{UU} \\
\end{bmatrix}
\begin{bmatrix}
    \mathbf{y}\_{CC} & \textcolor{red}{\mathbf{y}\_{CJ}} & \textcolor{red}{\mathbf{y}\_{CU}} \\
    \mathbf{y}\_{JC} & \textcolor{red}{\mathbf{y}\_{JJ}} & \textcolor{red}{\mathbf{y}\_{JU}} \\
    \mathbf{y}\_{UC} & \textcolor{red}{\mathbf{y}\_{UJ}} & \textcolor{red}{\mathbf{y}\_{UU}} \\
\end{bmatrix} 
$$

$$
= \begin{bmatrix}
    \sum_{u \neq J} \textcolor{blue}{\mathbf{A}\_{Ju}} \sum_k \mathbf{B}\_{uk} \textcolor{red}{\mathbf{y}\_{kJ}} \& \sum_{u \neq J} \textcolor{blue}{\mathbf{A}\_{Ju}} \sum_k \mathbf{B}\_{uk} \textcolor{red}{\mathbf{y}\_{kU}} \\
    \sum_{u \neq U} \textcolor{blue}{\mathbf{A}\_{Ju}} \sum_k \mathbf{B}\_{uk} \textcolor{red}{\mathbf{y}\_{kJ}} \& \sum_{u \neq U} \textcolor{blue}{\mathbf{A}\_{Ju}} \sum_k \mathbf{B}\_{uk} \textcolor{red}{\mathbf{y}\_{kU}} \\
\end{bmatrix}
$$

Notice that the diagonals correspond to `REX3` while the off-diagonals correspond to `REX2`. The matrix can then be separated using the function [`diagmat()`](https://github.com/adb-sna-gvc/mrio-processing/wiki/Custom-functions#diagmat).

```python
REX2 = VB_DC @ subset(A, s, -s) @ subset(Bd, -s, -s) @ diagmat(subset(Af, -s, 0) @ B @ subset(Y, 0, -s), offd=True)
REX3 = VB_DC @ subset(A, s, -s) @ subset(Bd, -s, -s) @ diagmat(subset(Af, -s, 0) @ B @ subset(Y, 0, -s))
```

The `REF` terms are similar to `REX1` and are calculated using the `diagvec()` function.

```python
REF1 = VB_DC @ subset(A, s, -s) @ subset(Bd, -s, -s) @ diagvec(subset(Yf, -s, s))
REF2 = VB_DC @ subset(A, s, -s) @ subset(Bd, -s, -s) @ diagvec(subset(Af, -s, 0) @ B @ subset(Y, 0, s))
```

It remains to calculate `FVA` and the `PDC` terms. The codes for these are straightforward:

```python
FVA = VB_FC @ subset(E, s, -s)
PDC1 = VB_DC @ subset(Af, s, 0) @ subset(B, 0, s) @ subset(E, s, -s)
PDC2 = VB_FC @ subset(Af, s, 0) @ subset(B, 0, s) @ subset(E, s, -s)
```

## Sector breakdowns

The above computations give quantities at the national level. As discussed [here](https://github.com/adb-sna-gvc/mrio-processing/wiki/MRIO-overview#sector-breakdown), there are multiple ways to break aggregate figures down by sector. The two that this module focuses on are:

1. *By export sectors* (ES). Aggregate values are broken down by the sector that actually exports. This approach gives figures that are directly comparable to national accounts and balance of payments data.
1. *By origin sectors* (OS). Aggregate values are broken down by where value added originated from. Services, for example, are often not directly exported but instead are embedded in merchandise exports. This approach highlights such phenomena.

Computing these involves diagonalizing the terms $\mathbf{v}\_t \mathbf{B}^{(s)}\_{ts}$ and $\mathbf{v}\_t \mathbf{B}^{(s)}\_{ts} \sum_{s \neq u} \mathbf{A}\_{su} \mathbf{B}\_{us}$ for the export-sector breakdown and $\mathbf{v}\_t$ for the origin-sector breakdown. 

$$
\begin{align*}
  & \mathbf{e}^{ES}\_{sr} = \widehat{\mathbf{v}\_s \mathbf{B}^{(s)}\_{ss}} \mathbf{e}\_{sr} + \widehat{\mathbf{v}\_s \mathbf{B}^{(s)}\_{ss} \sum_{s \neq u} \mathbf{A}\_{su} \mathbf{B}\_{us} } \mathbf{e}\_{sr} + \widehat{\sum_{t \neq s} \mathbf{v}\_t \mathbf{B}^{(s)}\_{ts}} \mathbf{e}\_{sr} + \sum_{t \neq s} \widehat{\mathbf{v}\_t \mathbf{B}^{(s)}\_{ts} \sum_{s \neq u} \mathbf{A}\_{su} \mathbf{B}\_{us}} \mathbf{e}\_{sr} \\
  & \mathbf{e}^{OS}\_{sr} = \hat{\mathbf{v}}\_s \mathbf{B}^{(s)}\_{ss} \mathbf{e}\_{sr} + \hat{\mathbf{v}}\_s \mathbf{B}^{(s)}\_{ss} \sum_{s \neq u} \mathbf{A}\_{su} \mathbf{B}\_{us} \mathbf{e}\_{sr} + \sum_{t \neq s} \hat{\mathbf{v}}\_t \mathbf{B}^{(s)}\_{ts} \mathbf{e}\_{sr} + \sum_{t \neq s} \hat{\mathbf{v}}\_t \mathbf{B}^{(s)}\_{ts} \sum_{s \neq u} \mathbf{A}\_{su} \mathbf{B}\_{us} \mathbf{e}\_{sr}
\end{align*}
$$

The following adjustments must be made to the codes above. First, exports should no longer to summed:

```python
Exports = subset(E, s, -s)
```

For the export-sector breakdown, `VB_DC` and `VB_FC` need to be diagonalized. So too do a portion of the `PDC` terms.

```python
VB_DC = np.diag(subset(v, s) @ subset(Bnots, s, s))
VB_FC = np.diag(subset(v, -s) @ subset(Bnots, -s, s))
PDC1 = np.diag(subset(v, s) @ subset(Bnots, s, s) @ subset(Af, s, 0) @ subset(B, 0, s)) @ subset(E, s, -s)
PDC2 = np.diag(subset(v, -s) @ subset(Bnots, -s, s) @ subset(Af, s, 0) @ subset(B, 0, s)) @ subset(E, s, -s)
```

The terms will now result in $N \times (G-1)$ matrices, so we need to apply the `asvector()` function to flatten them into vectors (i.e. `Exports = asvector(Exports)`, etc.).

# Alternative frameworks

## WWZ decomposition

## Value-added production accounting

