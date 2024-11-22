# 1. System Setup 

## 1.1 WSL Setup

## 1.2 Anaconda Setup in your Linux (WSL)

## 1.3 Environment Setup

```
conda create --n drb_osemosys python=3.12
conda env update -f env/environment.yaml
```

# 2. Workflow Tool
```
conda install -c bioconda -c conda-forge snakemake
```

some quick codes to get graphs about our snakemake workflow : 

```
snakemake --dag | dot -Tpng -o docs/dag.png
snakemake --filegraph | dot -Tpng -o docs/filegraph.png
snakemake --rulegraph | dot -Tpng -o docs/rulegraph.png
```

