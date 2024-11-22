# 1. System Setup 

## 1.1 WSL Setup

## 1.2 Anaconda Setup in your Linux (WSL)

## 1.3 Environment Setup

```
conda create --n drb_osemosys python=3.12
conda env update -f env/environment.yaml
pip install otoole
```

# 2. Workflow Tool


```
conda install -c bioconda -c conda-forge snakemake
```

Some quick codes to get graphs about our snakemake workflow : 

```
snakemake --dag | dot -Tpng -o docs/dag.png
snakemake --filegraph | dot -Tpng -o docs/filegraph.png
snakemake --rulegraph | dot -Tpng -o docs/rulegraph.png
```


# 3. Solvers

## __Glpk__ (free)
We will use this solver to write our Liner Programming (LP) problem (file).

### Installation:
```
conda install -c conda-forge glpk
```

## __Gurobi__ (free academic license)

We will use this solver to write and solve our Linear Programming (LP) problem (file).

### Installation:
>(free license for academic purposes, you need an academic official email id to request a license)
  
The installation process is adopted from this [video](https://www.youtube.com/watch?v=OYuOKXPJ5PI). You can follow the video and collect the syntax from here during the steps.

* Step __i__: [Register to Gurobi Portal](https://portal.gurobi.com/iam/register/?target=https%3A%2F%2Fportal.gurobi.com%2Fiam%2Flicenses%2Frequest)
* Step __ii__: Go to gurobi websites's [Downloads > Gurobi-Software](https://www.gurobi.com/downloads/gurobi-software)
Download tar.gz __installation__ file for "__x64 Linux__".
* Step __iii__: Lets do fun (!!??) stuff with bash cmd \.
  
    __a__. open bash and move the tar.gz file to _/opt_ directory. Assuming your downloaded installer file saved to "_Downloads_" and the name of the file is "_gurobi11.0.0_linux64.tar.gz_"

    ```
    sudo mv ~/Downloads/gurobi11.0.0_linux64.tar.gz /opt
    ```
    __b__. Now your installation file is moved so lets go there by changing directory to "_/opt_"

    ```
    cd /opt
    ```
    __c__. Here we will unzip and extract the installation file materials using the tar cmd
    
    ```
    sudo tar -xzf gurobi11.0.0_linux64.tar.gz
    ```

    __c__. Now we have to set some system variables so that our system knows where to find the gurobi solver files while we call it during our processes. More fun stuff (??!!!) with bash cmd...

    >Careful while copy pating the cmds, one mistake may ruin the process :D 
    
    ```
    export GUROBI_HOME=/opt/gurobi1100/linux64
    export PATH=$GUROBI_HOME/bin:$PATH
    export LD_LIBRARY_PATH=$GUROBI_HOME/lib:"$LD_LIBRARY_PATH"
    ```

    For the __environment variables to be set persistently__, __add the three export commands__ above to your ~/.bashrc file (or equivalent).
   
    Now you are ready to set up the license file!

    __d__. Assuming you registered already to Gurobi portal. Now it's time to REQUEST the license. From the [video](https://www.youtube.com/watch?v=OYuOKXPJ5PI) link we shared ; check carefully from __2:15 mins__ to get through the license key collection and pasting process to bash cmd.

    __e__. !!! __WARNING: You have to be connected to your University Network via direct network connection or vide VPN.__ otherwise the __gurobigetkey__ doesn't connect to the license server.

* Step __iv__. Now the final punch to the bash cmd fun :D 
```
conda install -c gurobi gurobi
```
<I>NOTE: use a specific version if your acquired license is specific to a version e.g.

```
conda install -c gurobi gurobi==11
```