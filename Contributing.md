
# Setting up a development environment

In order to contribute to the code you will most likely have to set up your own local development environment. To achieve this we bid two options:

- [Using a python distribution](#using-a-python-distribution)
- [Using a conda distribution](#using-a-conda-distribution)
- **(Preferred)** [Using a .devcontainer](#using-docker-devcontainer)
  - [Using Docker](#using-docker)
  - [Using VSCode](#using-vscode-docker-extension)
  - [Using codespaces](#using-codespaces)

## Using a python distribution

[!warning] We recommend developing using a [conda environment](#using-a-conda-distribution) or a [.devcontainer](#using-docker-devcontainer), proceed at your own risk.

1. Checkout the code from github in a directory of your choice. You can either do this by downloading the source zip or (better) using git, for instance:
    ```bash
    cd D:\repos
    git clone https://github.com/Deltares/Koswat.git koswat
    ```
    > Note, the above steps are based on a Windows setup. If you are not familiar with Git we recommend using the [GitHub desktop tool](https://desktop.github.com/).

2. Navigate to your Koswat repository and then install the koswat package with `pypi`:
    ```bash
    cd D:\repos\koswat
    pip install . -e
    ```
    > `-e` is the way to indicate the package is installed in "edit" mode.

    > Note, this will not install `Poetry`, which is required to properly maintain the interdependencies of `Koswat` tool.

3. You should now be able to run and debug your woking copy of Koswat.

## Using a conda distribution

> [!IMPORTANT] 
>In compliance with Deltares open-source policy it is required to use either [miniforge](https://github.com/conda-forge/miniforge) or [micromamba](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html) as they both have conda-forge as the default package channel. If you wish to use another conda distribution please make sure the default channel is set to conda-forge to avoid issues with Deltares open-source policy.

If you cannot use the [.devcontainer](#using-docker-.devcontainer) it is still possible to set up your development environment manually. This requires that your system has a python or `conda` distribution. This section will cover how to set up the development environment using miniforge, check the [appendix](#appendix) on how to install or migrate it.

### Steps

1. Checkout the code as in [using a conda distribution step 1](#using-a-conda-distribution).

2. Navigate to your Koswat repository and then install and activate the environment with `conda` :
  ```bash
  cd C:\repos\koswat
  conda env create -f .devcontainer\environment.yml
  conda activate koswat_env
  poetry install
  ```
    > `-f` (--FILE) is the argument to define which file will be used to install the environment.

    > You can use `-p` (--PREFIX) to define the name and location of the environment prefix.

3. Install koswat now using `poetry` (you could also do it with `pypi` as [previously seen](#using-a-python-distribution)):
  ```bash
  poetry install
  ```

## Using Docker .devcontainer

Our `.devcontainer` provides a quick way to set up your development environment. You can use it in two ways:

- [Using Docker](#using-docker)
- [Using VSCode](#using-vscode-docker-extension)
- [Using codespaces](#using-codespaces)

Please contact any of our maintainers if either of the options do not work as expected.

### Using docker

> [!IMPORTANT] In compliance with Deltares open source policy, we will be using [podman desktop](https://podman-desktop.io) instead of [Docker desktop].

1. Download, install and configure podman desktop.(Check the [podman appendix](#install-podman)).

2. Run podman desktop in the background.

3. Install the docker image in any of these ways:
    1. Building and running the image yourself.
        ```cmd
        docker build -t koswat_dev .devcontainer
        ```

    2. Pulling the pre-built image from `containers.deltares.nl/gfs-dev/koswat_dev:latest`.
        ```cmd
        docker pull containers.deltares.nl/gfs-dev/koswat_dev:latest
        ```

4. Now you can simply run via command line: 
    ```cmd
    docker run -it -v {your_koswat_checkout_dir}:/usr/src/app -v koswat_docker_env:/usr/src/.env koswat_dev /bin/sh -c "poetry config virtualenvs.create false --local && poetry install"
    ```
    >`-v {your_koswat_checkout_dir}:/usr/src/app` will mount your koswat checkout directory into a local directory of the docker container.
    
    > `-v {koswat_docker_env:/usr/src/.env` will create a volume that will allow you to persist your conda environment throughout different docker terminals. You may skip this command if you only want a "one time" execution.
    
    >`-c "poetry config virtualenvs.create false --local && poetry install"` Installs the contents of `{your_koswat_checkout_dir}`, **it is required** to disable the virtual creation of environments from `poetry`.


### Using VSCode docker extension

Our `.devcontainer` has been tested and verified to work in VSCode, it is our recommended way to work for newcomers or inexperienced developers. If you do not have VSCode, and do not want to, but still want to contribute without "getting your hands dirty" please refer to our [Using codespaces](#using-codespaces) guideline.

#### Requirements

To successfully run the `.devcontainer` please ensure you meet the following criteria:

- VSCode installed in your system. [Download link](https://code.visualstudio.com/).
  - Dev Containers plugin. [Installation link](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
- Podman desktop installed in your system. (Check the [podman appendix](#install-podman)).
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
2. Start the podman desktop engine.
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


# Appendix


## Install miniforge

Installation steps for miniforge (for Windows) if no `conda` or `miniforge` distribution is installed:
1. Uninstall / remove everything related to your previous `conda` distribution (if you only installed the cli removing the directory should suffice).
    - Delete the related entries from the Environment (PATH) variables.
2. Download and install miniforge you using the windows installer from their [latest release](https://github.com/conda-forge/miniforge/releases/latest). 
    - The `.exe` you are looking for should be something like `Miniforge3-Windows-x86_64.exe`.
    - Simply run the .exe once downloaded.
    - It is recommended to install it directly under `C:\miniforge`.
3. Update the `PATH` environment variables to include: `C:\miniforge` and `C:\miniforge3\condabin`.
    - Restart your system for ensuring everything works fine.


## Migrate miniforge

1. Remove the current environment, to avoid conflicts or not having the required dependencies (as the requested python version) we suggest to completely remove your environment. Aside from manually deleting the directory where the environment is located, you can do this [via command line](https://docs.conda.io/projects/conda/en/latest/commands/env/remove.html) as follows:
    1. Check your environments: `conda env list`.
    2. With a prefix: `conda env remove -p {path of your environment prefix}`.
    3. (Or) With a name: `conda env remove -n {name of your environment}`.
2. Ensure your base installation of conda has the latest python packages.
    ```bash
    conda activate base
    conda update -n base python -c conda-forge
    ```
    > `conda update -n base` will Update the `base` environment in your machine with the latest version of `python` via the `-c conda-forge` channel.
3. Install ra2ce development environment in your local checkout.
    ```bash
    cd {your ra2ce checkout dir}
    conda env create -f .config/environment.yml -p .env
    ```
4. Install ra2ce package.
    ```bash
    poetry install
    ```

## Install Podman

TODO (sorry 😄 )
- [podman desktop]([https://podman-desktop.io/downloads/windows/)