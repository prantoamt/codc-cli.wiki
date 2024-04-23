This section provides practical examples and tutorials on how to effectively use the Gene-coexpress tool with your gene expression data. Below you'll find detailed instructions on command-line usage, configuration options, and tips to optimize your analysis for better results.

### Basic Command-Line Execution

To use Gene-coexpress, you will need gene expression data for two different conditions in TSV format.

#### Command Syntax

Here's the basic command to run the tool:

```bash
pdm run dc_copula_cli.py --inputfile_1 /path/to/your/tumor_data.tsv --inputfile_2 /path/to/your/normal_data.tsv --output_path /path/to/output/directory
```

#### Parameters Explained

For a detailed parameter explanation, read [this](https://github.com/prantoamt/gene-coexpress/wiki/Parameter-Reference) page.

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