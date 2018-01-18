First, you must install `pytest-qt` in your virtual environment using `pip install pytest-qt`.

Second, to run the tests:
  * Go to the directory in cubeviz that contains the `cubeviz.py` file
  * Run `python -m pytest`

Note, when you run the `python -m pytest` you might get errors if the cubeviz instance that pops up is not in the forefront. (I tried running the tests and then went to another window and started typing and there were a bunch of errors in the tests. Re-ran with the cubeviz instance in the foreground and all was good.)