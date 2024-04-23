#### Project Overview
Welcome to the Gene-Coexpress Wiki! This project aims to analyze gene expression data to identify differential coexpression between conditions such as "tumor" and "normal." Utilizing empirical copulas and the Kolmogorov-Smirnov statistic, this method assesses changes in gene expression co-dependency, aiding in the understanding of phenotypic shifts at the molecular level. The tool is made based on the proposed method in [CODC: a Copula-based model to identify differential coexpression.](https://doi.org/10.1038/s41540-020-0137-9). 

---

The methodology section you've outlined can be enhanced by detailing the mathematical and computational foundations of the empirical copula approach used for differential coexpression analysis. Here's a more detailed explanation that incorporates mathematical descriptions and practical computational steps:

### Detailed Methodology for Differential Coexpression Analysis Using Empirical Copulas

### Conceptual Framework

**1. Empirical Copula Introduction**

- **Definition**: A copula is a statistical tool used to describe the dependency between random variables. The empirical copula, specifically, captures the joint distribution of two or more variables by transforming their margins to uniform distributions on the interval [0, 1].
  
- **Mathematical Formulation**:
  
![Bildschirmfoto 2024-04-23 um 10 59 51](https://github.com/prantoamt/gene-coexpress/assets/17933690/c1e5c036-e64f-4a60-a9e2-dc155ff7fd96)

  where \(U\) and \(V\) are the uniform transformations (pseudo-observations) of the original variables \(X\) and \(Y\), representing gene expressions.

**2. Measuring Differential Expression with the KS Test**

- **Purpose**: The Kolmogorov-Smirnov test is employed to compare the empirical copulas of a gene pair across two conditions, quantifying the maximum distance between their cumulative distribution functions.
  
- **Mathematical Description**:
  
![Bildschirmfoto 2024-04-23 um 11 01 32](https://github.com/prantoamt/gene-coexpress/assets/17933690/0c37bc24-44f6-44b2-b808-85944ff2871d)

  where \(F_{1,n}\) and \(F_{2,n}\) are the empirical distribution functions of the gene pair under the first and second conditions, respectively.

### Computational Steps

**Step 1: Data Preparation**

- **Input Requirements**: 
    * Input file 1: Path to a tab-separated file that contains the expression for condition 1. First column is named 'Gene' and contains the gene names. All following columns are named after a sample/cell and contain the normalized gene expression for each respective gene for the given 
        sample/cell
    * Input file 2: Path to a tab-separated file that contains the for condition 2. Structure same as file 1.
    * Output path: String of the output directory. The directory must exist before the execution of the script!
  
- **Verification**: Ensure that both matrices contain the same genes in identical order.

**Step 2: Pairing and Transforming Gene Data**

- **Execution**:
  - For each pair of genes \(i\) and \(j\), construct two matrices: one for each condition by horizontally stacking the expression profiles of \(i\) and \(j\).

**Step 3: Generating Pseudo-Observations**

- **Goal**: Convert the expression levels of each gene pair to a scale that aligns with uniform distribution assumptions required for copula modeling.
  
- **Method**:
  - Rank the expression values, then scale these ranks to the interval [0, 1].

**Step 4: Empirical Copula Construction**

- **Objective**: Establish the joint distribution function for each gene pair in each condition based on the uniform pseudo-observations.
  
- **Implementation**:
  - Calculate the empirical copula from the ranked and scaled data, reflecting how the genes co-vary under each condition.

**Step 5: Differential Coexpression Calculation**

- **Analysis**:
  - Apply the KS test to the empirical copulas from the two conditions to determine the maximum divergence in their joint distribution behaviors.

**Step 6: Compiling and Reporting Results**

- **Output Formation**:
  * A network.tsv file: tab-separated file that contains all edges (row-wise) with the following columns:
        * First column target: Target of the edge
        * Second column regulator: Source of the edge
        * Third column condition: Condition that the edge belongs to
        * Fourth column weight: Weight of the edge (Divergence in their joint distribution)
  
- **Output Utilization**:
  - Use this network as a basis for further biological analysis or integration into larger bioinformatics workflows.

### Practical Applications and Interpretation
  
- **Biological Interpretation**:
  - High values in this network suggest significant changes in gene coexpression between the two conditions, highlighting potential areas for deeper biological investigation.