[Under construction]

This page provides an overview of the ADB MRIO and establishes notations and conventions used in other pages. It demonstrates how the tables are converted from Excel to parquet files ([`process-mrios.ipynb`](https://github.com/adb-sna-gvc/mrio-processing/blob/main/codes/01-process-mrios.ipynb)) and how to extract key values ([`summary-table.ipynb`](https://github.com/adb-sna-gvc/mrio-processing/blob/main/codes/02-summary-table.ipynb)) using Python.

## The input–output framework

Let there be $G$ economies in the world, indexed by $r,s = 1,...,G$. Production in each economy is divided into $N$ sectors, indexed by $i,j = 1,...,N$. Production is assumed to be done in fixed proportions, also called Leontief production, so that the output of an economy-sector $(r,i)$, denoted $x_{(r,i)}$, is given by 

$$ \text{Purchases:} \qquad x_{(r,i)} = z_{(1,1),(r,i)} + z_{(1,2),(r,i)} + ... + z_{(s,j),(r,i)} + ... + z_{(G,N),(r,i)} + va_{(r,i)} $$

where $z_{(s,j),(r,i)}$ are inputs purchased by $(r,i)$ from $(s,j)$ and $va_{(r,i)}$ is $(r,i)$ value-added. One may also call $z$ "intermediate inputs" and $va$ "primary inputs". Note that variable subscripts denote flows from left to right, so that $z_{(s,j),(r,i)}$ means inputs are flowing from $(s,j)$ to $(r,i)$. An asterisk means all entities, as in $z_{(s,j),\*}$ or $z_{\*,(r,i)}$.

Output of $(r,i)$ is either consumed or used as inputs:

$$ \text{Sales:} \qquad x_{(r,i)} = z_{(r,i),(1,1)} + z_{(r,i),(1,2)} + ... + z_{(r,i),(u,i)} + ... + z_{(r,i),(G,N)} + y_{(r,i),1} + ... + y_{(r,i),u} + ... + y_{(r,i),G} $$

where $y_{(r,i),u}$ are $(r,i)$ output consumed in economy $u$. Market clearing is assumed to always hold, so the above equations are equal.

These relationships are more neatly presented in a table. For the case of three economies $\{C, J, U\}$ and two sectors $\{1,2\}$, the full table is as follows:

![](https://github.com/adb-sna-gvc/mrio-processing/blob/main/images/iotablebig.jpg)

The $GN$ equations of purchases are arranged in columns while the $GN$ equations of sales are arranged in rows. It is clear that for larger $G$ and $N$, representation in table form becomes unwieldy. One fix would be to collect economy-specific terms into matrices and vectors:

![](https://github.com/adb-sna-gvc/mrio-processing/blob/main/images/iotablesmall.jpg)

Uppercase letters in bold denote matrices while lowercase letters in bold denote vectors. These may further be collected into larger matrices and vectors: all $\mathbf{Z}\_{sr}$'s into the $GN \times GN$ matrix $\mathbf{Z}$, all $\mathbf{y}\_{sr}$'s into the $GN \times G$ matrix $\mathbf{Y}$, all $\mathbf{va}\_s$'s into the $1 \times GN$ vector $\mathbf{va}$, and all $\mathbf{x}\_s$'s into the $GN \times 1$ vector $\mathbf{x}$. The sales equation may be rewritten as

$$ \mathbf{x} = \mathbf{Z} \cdot \mathbf{i}\_{GN} + \mathbf{Y} \cdot \mathbf{i}\_G, $$

where $\mathbf{i}\_M = [1,1,...,1]'$ is a vector of 1's with length $M$ that serves to sum up $\mathbf{Z}$ and $\mathbf{Y}$ by rows. It will be useful to separately denote the vector $\mathbf{Y} \cdot \mathbf{i}\_G$ as $\mathbf{y}$, so the above can be written more simply as

$$ \mathbf{x} = \mathbf{Zi} + \mathbf{y}. $$

Gross exports are the total sales of an economy-sector to another economy. To get an expression for this, the $\mathbf{Z}$ and $\mathbf{Y}$ matrices must be split between domestic and foreign sales: 

$$
\begin{align}
 & \mathbf{Z} = \mathbf{Z}^d + \mathbf{Z}^f \\
 & \mathbf{Y} = \mathbf{Y}^d + \mathbf{Y}^f
\end{align}
$$

Visualizing this using the three-economy, two-sector example,

$$
\begin{bmatrix}
    \mathbf{Z}\_{CC} & \mathbf{Z}\_{CJ} & \mathbf{Z}\_{CU} \\
    \mathbf{Z}\_{JC} & \mathbf{Z}\_{JJ} & \mathbf{Z}\_{JU} \\
    \mathbf{Z}\_{UC} & \mathbf{Z}\_{UJ} & \mathbf{Z}\_{UU} \\
  \end{bmatrix} =
  \begin{bmatrix}
    \mathbf{Z}\_{CC} & \mathbf{0} & \mathbf{0} \\
    \mathbf{0} & \mathbf{Z}\_{JJ} & \mathbf{0} \\
    \mathbf{0} & \mathbf{0} & \mathbf{Z}\_{UU} \\
  \end{bmatrix} + 
    \begin{bmatrix}
    \mathbf{0} & \mathbf{Z}\_{CJ} & \mathbf{Z}\_{CU} \\
    \mathbf{Z}\_{JC} & \mathbf{0} & \mathbf{Z}\_{JU} \\
    \mathbf{Z}\_{UC} & \mathbf{Z}\_{UJ} & \mathbf{0} \\
  \end{bmatrix}
$$

$$
\begin{bmatrix}
    \mathbf{y}\_{CC} & \mathbf{y}\_{CJ} & \mathbf{y}\_{CU} \\
    \mathbf{y}\_{JC} & \mathbf{y}\_{JJ} & \mathbf{y}\_{JU} \\
    \mathbf{y}\_{UC} & \mathbf{y}\_{UJ} & \mathbf{y}\_{UU} \\
  \end{bmatrix} = 
  \begin{bmatrix}
    \mathbf{y}\_{CC} & \mathbf{0} & \mathbf{0} \\
    \mathbf{0} & \mathbf{y}\_{JJ} & \mathbf{0} \\
    \mathbf{0} & \mathbf{0} & \mathbf{y}\_{UU} \\
  \end{bmatrix} + 
  \begin{bmatrix}
    \mathbf{0} & \mathbf{y}\_{CJ} & \mathbf{y}\_{CU} \\
    \mathbf{y}\_{JC} & \mathbf{0} & \mathbf{y}\_{JU} \\
    \mathbf{y}\_{UC} & \mathbf{y}_{UJ} & \mathbf{0} \\
  \end{bmatrix}
$$

The exports vector is defined as

$$ \mathbf{e} \equiv \mathbf{Z}^f \cdot \mathbf{i}\_{GN} + \mathbf{Y}^f \cdot \mathbf{i}\_{G} = \mathbf{Z}^f \mathbf{i} + \mathbf{y}^f. $$

It is also useful to construct an exports matrix $\mathbf{E}$ that identifies the destinations of each economy-sector's exports. This is done by post-multiplying an aggregator matrix to the $GN \times GN$ matrix $\mathbf{Z}^f$ to turn it into a $GN \times G$ matrix. Thus,

$$ \mathbf{E} \equiv \mathbf{Z}^f \cdot (\mathbf{I}\_G \otimes \mathbf{i}\_N) + \mathbf{Y}^f, $$

where $\otimes$ denote a Kronecker product. Written out, 

$$
\begin{align*}
  \mathbf{E} & \equiv
  \begin{bmatrix}
    0 & z_{C1,J1} + z_{C1,J2} & z_{C1,U1} + z_{C1,U2} \\
    0 & z_{C2,J1} + z_{C2,J2} & z_{C2,U1} + z_{C2,U2} \\
    z_{J1,C1} + z_{J1,C2} & 0 & z_{J1,U1} + z_{J1,U2} \\
    z_{J2,C1} + z_{J2,C2} & 0 & z_{J2,U1} + z_{J2,U2} \\
    z_{U1,C1} + z_{U1,C2} & z_{U1,J1} + z_{U1,J2} & 0 \\
    z_{U2,C1} + z_{U2,C2} & z_{U2,J1} + z_{U2,J2} & 0 \\
  \end{bmatrix} + 
  \begin{bmatrix}
    0 & y_{C1,J} & y_{C1,U} \\
    0 & y_{C2,J} & y_{C2,U} \\
    y_{J1,C} & 0 & y_{J1,U} \\
    y_{J2,C} & 0 & y_{J2,U} \\
    y_{U1,C} & y_{U1,J} & 0 \\
    y_{U2,C} & y_{U2,J} & 0 \\
  \end{bmatrix} \\
  & = \begin{bmatrix}
    0 & e_{C1,J} & e_{C1,U} \\
    0 & e_{C2,J} & e_{C2,U} \\
    e_{J1,C} & 0 & e_{J1,U} \\
    e_{J2,C} & 0 & e_{J2,U} \\
    e_{U1,C} & e_{U1,J} & 0 \\
    e_{U2,C} & e_{U2,J} & 0 \\
  \end{bmatrix} = 
  \begin{bmatrix}
    \mathbf{0} & \mathbf{e}\_{CJ} & \mathbf{e}\_{CU} \\
    \mathbf{e}\_{JC} & \mathbf{0} & \mathbf{e}\_{JU} \\
    \mathbf{e}\_{UC} & \mathbf{e}\_{UJ} & \mathbf{0} \\
  \end{bmatrix}
\end{align*}
$$

The technical coefficient $a_{(s,j),(r,i)}$ is the share of inputs from $(s,j)$ in the output of $(r,i)$: $a_{(s,j),(r,i)} \equiv z_{(s,j),(r,i)}/x_{(r,i)}$. Collect all these into the $GN \times GN$ matrix of technical coefficients $\mathbf{A}$. This may be used to rewrite $\mathbf{x} = \mathbf{Zi} + \mathbf{y}$ as

$$ \mathbf{x} = \mathbf{Ax} + \mathbf{y}. $$

Solving for $\mathbf{x}$ gives 

$$ \mathbf{x} = (\mathbf{I} - \mathbf{A})^{-1} \mathbf{y} = \mathbf{By}, $$

where the $GN \times GN$ matrix $\mathbf{B}$ is called the global Leontief inverse matrix. 

## The ADB MRIO

The Asian Development Bank (ADB) Multi-Regional Input–Output (MRIO) Database is a time series of intercountry input–output tables maintained by a dedicated team in ADB. Information on cross-sectoral linkages are provided for 72 countries and economies. A residual “Rest of the world” entity is also included, allowing the table to capture the entirety of global flows.

The ADB MRIO Database is an extended version of the [World Input–Output Database, 2013 release](https://www.rug.nl/ggdc/valuechain/wiod/wiod-2013-release). Each country or economy is divided into 35 sectors, based on Table A2 of Timmer, et al. (2015). There are five final demand categories: household final consumption expenditure (FCE), non-profit institutions serving households FCE, government FCE, gross fixed capital formation, and changes in inventories.

Officially published national supply–use tables (SUTs) and/or input–output tables (IOTs) serve as benchmarks in the construction of the ADB MRIO. In each national SUT or IOT, sectoral and product classifications were harmonized to follow the 35 sectors, and whenever necessary, SUTs were transformed into IOTs following the industry technology transformation assumption discussed in European Commission (2008). 

Benchmark IOTs also serve as the base structure for producing time-series of the ADB MRIO tables using published estimates on gross output, gross value added, taxes less subsidies on products, imports, and exports sourced from national statistical agencies and central bank databases as control totals. The structure of imports and exports are based on bilateral trade data extracted from the United Nations COMTRADE Database and government trade and balance of payments statistics. Once the national IOTs are integrated into the MRIO, accounts for the sectors of “rest of the world” are manually and systematically adjusted to ensure consistency with economy–sector totals in the MRIO.

The basic structure of each of MRIO table is given below. It is composed of $\mathbf{Z}$, a matrix of intermediates use; $\mathbf{Y}$, a matrix of final demand; va, a vector of country-sector value added; and x, a vector of output. Read vertically, the table shows the purchases of each country-sector, distinguished between intermediate inputs and primary inputs, the latter also called value added. Read horizontally, it shows the sales of each country-sector, distinguished between intermediate sales and final sales. The market-clearing condition stipulates that total purchases and total sales for each country-sector must equal. This amount is total output.

![](https://github.com/adb-sna-gvc/mrio-processing/blob/main/images/schematic.jpg)

## MRIO countries and sectors

### Countries

The MRIO identified 62 countries and economies and a residual Rest of the World entity. In 2022, it was expanded to separately identify an additional 10 countries (numbers 63-72 below).

|   | MRIO code | Name |   | MRIO code | Name |
| - | --------- | ---- | - | --------- | ---- |
1 | AUS | Australia | 38 | SVK | Slovak Republic |
2 | AUT | Austria | 39 | SVN | Slovenia |
3 | BEL | Belgium | 40 | SWE | Sweden |
4 | BGR | Bulgaria | 41 | TUR | Turkey |
5 | BRA | Brazil | 42 | TAP | Taipei,China |
6 | CAN | Canada | 43 | USA | United States |
7 | SWI | Switzerland | 44 | BAN | Bangladesh |
8 | PRC | People's Republic of China | 45 | MAL | Malaysia |
9 | CYP | Cyprus | 46 | PHI | Philippines |
10 | CZE | Czech Republic | 47 | THA | Thailand |
11 | GER | Germany | 48 | VIE | Viet Nam |
12 | DEN | Denmark | 49 | KAZ | Kazakhstan |
13 | SPA | Spain | 50 | MON | Mongolia |
14 | EST | Estonia | 51 | SRI | Sri Lanka |
15 | FIN | Finland | 52 | PAK | Pakistan |
16 | FRA | France | 53 | FIJ | Fiji |
17 | UKG | United Kingdom | 54 | LAO | Lao People's Democratic Republic |
18 | GRC | Greece | 55 | BRU | Brunei Darussalam |
19 | HRV | Croatia | 56 | BHU | Bhutan |
20 | HUN | Hungary | 57 | KGZ | Kyrgyz Republic |
21 | INO | Indonesia | 58 | CAM | Cambodia |
22 | IND | India | 59 | MLD | Maldives |
23 | IRE | Ireland | 60 | NEP | Nepal |
24 | ITA | Italy | 61 | SIN | Singapore |
25 | JPN | Japan | 62 | HKG | Hong Kong, China |
26 | KOR | Republic of Korea | 63
27 | LTU | Lithuania | 64
28 | LUX | Luxembourg | 65
29 | LVA | Latvia | 66
30 | MEX | Mexico | 67
31 | MLT | Malta | 68
32 | NET | Netherlands | 69
33 | NOR | Norway | 70
34 | POL | Poland | 71
35 | POR | Portugal | 72
36 | ROU | Romania | 73 | RoW | Rest of the world |
37 | RUS | Russia |

### Sectors

| MRIO code | Name | Short name | [ISIC 3.1](https://unstats.un.org/unsd/statcom/doc02/isic.pdf) |
| - |:--- | ---------- | -------- |
| c1 | Agriculture, hunting, forestry, and fishing | Agriculture | A-B |
| c2 | Mining and quarrying | Mining | C |
| c3 | Food, beverages, and tobacco | Food & beverages | D15-16 |
| c4 | Textiles and textile products | Textiles | D17-18 |
| c5 | Leather, leather products, and footwear | Leather | D19 |
| c6 | Wood and products of wood and cork | Wood | D20 |
| c7 | Pulp, paper, printing, and publishing | Paper | D21-22 |
| c8 | Coke, refined petroleum, and nuclear fuel | Refined fuels | D23 |
| c9 | Chemicals and chemical products | Chemicals | D24 |
| c10 | Rubber and plastics | Rubber | D25 |
| c11 | Other non-metallic mineral | Other minerals | D26 |
| c12 | Basic metals and fabricated metal | Metals | D27-28 |
| c13 | Machinery, not elsewhere classified | Other machinery | D29 |
| c14 | Electrical and optical equipment | Electricals | D30-33 |
| c15 | Transport equipment | Transport equipment | D34-35 |
| c16 | Manufacturing, not elsewhere classified; recycling | Other manufacturing | D36-37 |
| c17 | Electricity, gas, and water supply | Utilities | E |
| c18 | Construction | Construction | F |
| c19 | Sale and repair of motor vehicles and motorcycles; retail sale of fuel | Sale of motor vehicles | G50 |
| c20 | Wholesale trade, except of motor vehicles and motorcycles | Wholesale trade | G51 |
| c21 | Retail trade and repair, except of motor vehicles and motorcycles | Retail trade & repair | G52 |
| c22 | Hotels and restaurants | Hotels & restaurants | H |
| c23 | Inland transport | Inland transport | I60 |
| c24 | Water transport | Water transport | I61 |
| c25 | Air transport | Air transport | I62 |
| c26 | Other supporting transport activities | Other transport services | I63 |
| c27 | Post and telecommunications | Telecommunications | I64 |
| c28 | Financial intermediation | Finance | J65--67 |
| c29 | Real estate activities | Real estate | K70 |
| c30 | Renting of machinery & equipment and other business activities | Other business services | K71-74 |
| c31 | Public administration and defence; compulsory social security | Public administration | L |
| c32 | Education | Education | M |
| c33 | Health and social work | Social work | N |
| c34 | Other community, social, and personal services | Other personal services | O |
| c35 | Private households with employed persons | Private households | P |


