Welcome to the DIMAR wiki!

Egert J, Brombacher E, Warscheid B, and Kreutz C. *DIMA: Data-driven Selection of an Imputation Algorithm*. J Proteome Res, 2021. doi: [10.1021/acs.jproteome.1c00119](https://pubs.acs.org/doi/abs/10.1021/acs.jproteome.1c00119). 

## Short description
Missing value imputation is a crucial and essential step in a proteomics analysis pipeline and downstream analyses are highly affected by this processing step. To facilitate the decision for a well-performing imputation method, a novel concept for data-driven recommendation of a high-performing imputation algorithm is presented. DIMA has the advantage that it combines the learning of the individual pattern of MVs in a given data set with the testing of many different imputation strategies to suggest the best-performing algorithm for the specific input data.


## Implementation
<p align="center">
 [[Images/DIMAcode.png | width=500px]]
</p>


- The pattern of missing values in the original data *O* is learned by logistic regression analysis.
- A reference data *R* with fewer MVs is constructed from the original data *O* to evaluate imputation performance on.
- To generate a pattern of missing data with a similar distribution as in the original data, the logistic regression model of step 1 is applied to the reference data *R*. Bernoulli trials are performed to simulate different patterns of MVs.
- Various imputation algorithms are applied to the reference data *R* with patterns of MVs and ranked by their root mean square error. The best-performing algorithm is defined by the lowest mean rank over all pattern simulations.
- The best-performing imputation algorithm of step 4 is recommended as imputation algorithm for the original data *O* and imputation of *O* is performed.



## Examples

DIMAR can take a numeric matrix or the file path to a MaxQuant ProteinGroups file as an input. The data is reduced to the columns which include `pattern` in their sample names. The imputation algorithms can be defined by the user, by default the nine most frequently selected algorithms of 142 Pride data sets are applied.

MaxQuant file path as input (Example taken from (Reimann et al. (2020))):
```
library(DIMAR)
filename <- "Test1.txt"
filepath <- system.file("extdata", filename, package = "DIMAR")
Imp <- DIMAR::dimar(mtx = filepath, pattern = 'Intensity', group = c('PKB','PKC'))
```

Matrix as input 
(Example taken from Khoonsari, Payam Emami, et al. "Analysis of the cerebrospinal fluid proteome in Alzheimer's disease." PloS one 11.3 (2016): e0150672.): 

```
library(DIMAR)
library(openxlsx)
filename2 <- "Test2.xlsx"
filepath2 <- system.file("extdata", filename2, package = "DIMAR")
df <- openxlsx::read.xlsx(filepath2, sheet="Sheet1", startRow = 2) 
row.names(df) <- paste(c(1:nrow(df)), df$`Protein.(Uniprot.ID)`, sep = "_") 
mtx <- as.matrix(df[, grepl("^AD\\d|^C\\d", names(df))])
Imp2 <- DIMAR::dimar(mtx = mtx, pattern = NULL)
```
Same example with defining the imputation algorithms:
```
Imp2 <- DIMAR::dimar(mtx = mtx, pattern = "^AD\\d|^C\\d", methods = c('impSeqRob','impSeq','missForest','imputePCA','ppca','bpca'))
```

### Visualization

DIMAR also offers a set of visualization functions:

- Faceted histogram displaying the percentage of missing values for separate intensity intervals (adapted from Mingyi Liu, Ashok Dongre, Proper imputation of missing values in proteomics datasets for differential expression analysis, Briefings in Bioinformatics, 2020; https://doi.org/10.1093/bib/bbaa112)

```
dimarPlotFacetHist(mtx)
```

<p align="center">
[[Images/facethistplot.png | width=800px]]
</p>

- Heatmap of the protein intensity. The samples are displayed in the columns and the proteins in the rows. The proteins are sorted according to an increasing number of missing values and a decreasing mean protein intensity across all samples.

```
dimarPlotHeatmap(mtx)
```

<p align="center">
[[Images/heatmap.png | width=500px]]
</p>

- Protein intensity distribution of each sample

```
dimarPlotSampleDensity(mtx)
```

<p align="center">
[[Images/densityplot.png | width=300px]]
</p>