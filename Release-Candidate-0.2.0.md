# Install Miniconda
Follow the [installation instructions](https://conda.io/miniconda.html) found on the Miniconda website. When asked whether miniconda should be appended to your system PATH, make sure to select yes.

Note that we have encountered issues with older versions of miniconda, so if you already have it installed, it might be a good idea to update.

# Installation

Once you have miniconda installed you can install the cubeviz package. You can do this in any directory on your computer since it will automatically be installed in your conda folder.  To do this you will need to be in a conda environment.  If you do not have a conda environment, you can create one using:
```
$ conda create -n <environment name> python=3.6
```

If you have a conda environment you are going to install cubeviz into then you can activate your environment as:
```
$ source activate <environment name>
```

For the `<environment name>` above you can use almost anything, for example `cubeviz-rc`.  So the source activate would be `source activate cubeviz-rc`

Once you are in an environment you can install cubeviz using:

```
$ conda install -c http://ssb.stsci.edu/astroconda cubeviz
```

# Running CubeViz

You can start CubeViz and use the GUI to import your data. To start CubeViz run:
```
$ cubeviz
```

Or you can simply call CubeViz and pass your data as parameter as follows 

```
$ cubeviz ~/path/to/local/data.fits.gz
```

# Test Data

You can download an example cube here: [MaNGA Cube](https://data.sdss.org/sas/dr13/manga/spectro/redux/v1_5_4/7495/stack/manga-7495-12704-LOGCUBE.fits.gz).
It is from the [MaNGA Galaxy survey](http://www.sdss.org/surveys/manga/).

# Uninstalling 
First deactivate your environment
```
$ source deactivate
```

Then remove the CubeViz environment as follows

```
$ conda env remove -n <environment name>
```