# A complete price-dependent optimum on a family of rank tori

[Review index](README.md) · [Single-level packing](torus-hosts.md) · [Nested cubes](nested-cuts.md) · [Mappers in practice](mapping-evidence.md)

A change in the **relative price** of two tiers can require a different permutation even if rank geometry, per-face bytes, fanouts and number of processors stay fixed. This gives a test of whether prices need to enter generation, and a case in which their uncertainty matters only across derived thresholds. It is an analytical result for a traffic model.

## Statement

Use any periodic $3\times 4n$ process grid, integer $n\ge 2$, with one rank per leaf. Every rank sends $rb$ out each horizontal face and $b$ out each vertical face, $b,r>0$. Group ranks in pairs and two pairs per four-rank host, with all hosts inside a common parent. No affinity restriction. This can be the split subspace of a four-dimensional Wilson stencil with two unsplit axes. Physical local extents are uniform and the rank-coordinate map carries the physical field and phases.

Let $P_2,P_4$ be total outgoing payloads over pair and host boundaries, each divided by $2b$. Minimize $\alpha P_2+\beta P_4$ for positive $\alpha,\beta$. For distances $d_1<d_2<d_3$ within pair, within host and outside host, take $\alpha=d_2-d_1,\ \beta=d_3-d_2$. The omitted $d_1$ charge for all messages is independent of placement. The following four patterns cover the entire positive parameter domain. Labels denote hosts in a band of four consecutive rows. Repeat with distinct labels in each band.

~~~text
 Columns     Blocks      Joined      Separated
   ABC         AAC         AAA          AAA
   ABC         AAC         ACC          ABC
   ABC         BBC         BCC          BBB
   ABC         BBC         BBB          CCC
~~~

| Pattern | Internal pairs | $P_2/n$ | $P_4/n$ |
|---|---|---:|---:|
| Columns | all vertical | $12r+6$ | $12r+3$ |
| Blocks | all vertical | $12r+6$ | $8r+5$ |
| Joined, $r\le 1$ | vertical inside C, horizontal and vertical in each of A and B | $10r+8$ | $4r+8$ |
| Joined, $r\ge 1$ | horizontal inside C, horizontal and vertical in each of A and B | $8r+10$ | $4r+8$ |
| Separated, used only at large $r$ | one horizontal per host, vertical in A and B, last C pair nonadjacent | $9r+10$ | $3r+10$ |

Define

$$r_0=\frac{\alpha+3\beta/2}{\alpha+2\beta},\qquad
r_1=\begin{cases}2\beta/(\beta-\alpha)&\beta>\alpha,\\+\infty&\beta\le\alpha.\end{cases}$$

Choose Columns up to $1/2$, Blocks from $1/2$ to $r_0$, Joined from $r_0$ to $r_1$, Separated above $r_1$. At a finite boundary either adjacent pattern is optimal and mixtures of complete bands are also optimal. The two pairings of Joined tie at $r=1$. The list gives sufficient representatives, without claiming uniqueness of the embeddings.

## Proof for $0<r\le1$

Let $F$ be the number of hosts containing a full horizontal row. Each has exactly one such row plus one extra site. Let $S$ be the number of hosts occupying just one column. Let $U,V$ count horizontal and vertical runs of the host labels, summed over hosts, omitting full cyclic fibres. Then $P_4=rU+V$. Each partial occupied row of a host is one run on the three-cycle. No host can contain a full column.

1. At least two runs occupy each nonmonochromatic row. Counting instead by host, a full-row host needs one partial row, a one-column host needs four, and any remaining host needs at least two. Hence
$$U\ge\max(8n-2F,\ 6n-F+2S),\qquad V\ge 6n+F-S,$$
where the last count uses at least three, one and two occupied columns respectively.
2. A pair's normalized outgoing cost starts at $2r+2$ and saves $r$ for a horizontal adjacency or one for a vertical adjacency. There are $6n$ pairs. In a full-row host at most one can be vertical, so
$$P_2\ge 6n(2r+1)+(1-r)F.$$
3. For $r\le1/2$ a single column minimizes the host cost. It costs at least $4r+1$ there, versus at least $2r+2$ for a multi-column host without a full row or $r+3$ with one. Columns also attains the pair bound.
4. For $1/2\le r\le1$, minimize the bound in item 1 over $S\ge0$ as a real relaxation. The two expressions for $U$ exchange dominance at $S=n-F/2$. The objective slopes in $S$ are $-1$ and $2r-1$. Consequently
$$P_4\ge\begin{cases}
(8r+5)n+(3/2-2r)F,&0\le F\le 2n,\\
(6r+6)n+(1-r)F,&F\ge 2n .
\end{cases}$$
Above $2n$ the combined bound cannot improve. On the first interval its slope is $\alpha(1-r)+\beta(3/2-2r)$. The minimizing endpoints $F=0,2n$ are realized jointly with the pair bound by Blocks and Joined. This gives $r_0$.

## Proof for $r\ge1$

At most $4n$ pairs can be horizontal because there is room for only one per row. Thus $P_2\ge(8r+10)n$, attained by Joined. For $1\le r\le2$, the [single-level proof with $m=1$](torus-hosts.md) gives $P_4\ge(4r+8)n$ with equality for that same pattern.

For $r\ge2$, the same proof at $r=2$ gives $P_4\ge16n+(r-2)U$, where $U\ge3n$. It remains to prove the pair penalty when $U<4n$. Let $a$ count full-row hosts whose extra site is adjacent to their row and $D=F-a$ count those with a separated site. Write

$$U=6n-F+E,\qquad E=\sum_{\text{no full row}}(u-2),$$

where $u$ counts the partial occupied rows of a single host. We claim $D\ge4n-U$. Of the $4n-F$ rows available to the $a$ adjacent extra sites, at least $a+F-4n$ contain two. Their remaining positions are isolated vertically, lying between full rows of other hosts. At most $D$ can be filled by the separated extra sites. This leaves at least $2a-4n$ isolated positions to hosts without a full row.

A host without a full row and with $u=2$ cannot fill an isolated position of that kind, since the other row holds at most two sites. With $u=3$ it can fill at most two, since its row counts are $2,1,1$. With $u=4$ it fills at most four. Thus $2a-4n\le2E$, giving $D\ge F-2n-E=4n-U$.

Let $A$ count horizontal pairs and $Z$ pairs with neither adjacency. Each full row plus extra site admits at most one horizontal pair. Every other host has at least two partial rows and at most two pairs. Thus $A\le U$. Each separated host forces a nonadjacent pair, so $Z\ge D$. The exact excess above the pair bound is

$$P_2-(8r+10)n=(4n-A)(r-1)+Z\ge r(4n-U)$$

when $U<4n$. For $U\ge4n$ the two cost bounds already favor Joined or a tie. On $3n\le U\le4n$ the combined lower bound is affine, with slope $\beta(r-2)-\alpha r$. Joined and Separated attain the two endpoints. This proves the last switch and completes the result.

## A decision that information can change

At $r=7/8$, for example $\ell_x=16,\ell_y=14$ with a one-layer projected face, the comparison of Joined to Blocks per band is $+\tfrac14$ in $P_2$ and $-\tfrac12$ in $P_4$. With distances $(1,2,3)$ Joined wins, whereas $(1,4,5)$ favors Blocks. These are exact witnesses, not proposed prices for a machine. In the first case every optimum needs $F=2n$. In the second every optimum needs $F=0$. The strict slopes on both sides exclude a common winner. Any single price-independent selection, even from a randomized search whose distribution ignores the prices, cannot be surely optimal for both. Generating **both** and using prices to select between them is sufficient in this example.

For uncertain prices in a validated additive model the difference per remaining exchange in original units is $2bn(\alpha/4-\beta/2)$. Include any difference in setup and multiply per-exchange loss by the actual remaining work or its joint distribution with the prices. Given a current incumbent and random total advantage $G$ of switching, an observation $Y$ has gross value $E[(E[G\mid Y])_+]-(E[G])_+$ if the observation itself does not change state or work. The positive part selects the better action at each decision point. When credible bounds on $G$ stay on one side of zero, learning its magnitude cannot change this two-action choice. A price crossing alone need not repay taking a measurement. In a real machine the mapping can also change latency, contention, collective order or compute overlap. Those effects need to enter $G$ before this becomes a timing decision.
