
# Setting up the development environment

In order to contribute to the code you will most likely have to set up your own local development environment. To achieve this we bid two options:

- [Manually](#manually)
- [With a .devcontainer](#using-docker-.devcontainer)

## Manually

If you cannot use the [.devcontainer](#using-docker-.devcontainer) it is still possible to set up your development environment manually. This requires that your system has a python or `conda` distribution.

> [!IMPORTANT] 
>In compliance with Deltares open-source policy it is required to use either [miniforge](https://github.com/conda-forge/miniforge) or [micromamba](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html) as they both have conda-forge as the default package channel. If you wish to use another conda distribution please make sure the default channel is set to conda-forge to avoid issues with Deltares open-source policy.

### Steps

1. Checkout the code from github in a directory of your choice. You can either do this by downloading the source zip or (better) using git, for instance:
    ```bash
    cd C:\repos
    git clone https://github.com/Deltares/Koswat.git koswat
    ```
    | Note, the above steps are based on a Windows setup. If you are not familiar with Git we recommend using the [GitHub desktop tool](https://desktop.github.com/).

2. Navigate to your Koswat repository and then install the koswat package with your preferred step:

    1. With [Miniforge](https://conda-forge.org/miniforge/) (our recommendation):    
        ```bash
        cd C:\repos\koswat
        conda env create -f .devcontainer\environment.yml
        conda activate koswat_env
        poetry install
        ```
    2. With `pypi`:
        ```bash
        cd C:\repos\koswat
        pip install .
        ```
        | Note, this will not install `Poetry`, which is required to properly maintain the interdependencies of `Koswat` tool.


## Using Docker .devcontainer

TODO