I have some kind of vague and leaping ideas about where to go next with scads, but before I do I want to shore up how I got here and my rationale for where I think it should go next. 

**I think it makes good sense to use Legendre approximation to describe SADs for further analysis.**

- With perhaps 6 terms, we can almost perfectly capture an SAD. It will probably take considerably fewer terms in most cases, but at the moment I see no cost to using a handful.
- Those terms uniquely and reproducibly describe the distribution without assuming it fits any particular distribution *or* rounding it off to its closest well-behaved, canonical distribution.
- Compared to raw values, the Legendre coefficients don't over-weight very abundant species and don't require transformations like taking the log.
- Distances between coefficient vectors in Euclidean space might capture the amount of difference between the functions they describe (I have not yet found a reference for this, but this is v possibly a search terms problem). 
- There is variation in the Legendre coefficients between what I'd intuitively call probable and improbable SADs. So we can detect differences in SADS via their Legendre coefficients.

There are some other cool properties I'd like to follow up on:

- It's possible that the Legendre coefficients may be comparable between distributions with different S and N.
- It might be possible to relate variation in specific coefficients to characteristics of SADs. 

**To compare sampled vectors to the feasible set or METE, I think we can use the distribution of distances to the centroid of the "null" distribution as the comparison metric.**

I tried several ways of comparing the coefficients of a focal sample to the coefficients of many samples drawn from established "null" distributions. The distance to the centroid is consistent with what's visually evident on plots of focal vs. sampled coefficients. This is a way to reduce the dimensionality (nb of coefficients) to a single metric (distance to centroid, or quantile of distance to centroid). 

**I am curious how our ability to detect deviations changes across scales of S and N.**