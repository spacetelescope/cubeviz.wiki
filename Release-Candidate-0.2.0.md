# Install Miniconda
Follow the [installation instructions](https://conda.io/miniconda.html) found on the Miniconda website. When asked whether miniconda should be appended to your system PATH, make sure to select yes.

Note that we have encountered issues with older versions of miniconda, so if you already have it installed, it might be a good idea to update.

# Installation

Once you have miniconda installed you can install the cubeviz package. You can do this in any directory on your computer since it will automatically be installed in your conda folder.  

1. Download the script:

```
$ wget --no-check-certificate -O cubeviz-rc1.sh https://gist.githubusercontent.com/brechmos-stsci/604cc2a5a5fb679e9facaaa1450a5663/raw/02c0a1d36d44a4256d9aa38273885d2b8f65ec99/cubeviz-rc1.sh

```

-- or --

```
$ curl -o cubeviz-rc1.sh https://gist.githubusercontent.com/brechmos-stsci/604cc2a5a5fb679e9facaaa1450a5663/raw/02c0a1d36d44a4256d9aa38273885d2b8f65ec99/cubeviz-rc1.sh

```

2. Run the script:
```
$ sh cubeviz-rc1.sh
```

Should take 5-7 minutes to update...

3. Activate the environment
```
$ source activate cubeviz-rc1
```

4. Run cubeviz
```
$ cubeviz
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