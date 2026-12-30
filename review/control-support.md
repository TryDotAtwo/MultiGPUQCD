# When a product of corrected operators is exact

[Review](README.md) · [Measured local controls](local-controls.md) · [Adjacent links](adjacent-links.md) · [Learned source derivatives](learned-moments.md)

[Wang et al., Sec. II C](https://arxiv.org/pdf/2612.44863#page=4) make a critical distinction. A divergence control on a set of links has **conditional** expectation zero given all other links. Preserving every one-point expectation alone would not suffice to preserve products. The discussion below extends the support test, gives an obstruction for a restricted class of flows and separates an operator variance from a product variance.

## The fixed exterior and a variance floor

On a finite product of compact groups let $p\propto e^{-S}$ be a smooth positive density relative to product Haar measure. For a vector field $v$ acting on links in $A$ only, put $B=p^{-1}\operatorname{div}_A(pv)$. Its coefficients may read other links. For every fixed exterior $R$,
$$
\mathbb E[B\mid R]=0,\qquad
\operatorname{Var}(O+B)=
\operatorname{Var}(\mathbb E[O\mid R])+
\mathbb E\operatorname{Var}(O+B\mid R).
$$
The first term survives optimization over all such fields. A measurable exterior statistic $Z$ yields the computable lower bound $\operatorname{Cov}(O,Z)^2/\operatorname{Var}(Z)$ for this floor whenever the denominator is positive. With several centered exterior statistics, project onto their linear span using their population covariance. This tests whether widening the active support could matter even if the current model became arbitrarily expressive.

For connected compact active manifolds without boundary and smooth strictly positive $p$, the unconstrained conditional optimum is real. At fixed $R$ solve
$$
\operatorname{div}_A(p\nabla_A u)=p(\mathbb E[O\mid R]-O).
$$
The right side integrates to zero in the active coordinates. The weighted Dirichlet form is coercive modulo constants by Poincaré and positivity on the compact domain, giving a weak solution and, for smooth input, elliptic regularity. Choosing $v=\nabla_Au$ removes the conditional residual. This is an existence result, without an efficient method for constructing the field or a guarantee that a finite architecture contains it. Zeros of the density, disconnected components and constraints on the dependence on $R$ require additional analysis.

The same obstruction can be seen at finite source strength. A transport map keeping $R$ fixed cannot change its marginal. Exact transport to $p_\lambda\propto p e^{\lambda O}$ requires $\mathbb E[e^{\lambda O}\mid R]$ to be independent of $R$. To first order the requirement is precisely constancy of $\mathbb E[O\mid R]$. Thus short-ranged coefficients for a vector field and a restriction to moving just a slab of links are different restrictions. A shallow layer applied everywhere need not have a fixed exterior.


## A directed test weaker than pairwise separation

Consider $\tilde O_i=O_i+B_i$ with $B_i$ conditionally centered given the complement of $A_i$. Assume initially that every raw $O_j$ for $j\ne i$ is independent **as a function** of the variables in $A_i$. No statistical independence is required here. Draw an arrow $i\to j$ when $B_j$ reads links in $A_i$ for $i\ne j$. Read sets include derivatives of the action and all coefficient dependence. For a real multilinear contraction $\Phi$,
$$
\mathbb E\Phi(\tilde O_1,\ldots,\tilde O_n)=\mathbb E\Phi(O_1,\ldots,O_n)
$$
whenever the directed graph is acyclic. To prove it take a vertex with no outgoing edge. All other factors are fixed when integrating its active variables. Replace its corrected operator by its raw one by conditional centering. Remove that vertex and repeat. Already replaced raw factors never obstruct the next step. Equivalently, every nonempty selection of control factors in the expansion has a vertex whose contribution integrates to zero. This allows one-way dependence excluded by demanding no cross reads at all. A cycle means this particular proof fails. A symmetry can still make a term vanish or a mixed derivative can correct it.

For an example let $X,Y$ be independent fair signs. With $O_1=X,O_2=Y$, take $B_1=XY$ and $B_2=Y$. Both have the required conditional means and the graph has one arrow. The improved product has mean zero. Changing $B_2$ to $XY$ closes the cycle. Now the mean is one, entirely from the joint control term, although both corrected one-point functions still have mean zero.

For a Wilson action the score from a staple naturally makes two neighboring temporal links read each other. A [pair correction](adjacent-links.md) retains both improvements. For dynamical fermions, replacing $S$ by $S_g-\log\det D$ introduces inverse-operator dependence beyond the stencil. The reach of the gauge path alone is insufficient to construct the graph.


## When reducing a singleton variance hurts the product

For two scalar improved operators on independent active blocks given a common exterior $R$, assume each reads only its own block and $R$. Write their conditional means as $\mu_i$ and variances as $s_i^2$. Total variance gives
$$
\operatorname{Var}(\tilde O_1\tilde O_2)=
\operatorname{Var}(\mu_1\mu_2)+
\mathbb E[\mu_1^2s_2^2+\mu_2^2s_1^2+s_1^2s_2^2].
$$
Pointwise conditional variance improvement is sufficient. Improvement after averaging over $R$ is weaker. Given a fixed second estimate, the product optimum for the first fits $\mathbb E[(O_1+c^tB_1)^2 w(R)]$ with weight $w(R)=\mathbb E[\tilde O_2^2\mid R]$. This weight follows from the target. It can also be estimated through the actual squared second output in a separate training set. Correlations among time origins and multiple products add cross terms for the final objective.

For a counterexample take two equiprobable exterior states and independent centered signs $X,Y$. Set $O_1=a(R)X$, $B_1=X$, $O_2=b(R)Y$ with $a=(1,0)$, $b=(1,K)$. The best singleton coefficient is $c=-1/2$, reducing its variance from $1/2$ to $1/4$. The product variance instead changes from $1/2$ to $(1+K^2)/8$, an increase for $K^2>3$. The product optimum is $-1/(1+K^2)$. Thus a measured approximate square of an operator gain, as observed for well-separated glueballs in [the grouped study](local-controls.md), is an empirical result whose domain matters. A variance comparison for a Markov chain additionally uses the integrated cross-covariances, as emphasized in [Fernández and Martín-Mayor, Eqs. (13)–(15)](https://arxiv.org/pdf/0904.3415#page=3).
