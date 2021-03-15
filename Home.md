Welcome to the DIMAR wiki!

Janine Egert, Bettina Warscheid, and Clemens Kreutz. *DIMA: Data-driven selection of a suitable imputation algorithm.* bioRxiv, 2020. doi: 10.1101/2020.10.13.323618.

## Short description
Missing value imputation is a crucial and essential step in a proteomics analysis pipeline and downstream analyses are highly affected by this processing step. To facilitate the decision for a well-performing imputation method, a novel concept for data-driven recommendation of a high-performing imputation algorithm is presented. DIMA has the advantage that it combines the learning of the individual pattern of MVs in a given data set with the testing of many different imputation strategies to suggest the best-performing algorithm for the specific input data.


## Implementation
[[Images/DIMAcode.png | width=500px]]

- The pattern of missing values in the original data *O* is learned by logistic regression analysis.
- A reference data *R* with fewer MVs is constructed from the original data *O* to evaluate imputation performance on.
- To generate a pattern of missing data with a similar distribution as in the original data, the logistic regression model of step 1 is applied to the reference data *R*. Bernoulli trials are performed to simulate different patterns of MVs.
- Various imputation algorithms are applied to the reference data *R* with patterns of MVs and ranked by their root mean square error. The best-performing algorithm is defined by the lowest mean rank over all pattern simulations.
- The best-performing imputation algorithm of step 4 is recommended as imputation algorithm for the original data *O* and imputation of *O* is performed.
