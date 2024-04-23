Docker provides a way to run applications securely isolated in a container, packaged with all its dependencies and libraries. Here's how to use the `gene-coexpress` tool within a Docker container.

## Installation

### Prerequisites
- Ensure [Docker](https://www.docker.com/products/docker-desktop) is installed and running on your system.

### Building the Docker Image
1. Clone the repository and navigate to the directory:
   ```bash
   git clone git@github.com:prantoamt/gene-coexpress.git
   cd gene-coexpress
   ```

2. Build the Docker image from the Dockerfile:
   ```bash
   docker build -t your-image-name .
   ```

## Running the Tool
To analyze your gene expression data, you need to mount the directory containing your TSV files into the Docker container and run the tool as follows:

```bash
docker run --rm -v /path/to/your/data:/data your-image-name --inputfile_1 /data/tumor_data.tsv --inputfile_2 /data/normal_data.tsv --output_path /data/output/network.tsv
```

Replace `/path/to/your/data` with the full path to the directory containing your TSV files on your host machine. The command mounts this directory to `/data` inside the Docker container.

The `--rm` flag automatically removes the container when it exits, and `-v` mounts the host directory to the container directory. Replace `your-image-name` with the name you gave your Docker image during the build process.

The arguments following `your-image-name` are passed to the `gene-coexpress` tool. Adjust the file names and paths as per your dataset. For a detailed parameter explanation, read [this](https://github.com/prantoamt/gene-coexpress/wiki/Parameter-Reference) page.

## Retrieving Output Files
The output files will be written to the mounted directory on your host machine, allowing you to access them even after the Docker container has been removed.