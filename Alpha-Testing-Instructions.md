These instructions are for alpha testers of `cubeviz` to ensure that they have the latest development version of `cubeviz` and all of its dependencies.

We will first create a Python environment where we will install Cubeviz and its dependencies.  The Python environment is created using a package called Miniconda.  So, first you will install Miniconda. Next you will download a file which has all of the information in order to install Cubeviz in an environment within Miniconda.

## Install Miniconda
Follow the [installation instructions](https://conda.io/docs/user-guide/install/index.html#regular-installation) found on the `miniconda` website. When asked whether `miniconda` should be appended to your system `PATH`, make sure to select `yes`.

_**Note that we have encountered issues with older versions of `miniconda`, so if you already have it installed, it might be a good idea to update.**_

## Create a New Environment
We currently recommend that testers should create a fresh test environment every time they wish to experiment with the latest development version of `cubeviz`.

1. Download this file [test-environment.yml](https://raw.githubusercontent.com/spacetelescope/cubeviz/master/test-environment.yml)  (Right click on the link and save file)
2. Create a new conda environment with the following command:
```bash
$ conda env create -f /path/to/test-environment.yml
```

This will create a new conda environment called `cubeviz-testing`.

If you want a different environment name, then you can do:
```bash
$ conda env create -n <environment name> -f /path/to/test-environment.yml
```
where `<environment name>` is the name of the environment.


3. Use the following command to activate the new environment:
```bash
$ source activate cubeviz-testing
```

4. Launch cubeviz:
```bash
$ cubeviz
```

5. When finished, deactivate the `cubeviz-testing` environment:
```bash
$ source deactivate
```

## Managing environments
The following conda commands can be used to manage your environments.

#### Listing all available environments
```bash
$ conda env list
```

#### Removing an environment
You cannot remove an environment that is currently active
```bash
$ conda env remove -n <environment name>
```

## Updating the Enviornment
T0 update the environment using the `.yml` file please use the following command:
```
conda env update -f test-environment.yml
``` 