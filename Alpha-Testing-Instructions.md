These instructions are for alpha testers of `cubeviz` to ensure that they have the latest development version of `cubeviz` and all of its dependencies.

## Install Miniconda
Follow the [installation instructions](https://conda.io/docs/user-guide/install/index.html#regular-installation) found on the `miniconda` website. When asked whether `miniconda` should be appended to your system `PATH`, make sure to select `yes`.

_**Note that we have encountered issues with older versions of `miniconda`, so if you already have it installed, it might be a good idea to update.**_

## Create a New Environment
We currently recommend that testers should create a fresh test environment every time they wish to experiment with the latest development version of `cubeviz`.

1. Copy the contents of the [test-environment.yml](https://raw.githubusercontent.com/drdavella/cubeviz/2eac558dafc529d9aad4c62a8c17991004480168/test-environment.yml) file to a new file called `test-environment.yml` on your system.
2. Create a new conda environment with the following command:
```bash
$ conda env create -f /path/to/test-environment.yml
```

By default, this will create a new conda environment called `cubeviz-testing`.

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
$ conda env remove <environment name>
```