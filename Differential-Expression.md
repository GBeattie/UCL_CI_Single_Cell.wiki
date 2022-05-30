The majority of these Differential Expression (DE) discussions points come from [Squair et al. (2021)](https://doi.org/10.1038/s41467-021-25960-2), which broadly argue:
* Performing DE between all cell per-group using **Wilcox** or **t-test** commits the statistical error of pseodureplication (ignoring true biological replicates) and biases DE results towards more high-expressed genes.
* Poisson or negative binomial generalised **linear mixed models** can model sample at a per-cell level, but scale poorly to large numbers of cells and are excessively computationally demanding.
* Aggregating counts to the sample level per cluster followed by classical bulk RNAseq testing approaches (edgeR, DESeq2, limma), or **pseudobulk** analysis, can generate biologically meaningful DE results rapidly. 

### Pseudobulk DE
* Implemented in the [Libra](https://github.com/neurorestore/Libra) and [muscat](https://github.com/HelenaLC/muscat) packages.


_Kane Foster, 30-05-2022_