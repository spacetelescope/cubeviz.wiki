These instructions are for alpha testers of `cubeviz` to ensure that they have the latest development version of `cubeviz` and all of its dependencies.

We will first create a Python environment where we will install Cubeviz and its dependencies.  The Python environment is created using a package called Miniconda.  So, first you will install Miniconda. Next you will download and run a script that creates a new, isolated Miniconda environment with the development version of Cubeviz and all of its dependencies. You can then activate this environment and run Cubeviz!

## Install Miniconda
Follow the [installation instructions](https://conda.io/docs/user-guide/install/index.html#regular-installation) found on the `miniconda` website. When asked whether `miniconda` should be appended to your system `PATH`, make sure to select `yes`.

_**Note that we have encountered issues with older versions of `miniconda`, so if you already have it installed, it might be a good idea to update.**_

## Create a New Cubeviz Test Environment


_**Below is a new method (as of Feb 5, 2018) to install `cubeviz` for testers. You can delete your old conda cubeviz test environments as this uses a new conda environment name.**_


1. Download this file [create_cubeviz_test_env](https://raw.githubusercontent.com/spacetelescope/cubeviz/master/scripts/create_cubeviz_test_env)  (Right click on the link and save file or use `wget --no-check-certificate https://raw.githubusercontent.com/spacetelescope/cubeviz/master/scripts/create_cubeviz_test_env` on the command line)
2. Open a terminal and change directory to where you saved the file
3. Create a new cubeviz test conda environment with the following command:
```bash
$ sh create_cubeviz_test_env
```

This will create a new conda environment called `test-cubeviz-conda`.

## Use the Cubeviz Test Environment

1. Use the following command to activate the new environment:
```bash
$ source activate test-cubeviz-conda
```

2. Launch cubeviz:
```bash
$ cubeviz
```

3. When finished, deactivate the `test-cubeviz-conda` environment:
```bash
$ source deactivate
```

## Update a Your Cubeviz Test Environment

1. Go into your `conda test-cubeviz-conda` environment if you are not in it already:
```bash
$ source activate test-cubeviz-conda
```

2. Update your environment by running the `update_cubeviz_test_env` script. This script should automatically be available from within your test environment, so there's no need to download it:

```bash
$ update_cubeviz_test_env
```

The conda package manager will find packages with changes and update them in your environment.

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
