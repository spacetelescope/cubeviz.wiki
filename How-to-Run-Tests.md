First, you must install `pytest-astropy` and `pytest-qt` in your virtual environment using `pip install pytest-astropy pytest-qt`.

Second, to run the tests:
  * Run the command `./setup.py test` (or `python setup.py test`) from the top-level directory

Note, when you run the test command you **will** get errors if the cubeviz instance that pops up is not in the forefront. (I tried running the tests and then went to another window and started typing and there were a bunch of errors in the tests. Re-ran with the cubeviz instance in the foreground and all was good.)