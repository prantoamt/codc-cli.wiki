This section provides practical examples and tutorials on how to effectively use the Gene-coexpress tool with your gene expression data. Below you'll find detailed instructions on command-line usage, configuration options, and tips to optimize your analysis for better results.

### Basic Command-Line Execution

To use Gene-coexpress, you will need gene expression data for two different conditions in TSV format.

#### Command Syntax

Here's the basic command to run the tool:

```bash
pdm run dc_copula_cli.py --inputfile_1 /path/to/your/tumor_data.tsv --inputfile_2 /path/to/your/normal_data.tsv --output_path /path/to/output/directory
```

#### Parameters Explained

- `--inputfile_1`: Specifies the path to the TSV file containing gene expression data for the first condition, typically representing a disease state like tumor.
- `--inputfile_2`: Specifies the path to the TSV file containing gene expression data for the second condition, typically a normal or control state.
- `--output_path`: Defines the directory where the output file, named `network.tsv`, will be saved. This file contains the computed differential coexpression network.

### Configuring the Analysis

Gene-coexpress allows for several configuration options to fine-tune the analysis:

- `--ties_method`: Chooses the method for handling ties in the ranking of data points. Options include:
  - `'average'`: Assigns the average rank to tied values (default).
  - `'max'`: Assigns the maximum rank to all tied values.
- `--smoothing`: Selects the smoothing technique to apply to the empirical copula, affecting the granularity of the dependency modeling:
  - `'none'`: No smoothing, uses the raw empirical copula.
  - `'beta'`: Applies a beta distribution smoothing.
  - `'checkerboard'`: Utilizes a checkerboard smoothing technique for more robust dependency modeling.
- `--ks_stat_method`: Determines the method used to calculate the Kolmogorov-Smirnov statistic, influencing how the differential expression is quantified:
  - `'asymp'`: Uses asymptotic distributions for the test statistic.
  - `'auto'`: Automatically chooses the best method based on the data.
  - `'exact'`: Uses exact distributions, suitable for smaller datasets.

### Example Analysis

Assuming you have two TSV files, `tumor_data.tsv` and `normal_data.tsv`, stored in your current directory, and you wish to output the results to the same location, the command would look like this:

```bash
pdm run dc_copula_cli.py --inputfile_1 ./tumor_data.tsv --inputfile_2 ./normal_data.tsv --output_path .
```

This command will generate a `network.tsv` file in the current directory, containing the Copula-based differential coexpression network, which you can then use for further biological analysis or visualization.

### Tips for Optimizing Your Analysis

- **Data Preparation**: Ensure that your data files are correctly formatted and cleaned of any preprocessing errors. Gene names should be consistent across datasets. The example dataset can be found [here](https://github.com/prantoamt/gene-coexpress/tree/main/tests/data)
- **Computational Resources**: For large datasets, consider running the analysis on a high-performance computing environment to reduce processing time.
- **Experiment with Smoothing**: Different smoothing techniques can reveal subtle differences in gene interactions. Experimenting with these can provide deeper insights, especially in complex datasets.

By following these guidelines and using the provided examples, you can maximize the effectiveness of the Gene-coexpress tool in your research, gaining valuable insights into the Copula-based differential coexpression patterns across various conditions.