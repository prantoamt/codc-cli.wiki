This section provides practical examples and tutorials on how to effectively use the Gene-coexpress tool with your gene expression data. Below you'll find detailed instructions on command-line usage, configuration options, and tips to optimize your analysis for better results.

### Basic Command-Line Execution

To use Gene-coexpress, you will need gene expression data for two different conditions in TSV format.

#### Command Syntax

Here's the basic command to run the tool:

```bash
pdm run dc_copula_cli.py --input_file_1 /path/to/your/tumor_data.tsv --input_file_2 /path/to/your/normal_data.tsv --output_path /path/to/output/directory
```

#### Parameters Explained

For a detailed parameter explanation, read [this](https://github.com/prantoamt/gene-coexpress/wiki/Parameter-Reference) page.