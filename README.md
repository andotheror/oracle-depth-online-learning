# The Price of Oracle Depth in Online Learning: From Linear to Strongly Convex Losses

Can parallel calls to a linear optimization oracle replace sequential calls in projection-free online convex optimization?

We characterize dimension-free minimax regret as a function of loss curvature and adaptive oracle depth. For unit strongly convex losses, the optimal regret over T rounds is Θ(T^(2/3)), even when the learner can schedule a budget of T calls freely. The lower bound holds even for smooth quadratic losses with a common Hessian. For linear losses the oracle cost falls as the inverse fourth root of adaptive depth, compared with the inverse cube root under unit strong convexity. The bounds allow any prescribed finite batch width and explain why simply increasing parallelism cannot remove the cost of sequential dependence.

Keywords: online convex optimization, linear minimization oracle, membership queries, projection-free learning

[Paper](main.pdf) | [Publication page](https://andotheror.github.io/p/the-price-of-oracle-depth-in-online-learning-from-linear-to-strongly-convex-losses.html) | [DOI](https://doi.org/10.5281/zenodo.25617281) | [Archived PDF](main_old_20261222.pdf)
