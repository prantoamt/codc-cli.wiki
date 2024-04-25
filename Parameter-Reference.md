This page provides a comprehensive overview of all the parameters and options available in the Gene-Coexpress tool. Each parameter can be adjusted to tailor the analysis according to specific research requirements or data characteristics.

## Command Line Parameters

The Gene-Coexpress tool is designed to be run from the command line. Below are the parameters that you can specify when executing the tool:

### `--input_file_1`
- **Description**: Path to the TSV file containing gene expression data for the first condition, often a disease state such as "tumor."
- **Required**: Yes
- **Example**: `--inputfile_1 /path/to/tumor_data.tsv`

### `--input_file_2`
- **Description**: Path to the TSV file containing gene expression data for the second condition, typically a control or normal state.
- **Required**: Yes
- **Example**: `--inputfile_2 /path/to/normal_data.tsv`

### `--output_path`
- **Description**: The directory where the output TSV file will be saved. This file will contain the computed differential coexpression network.
- **Required**: Yes
- **Example**: `--output_path /path/to/output`
- **Output Details**: The output is a TSV file named `network.tsv`, which includes columns for target gene, regulator gene, condition, and the weight of the coexpression difference.

### `--ties_method`
- **Description**: Method to handle ties in data ranking within the pseudo-observations calculation.
- **Required**: No (default is "average")
- **Options**:
  - `average`: Average ranks of ties.
  - `max`: Use the maximum rank for ties.
- **Example**: `--ties_method max`

### `--smoothing`
- **Description**: Specifies the smoothing technique applied to the empirical copula calculation.
- **Required**: No (default is "none")
- **Options**:
  - `none`: No smoothing applied.
  - `beta`: Use a beta smoothing approach.
  - `checkerboard`: Apply checkerboard smoothing.
- **Example**: `--smoothing beta`

### `--ks_stat_method`
- **Description**: Determines the method used for computing the Kolmogorov-Smirnov statistic, which quantifies the differential coexpression.
- **Required**: No (default is "asymp")
- **Options**:
  - `asymp`: Use asymptotic properties of the KS statistic.
  - `auto`: Automatically determine the best method based on data characteristics.
  - `exact`: Compute an exact KS statistic.
- **Example**: `--ks_stat_method exact`