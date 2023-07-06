The file `functions.py` contains custom functions that aid in the matrix operations performed in the notebooks. The following describes these functions and presents a visual illustration of what they do.

## subset

`subset(matrix, row=None, col=None, N=35)`

Subsets a matrix or vector according to a given country index. For example, getting all elements corresponding to country 2 in the `v` vector can be done as follows:

$$
\texttt{subset(v, 2)} \qquad 
\begin{bmatrix}
    v_{C1} \\ 
    v_{C2} \\ 
    \textcolor{blue}{v_{J1}} \\
    \textcolor{blue}{v_{J2}} \\
    v_{U1} \\
    v_{U2} \\
\end{bmatrix}
$$

Getting the elements corresponding to intermediate sales from country 1 to country 2 can be done by specifying both `row` and `col`:

$$
\texttt{subset(Z, 1, 2)} \qquad
\begin{bmatrix}
    z_{(C1,C1)} & z_{(C1,C2)} & \textcolor{blue}{z_{(C1,J1)}} & \textcolor{blue}{z_{(C1,J2)}} & z_{(C1,U1)} & z_{(C1,U2)} \\
    z_{(C2,C1)} & z_{(C2,C2)} & \textcolor{blue}{z_{(C2,J1)}} & \textcolor{blue}{z_{(C2,J2)}} & z_{(C2,U1)} & z_{(C2,U2)} \\
    z_{(J1,C1)} & z_{(J1,C2)} & z_{(J1,J1)} & z_{(J1,J2)} & z_{(J1,U1)} & z_{(J1,U2)} \\
    z_{(J2,C1)} & z_{(J2,C2)} & z_{(J2,J1)} & z_{(J2,J2)} & z_{(J2,U1)} & z_{(J2,U2)} \\
    z_{(U1,C1)} & z_{(U1,C2)} & z_{(U1,J1)} & z_{(U1,J2)} & z_{(U1,U1)} & z_{(U1,U2)} \\
    z_{(U2,C1)} & z_{(U2,C2)} & z_{(U2,J1)} & z_{(U2,J2)} & z_{(U2,U1)} & z_{(U2,U2)} \\
\end{bmatrix}
$$

Setting a country index to 0 selects all countries.

$$
\texttt{subset(Y, 0, 2)} \qquad
\begin{bmatrix}
    y_{(C1,C)} & \textcolor{blue}{y_{(C1,J)}} & z_{(C1,U)} \\
    y_{(C2,C)} & \textcolor{blue}{y_{(C2,J)}} & z_{(C2,U)} \\
    y_{(J1,C)} & \textcolor{blue}{y_{(J1,J)}} & z_{(J1,U)} \\
    y_{(J2,C)} & \textcolor{blue}{y_{(J2,J)}} & z_{(J2,U)} \\
    y_{(U1,C)} & \textcolor{blue}{y_{(U1,J)}} & z_{(U1,U)} \\
    y_{(U2,C)} & \textcolor{blue}{y_{(U2,J)}} & z_{(U2,U)} \\
\end{bmatrix}
$$

Providing a negative index selects all countries except the specified one.

$$
\texttt{subset(Z, -1, 2)} \qquad 
\begin{bmatrix}
    z_{(C1,C1)} & z_{(C1,C2)} & z_{(C1,J1)} & z_{(C1,J2)} & z_{(C1,U1)} & z_{(C1,U2)} \\
    z_{(C2,C1)} & z_{(C2,C2)} & z_{(C2,J1)} & z_{(C2,J2)} & z_{(C2,U1)} & z_{(C2,U2)} \\
    z_{(J1,C1)} & z_{(J1,C2)} & \textcolor{blue}{z_{(J1,J1)}} & \textcolor{blue}{z_{(J1,J2)}} & z_{(J1,U1)} & z_{(J1,U2)} \\
    z_{(J2,C1)} & z_{(J2,C2)} & \textcolor{blue}{z_{(J2,J1)}} & \textcolor{blue}{z_{(J2,J2)}} & z_{(J2,U1)} & z_{(J2,U2)} \\
    z_{(U1,C1)} & z_{(U1,C2)} & \textcolor{blue}{z_{(U1,J1)}} & \textcolor{blue}{z_{(U1,J2)}} & z_{(U1,U1)} & z_{(U1,U2)} \\
    z_{(U2,C1)} & z_{(U2,C2)} & \textcolor{blue}{z_{(U2,J1)}} & \textcolor{blue}{z_{(U2,J2)}} & z_{(U2,U1)} & z_{(U2,U2)} \\
\end{bmatrix}
$$

Note that this uses MRIO indexing rather than Python's 0-based indexing. The first country is called with 1 instead of 0.

## asvector

`asvector(matrix)`

Flattens a matrix into a column vector. This uses the so-called Fortran order, meaning it first goes down a column before moving to the next column. 

$$
\begin{equation*}
    \begin{bmatrix}
      1 & 3 \\
      2 & 4 \\
    \end{bmatrix} \rightarrow
    \begin{bmatrix}
      1 \\
      2 \\
      3 \\
      4 \\
    \end{bmatrix}
  \end{equation*}
$$

## zeroout

`zeroout(matrix, row=None, col=None, inverse=False, N=35)`

Zeroes out a portion of a matrix by country index. Under default arguments, the function zeroes out the block diagonals. If `inverse=True`, everything but the block diagonals is zeroed out. As with `subset()`, giving 0 for the country index selects all countries while giving a negative country index selects all except that country.

$$
\begin{alignat*}{3}
  & \texttt{zeroout(.)} \qquad & & \begin{bmatrix}
    0 & 0 & \times & \times & \times & \times \\
    0 & 0 & \times & \times & \times & \times \\
    \times & \times & 0 & 0 & \times & \times \\
    \times & \times & 0 & 0 & \times & \times \\
    \times & \times & \times & \times & 0 & 0 \\
    \times & \times & \times & \times & 0 & 0 \\
  \end{bmatrix} \\ 
  \\
  & \texttt{zeroout(., inverse=True)} \qquad & & \begin{bmatrix}
    \times & \times & 0 & 0 & 0 & 0 \\
    \times & \times & 0 & 0 & 0 & 0 \\
    0 & 0 & \times & \times & 0 & 0 \\
    0 & 0 & \times & \times & 0 & 0\\
    0 & 0 & 0 & 0 & \times & \times \\
    0 & 0 & 0 & 0 & \times & \times \\
  \end{bmatrix} \\ 
  \\
  & \texttt{zeroout(., 1, 2)} \qquad & & \begin{bmatrix}
    \times & \times & 0 & 0 & \times & \times \\
    \times & \times & 0 & 0 & \times & \times \\
    \times & \times & \times & \times & \times & \times \\
    \times & \times & \times & \times & \times & \times \\
    \times & \times & \times & \times & \times & \times \\
    \times & \times & \times & \times & \times & \times \\
  \end{bmatrix}
\end{alignat*}
$$

## diagvec

`diagvec(vector, N=35)`

Splits a vector into $N$-sized segments and arranges them in a block diagonal matrix. 

$$
\begin{equation*}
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
  \end{equation*}
  $$

## diagmat

`diagmat(matrix, offd=False, N=35)`

Creates a block diagonal matrix from the original matrix, populated either by its block diagonal elements or by its off-block diagonal elements.

$$
\begin{alignat*}{3}
    & \texttt{diagmat(., offd=False)} \qquad & & \begin{bmatrix}
      \times & \bigcirc & \bigtriangleup \\
      \times & \bigcirc & \bigtriangleup \\
      \times & \bigcirc & \bigtriangleup \\
      \times & \bigcirc & \bigtriangleup \\
      \times & \bigcirc & \bigtriangleup \\
      \times & \bigcirc & \bigtriangleup \\
    \end{bmatrix} \rightarrow 
    \begin{bmatrix}
      \times & 0 & 0 \\
      \times & 0 & 0 \\
      0 & \bigcirc & 0 \\
      0 & \bigcirc & 0 \\
      0 & 0 & \bigtriangleup \\
      0 & 0 & \bigtriangleup \\
    \end{bmatrix} \\
    \\
    & \texttt{diagmat(., offd=True)} \qquad & & \begin{bmatrix}
      \times & \bigcirc & \bigtriangleup \\
      \times & \bigcirc & \bigtriangleup \\
      \times & \bigcirc & \bigtriangleup \\
      \times & \bigcirc & \bigtriangleup \\
      \times & \bigcirc & \bigtriangleup \\
      \times & \bigcirc & \bigtriangleup \\
    \end{bmatrix} \rightarrow
    \begin{bmatrix}
      \bigcirc + \bigtriangleup & 0 & 0 \\
      \bigcirc + \bigtriangleup & 0 & 0 \\
      0 & \times + \bigtriangleup & 0 \\
      0 & \times + \bigtriangleup & 0 \\
      0 & 0 & \times + \bigcirc \\
      0 & 0 & \times + \bigcirc \\
    \end{bmatrix}
  \end{alignat*}
$$

## diagrow

`diagrow(vector, N=35)`

Splits a vector into equal segments of length $N$, diagonalizes each segment, then stacks the diagonal matrices horizontally.

$$
\begin{equation*}
    \begin{bmatrix}
      1 \\
      2 \\
      3 \\
      4 \\
    \end{bmatrix} \rightarrow
    \begin{bmatrix}
      1 & 0 & 3 & 0 \\
      0 & 2 & 0 & 4 \\
    \end{bmatrix}
  \end{equation*}
$$

## get_fatdiag

`get_fatdiag(matrix, N=35)`

Get the N-length vectors running along the diagonal of a matrix. Outputs a vector.

$$
\begin{equation*}
  \begin{bmatrix}
    \textcolor{blue}{1} & 7 & 13 \\
    \textcolor{blue}{2} & 8 & 14 \\
    3 & \textcolor{blue}{9} & 15 \\
    4 & \textcolor{blue}{10} & 16 \\
    5 & 11 & \textcolor{blue}{17} \\
    6 & 12 & \textcolor{blue}{18} \\
  \end{bmatrix} \rightarrow
  \begin{bmatrix}
    1 \\
    2 \\
    9 \\
    10 \\
    17 \\
    18 \\
  \end{bmatrix}
\end{equation*}
$$