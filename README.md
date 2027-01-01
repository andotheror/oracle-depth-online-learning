# The Price of Oracle Depth in Online Learning: From Linear to Strongly Convex Losses

We determine the dimension-free minimax regret of projection-free online convex optimization as a function of curvature and adaptive oracle depth. With $D$ freely scheduled batches of linear optimization queries, the regret is of order $\sqrt T+T/(D+1)^{1/4}$ for linear losses and $\log(1+T)+T/(D+1)^{1/3}$ for unit strongly convex losses. Both bounds hold for every prescribed finite batch width, even with any prescribed finite number of exact membership queries. In particular, the classical $T^{2/3}$ upper bound for strongly convex losses with one call per round is optimal even for smooth quadratics with identical Hessians, a fixed-radius inner ball and a freely scheduled linear budget. We give a sharp interpolation for all intermediate curvatures. The lower bound uses a hidden chain whose terminal point avoids the cost of the private coordinates carried by earlier atoms. The upper bound uses growing blocks and schedules approximate projections while a second copy plays. The results also rule out dimension-independent $\epsilon^{-3}$ oracle complexity for general smooth convex losses.

Research question: Can parallel linear minimization oracle (LMO) queries replace sequential calls in projection-free online convex optimization? Even with arbitrarily wide finite batches, the number of adaptive rounds limits how much regret can improve.

Keywords: online convex optimization, linear minimization oracle, membership queries, projection-free learning

[Paper](main.pdf) | [Publication page](https://mltheory.dev/p/the-price-of-oracle-depth-in-online-learning-from-linear-to-strongly-convex-losses.html) | [DOI](https://doi.org/10.5281/zenodo.25687807) | [Archived PDF](main_old_20261222.pdf)
