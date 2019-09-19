#### Major developments:

- Putting Legendre coefficients on the backburner. It's a promising approach but very difficult to relate coefficient values to observable "shapes" in these vectors. 
- Moving forward with skewness and skewness percentile as the focal metrics. 

#### Analytical fronts:

- Digging into skewness
  - There are multiple ways to calculate skewness even within `e1071`. Compare these, do they give the same qualitative outcomes?
  - It appears not possible to analytically determine a vector using only the skewness, S, and N. But can you identify it with low ambiguity by finding vectors with similar skewnesses and splitting the difference? This is an interesting exercise but it is also an approach to vetting skewness as a metric for describing how vectors compare to each other. I think.
- The size of the feasible set. I think one by-product of calculating the ptable is it becomes relatively straightforward to calculate the full size of the feasible set for a given S and N. This is helpful context wrt the number of draws to pull, when draws start repeating themselves, when skewness values start repeating themselves, and perhaps others?
- The position of popular functions-of-best-fit relative to the empirical vector within the feasible set. (Or, the position of the empirical vector relative to the feasible set in *likelihood | function of best fit*.)
- The sensitivity of skewness and skewness percentile to adding/removing singletons.

#### Dev/infrastructure fronts:

- Moving to `diazrenata/scadsplants`.
- The main scaling issue at the moment is building p tables for large S and N. Once the p table exists, sampling seems to be very fast. 