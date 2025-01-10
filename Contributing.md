
# Setting up the development environment

In order to contribute to the code you will most likely have to set up your own local development environment. To achieve this we bid two options:

- [Manually](#manually)
- [With a .devcontainer](#using-docker-devcontainer)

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
    > Note, the above steps are based on a Windows setup. If you are not familiar with Git we recommend using the [GitHub desktop tool](https://desktop.github.com/).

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
        > Note, this will not install `Poetry`, which is required to properly maintain the interdependencies of `Koswat` tool.


## Using Docker .devcontainer

Our `.devcontainer` provides a quick way to set up your development environment. You can use it in two ways:

- [With VSCode](#using-vscode-docker-extension)
- [With codespaces](#using-codespaces)

Please contact any of our maintainers if either of the options do not work as expected.

### Using VSCode docker extension

Our `.devcontainer` has been tested and verified to work in VSCode, it is our recommended way to work for newcomers or inexperienced developers. If you do not have VSCode, and do not want to, but still want to contribute without "getting your hands dirty" please refer to our [Using codespaces](#using-codespaces) guideline.

#### Requirements

To successfully run the `.devcontainer` please ensure you meet the following criteria:

- VSCode installed in your system. [Download link](https://code.visualstudio.com/).
  - Dev Containers plugin. [Installation link](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
- Docker desktop installed in your system. [Download link](https://www.docker.com/products/docker-desktop/).
  - Start the application and follow the initial configuration steps.
- (Optional) A Git credentials manager. 
    - We recommend GitHub desktop ([Download link](https://desktop.github.com/download/)).
    - Once installed, go to `File > Options > Advanced` and check `Use Git Credential Manager`.

> [!Note]
> Without GitHub desktop, or any other Git credentials manager, you will have to manually set up your git credentials in the docker container.

#### Steps

_This section assumes the previous requirements are met_
Most of these steps can be followed in the [official vscode documentation](https://code.visualstudio.com/docs/devcontainers/containers) as well.

1. Checkout in a local directory the koswat repository, for instance `D:\repos\koswat`.
2. Start the docker desktop engine.
3. Start VSCode (as `admin` if possible) and open the `D:\repos\koswat` directory.
    - This will be our `workspace` now.
4. Press `F1` a command line will appear.
    - Select `Dev Containers: Reopen in Container`, `Rebuild and Reopen in Container` might work as well.
    - The container will star to set up, this might take a few minutes.
5. VSCode should be now reopened in a container.
    - You will see in the top of VSCode something similar to: `app[Dev Container: koswat_dev_container @ desktop-linux]`
    - On the explorer you should see the entire, unmodified, checkout.
    - Verify the test explorer discovers all the available tests for Koswat.
      - Try running and debugging them as well.
    - Verify both "Git" extension and the "terminal" (`bash`) allow you to commit and push changes.
      - Before pushing any changes **ensure** everything is sync (you should not have changes relative to the checkout at this point).

### Using codespaces

Codespaces is a GitHub supported feature to develop using the repository's configuration at `.devcontainer`. More information can be read in the official [Developing in a codespace - GitHub documentation](https://docs.github.com/en/codespaces/developing-in-a-codespace/developing-in-a-codespace). You can access to it either by:

- [Koswat's codespace quickstart link](https://codespaces.new/Deltares/Koswat?quickstart=1),

- Manually setting up a codespace via the "Code" dropdown.
    |![koswat_codespaces](https://github.com/user-attachments/assets/03dd84b2-15bc-4793-bd8d-ae63dc1f785a)|
    |-|
    | Codespaces dropdown screenshot|




