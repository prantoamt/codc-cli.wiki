### Home

#### Project Overview
Welcome to the Gene-Coexpress Wiki! This project aims to analyze gene expression data to identify differential coexpression between conditions such as "tumor" and "normal." Utilizing empirical copulas and the Kolmogorov-Smirnov statistic, this method assesses changes in gene expression co-dependency, aiding in the understanding of phenotypic shifts at the molecular level. The tool is made based on the proposed method in [CODC: a Copula-based model to identify differential coexpression.](https://doi.org/10.1038/s41540-020-0137-9). 

---

### Methodology

#### Introduction to Copulas
Copulas are functions used to describe the dependency between random variables, separating the marginal distribution of each variable from their joint distribution. In the context of gene expression, copulas allow us to model and analyze the dependency structure between genes under different conditions without making assumptions about the form of their individual distributions.

#### Empirical Copula Calculation
The empirical copula is derived from the ranks of gene expression data, providing a non-parametric way of estimating the joint distribution functions of gene pairs. This approach is robust to non-linear relationships and non-normal data distributions prevalent in gene expression data.

#### Differential Coexpression Analysis
Differential coexpression analysis compares the dependency structures of gene pairs across different conditions using the empirical copula. By evaluating the changes in these structures, we can infer significant shifts in gene interaction networks related to different phenotypic states.

---