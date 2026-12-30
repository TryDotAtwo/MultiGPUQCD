# Refresh order can affect correctness even with spatially uniform noise

[Review](README.md) · [Refresh frames and path ratios](refresh-frame.md)

Qlat accepts [explicit, zero-based event lists](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/cgfhmc.py#L533-L555), including a refresh immediately after the first MD step, and [a uniform row applies to every mode](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/cgfhmc.py#L823-L846). Its [discussion of exactness and periods](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/cgfhmc.py#L95-L112) warrants a distinction. A constant external specification is independent of the state. That fact does not make the protocol invariant under reversal.

## Which steps must match?

Suppose there are $n$ reversible deterministic steps of the same kind, with a fresh Gaussian start, and disposable final momentum. Index an event by the zero-based step $i$ just finished, as in [the loop](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/cgfhmc.py#L1156-L1205). The interior event between completed step counts $j$ and $j+1$ moves to the boundary after $n-j$ steps in reverse. Thus

$$
 i\mapsto n-2-i,\qquad 0\leq i\leq n-2 .
$$

The event at $n-1$ can be integrated out for the link decision if the stochastic kinetic increment is removed, no subsequent evolution uses it, and the endpoint action is independent of momentum. Simply reversing all $n$ rows including that one is generally off by one. For unequal deterministic steps their order and inverses also have to match. A compact reverse program can evaluate the forward generator at the reflected index. It needs no dense history. Record the chosen direction and use consistent event labels if replay is required.

## Why state independence alone is insufficient

The following counterexample isolates the logical issue. It has neither a gauge projection nor a mode-selective refresh. It is a surrogate for the **balance argument**, not a numerical result about the QCD force.

Use the torus $[0,4)\times[0,1)$ split into four unit cells labeled 1 through 4, with target density proportional to $w=(2,1,1,2)$ and two independent standard Gaussian momenta. Each deterministic step keeps the fractional coordinates and momenta. Translate the cell as follows.

* If $|p_1|>|p_2|$, apply the transposition $A=(1\,4)$.
* Otherwise use $B=(1\,2\,3)$ for positive $p_1$ and its inverse for negative $p_1$.

Exceptional boundaries have measure zero. This map preserves volume and momentum reversal gives its inverse. Its discontinuities are immaterial to the change-of-variables argument. Draw the initial momenta, take one step, completely refresh, take two more steps with the same new momenta, then make a single endpoint test. Both stretches keep kinetic energy constant. After subtracting the refresh increment the acceptance is $\min(1,w_j/w_i)$ for a move $i\to j$.

In row convention write $C=(B+B^{-1})/2$ for the mean of the permutation matrices. The one-step and two-step position proposals are

$$
 Q_1=(A+C)/2,\qquad Q_2=(I+C)/2,
$$

since $A^2=I$ and $B^2=B^{-1}$. They are symmetric but do not commute. For $P=Q_1 Q_2$,

$$
 P_{14}-P_{41}=\tfrac14(AC-CA)_{14}=\tfrac14.
$$

Both row and column sums equal one. For cell 1 the excess outgoing probability at equilibrium after the test is

$$
 \frac1{6}\sum_j\min(w_1,w_j)(P_{1j}-P_{j1})=\frac1{24}.
$$

Indeed, using weight one throughout would give zero. The only off-diagonal extra unit of weight is at 4. The target is therefore **not stationary**. The refresh satisfies even full Gaussian detailed balance, and the schedule contains no state dependence. Reversing the allocation of steps gives $P^T$ and choosing the two orders with equal probability restores symmetry in this example.

## Scope for dynamical simulations

For a palindrome or equally paired protocols the [path proof](https://arxiv.org/pdf/1105.2278#page=3) handles stochastic kinetic increments even when the MD errors do not telescope into a position potential. A different invariant construction, commuting kernels, or exact energy conservation can also avoid the problem. Failure of this sufficient path test is not proof of bias for a particular lattice integrator. Conversely, force-gradient accuracy and momentum variance preservation alone supply no theorem for arbitrary event times. The frame issue is separate and remains even after fixing the order.
