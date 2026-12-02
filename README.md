# Domino tilings of a three-row board with exactly two four-way junctions

In 2013, Richard J. Mathar conjectured a generating function for the number of domino tilings of a three-row board in which four dominoes meet at exactly two points. The proof below counts junctions inside each block of a tiling and at the boundaries between blocks. [Mathar, Conjecture 4, p. 5, Eq. (17)](https://arxiv.org/pdf/1311.6135#page=5)

## Theorem

Let $a_n$ count the tilings of a $3\times 2n$ rectangle with $1\times 2$ dominoes in which exactly two interior grid vertices each touch four distinct dominoes. We count tilings on a fixed board, so reflections are counted separately when they change the tiling. Then

$$
\sum_{n\ge 0}a_nx^n
=x^2+\frac{2x^3(6+11x-9x^2-12x^3-x^4+x^5)}{(1-x-x^2)^3}.
$$

Here $x$ marks half the width. Substituting $x=z^2$ gives Mathar's equation (17), where $z$ marks the full width.

## Proof

**Cut the tiling into blocks.** Cut along every vertical grid line crossed by no domino. The cuts are determined by the tiling, so the decomposition is unique. The following table uses the standard block decomposition for three-row boards. [Alex Fink, *LTCC Enumerative Combinatorics*, Notes 3, p. 6](https://maths.qmul.ac.uk/~fink/enumcombi/notes03.pdf#page=6)

| Block | Width | Arrangement |
|---|---:|---|
| $H$ | $2$ | Three horizontal dominoes, one in each row. |
| $U_k$ | $2k$ | One vertical domino covers the upper two cells at each end. All other dominoes are horizontal. |
| $D_k$ | $2k$ | The reflection of $U_k$ across the horizontal axis. |

Here $k\ge1$. To see why the list is exhaustive, look at the first column of an uncut block. If all three dominoes start horizontally, the block ends after column 2. Otherwise suppose a vertical domino covers the upper two cells. The bottom domino extends to column 2. At column 2 the two remaining cells can close the block with a vertical domino or start two horizontal dominoes. In the latter case a new horizontal domino in the bottom row is forced, giving the same choice two columns later. Reflection handles a vertical domino in the lower two cells.

**Count junctions.** Block $H$ has no internal junction. In $U_k$, the seams between bottom-row horizontal dominoes are offset by one column from those in the upper two rows. The only internal junctions lie between the upper two rows, immediately after columns $3,5,\ldots,2k-3$. Their number is $\max(k-2,0)$, which also applies to $D_k$.

At a join between blocks there are two candidate vertices. A vertical domino at either side of the join prevents a junction at the vertex it spans. Block $H$ leaves both vertices available, $U_k$ leaves only the lower one, and $D_k$ leaves only the upper one. Counting the vertices available on both sides gives

| Left block / right block | $H$ | $U$ | $D$ |
|---|---:|---:|---:|
| $H$ | 2 | 1 | 1 |
| $U$ | 1 | 1 | 0 |
| $D$ | 1 | 0 | 1 |

**Build the generating function.** Let $u$ mark the number of junctions. One specified orientation of a vertical-ended block has weight

$$
b=\sum_{k\ge1}x^k u^{\max(k-2,0)}=x+\frac{x^2}{1-xu}.
$$

Let $A$ count nonempty tilings whose last block is $H$, and let $B$ count those whose last block is $U_k$ or $D_k$. Appending the last block gives

$$
\begin{aligned}
 A &= x(1+u^2A+uB),\\
 B &= b\bigl(2+2uA+(1+u)B\bigr).
\end{aligned}
$$

For instance, after a $U$ or $D$ block, exactly one choice of orientation adds a junction and the other adds none. This gives the factor $1+u$ in the second equation.

Set $\Delta=(1-xu^2)(1-b(1+u))-2xbu^2$. Solving the two equations gives

$$
 A=\frac{x(1-b+bu)}{\Delta},\qquad
 B=\frac{2b(1+xu-xu^2)}{\Delta}.
$$

The coefficient of $u^2$ in $1+A+B$ counts all tilings with exactly two junctions. Substituting $b$ and extracting this coefficient gives

$$
[u^2](1+A+B)
=\frac{x^2(1+9x+22x^2-13x^3-24x^4-5x^5+x^6)}
       {(1-x-x^2)^3}.
$$

Separating the term $x^2$ yields the stated formula. This proves the identity for all $n$.

## Direct enumeration

A separate check places the dominoes on the board and counts the distinct tile labels surrounding each interior vertex.

| Board width $2n$ | 2 | 4 | 6 | 8 | 10 | 12 | 14 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Tilings with exactly two junctions | 0 | 1 | 12 | 58 | 156 | 384 | 860 |

<details>
<summary>JavaScript to reproduce the table</summary>

```javascript
function countTilings(width) {
  const cells = Array(3 * width).fill(-1);
  let count = 0;

  function search() {
    const pos = cells.indexOf(-1);
    if (pos === -1) {
      let junctions = 0;
      for (let r = 0; r < 2; r++) {
        for (let c = 0; c < width - 1; c++) {
          const i = r * width + c;
          const labels = [cells[i], cells[i + 1], cells[i + width], cells[i + width + 1]];
          if (new Set(labels).size === 4) junctions++;
        }
      }
      if (junctions === 2) count++;
      return;
    }

    // The first empty cell can be paired only to the right or below.
    const neighbors = [];
    if (pos % width < width - 1) neighbors.push(pos + 1);
    if (pos + width < cells.length) neighbors.push(pos + width);
    for (const next of neighbors) {
      if (cells[next] !== -1) continue;
      cells[pos] = cells[next] = pos;
      search();
      cells[pos] = cells[next] = -1;
    }
  }

  search();
  return count;
}

for (let width = 2; width <= 14; width += 2) {
  console.log(width, countTilings(width));
}
```

</details>

## Acknowledgment

OpenAI's ChatGPT assisted in deriving the proof, writing the enumeration code, and preparing this note. The conjecture is due to Mathar. Whether this proof is the earliest remains unverified.
