### Conceptual Framework

**1. Empirical Copula Introduction**

- **Definition**: A copula is a statistical tool used to describe the dependency between random variables. The empirical copula, specifically, captures the joint distribution of two or more variables by transforming their margins to uniform distributions on the interval [0, 1].
  
- **Mathematical Formulation**:

  $C(u, v) = \text{Prob}(U \leq u, V \leq v)$ [_equation (1)_]

  where $U$ and $V$ are the uniform transformations (pseudo-observations) of the original variables $X$ and $Y$, representing gene expressions.

**2. Measuring Differential Expression with the KS Test**

- **Purpose**: The Kolmogorov-Smirnov test is employed to compare the empirical copulas of a gene pair across two conditions, quantifying the maximum distance between their cumulative distribution functions.
  
- **Mathematical Description**:
  
  $D = \sup_x |F_{1,n}(x) - F_{2,n}(x)|$ [_equation (2)_]

  where $F_{1,n}$ and $F_{2,n}$ are the empirical distribution functions of the gene pair under the first and second conditions, respectively.

**3. Calculating the Copula-based Differential Co-Expression ($DC_{Copula}$)**
- **Mathematical Description**:

  $DC_{Copula}(g_i, g_j) = 1 - (D(C(g_i^{condition 1}, g_j^{condition 1}), C(g_i^{condition 2}, g_j^{condition 2})))$ [_equation (3)_]

**Note:** $D(C(g_i^{condition 1}, g_j^{condition 1}), C(g_i^{condition 2}, g_j^{condition 2}))$ is treated as the similarity measure between genes. The distance between a gene pair is formulated as $1 - (D(C(g_i^{condition 1}, g_j^{condition 1}), C(g_i^{condition 2}, g_j^{condition 2})))$ which is reffered as $DC_{Copula}(g_i, g_j)$

In this equation:

- $g_i$ and $g_j$ are two genes being compared.
- $g_i^{condition 1}$ and $g_j^{condition 1}$ are the gene expression profiles of $g_i$ and $g_j$ in the condition 1.
- $g_i^{condition 1}$ and $g_j^{condition 1}$ are the gene expression profiles of $g_i$ and $g_j$ in the condition 2.
- $DC_{Copula}(g_i, g_j)$ is the differential coexpression score for the gene pair $(g_i, g_j)$.

***

### Computational Steps

**Step 1: Data Preparation**

- **Input Requirements**: 
    * Input file 1: Path to a tab-separated file that contains the expression for the condition 
      * The first column is named 'Gene' and contains the gene names.
      * All following columns are named after a sample/cell and contain gene expression for each respective gene for the given 
        sample/cell
    * Input file 2: Path to a tab-separated file that contains the for condition. Structure same as file 1.
    * Output path: String of the output directory. The directory must exist before the execution of the script!
  
- **Verification**: Ensure that both matrices contain the same genes in identical order.

**Step 2: Pairing and Transforming Gene Data**
  - For each pair of genes $i$ and $j$, construct two matrices: one for each condition by horizontally stacking the expression profiles of $i$ and $j$.

**Step 3: Generating Pseudo-Observations**

  - Convert the expression levels of each gene pair to a scale that aligns with uniform distribution assumptions required for copula modeling.
  
- **Method**:
  - Rank the expression values, then scale these ranks to the interval [0, 1].

**Step 4: Empirical Copula Construction**

  - Establish the joint distribution function **_using equation(1)_** for each gene pair in each condition based on the uniform pseudo-observations (the ranked and scaled data from Step 3), reflecting how the genes co-vary under each condition.

**Step 5: Differential Coexpression Calculation**

  - Apply the KS test (**_equation(2)_**) to the empirical copulas from the two conditions **using _equation(3)_** to determine the maximum divergence in their joint distribution behaviors.

**Step 6: Compiling and Reporting Results**

- **Output Formation**:
  * A network.tsv file: tab-separated file that contains all edges (row-wise) with the following columns:
  * First column target: Target of the edge
  * Second column regulator: Source of the edge
  * Third column condition: Condition that the edge belongs to
  * Fourth column weight: Weight of the edge (Divergence in their joint distribution)
  
- **Interpretation of the output**:
    - The nodes correspond to the genes.
    - Each edge represents the $DC_{Copula}$ score in either condition 1 or 2.
