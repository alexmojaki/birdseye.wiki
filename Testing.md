Run `python setup.py test` to install test requirements and run all tests with a single Python interpreter. You will need to have [`phantomjs`](http://phantomjs.org/download.html) installed, e.g. via `npm install --global phantomjs`.

Run [`tox`](https://tox.readthedocs.io/en/latest/) (`pip install tox`) to run tests on all supported versions of Python: 2.7, 3.5, and 3.6. You must install the interpreters separately yourself.

Pushes to GitHub will trigger a build on Travis to run tests automatically. This will run `misc/travis_test.sh`.

## `test_against_files`

One of the tests involves comparing data produced by the debugger to the contents of golden JSON files. This produces massive diffs when the tests fail. To read these I suggest redirecting or copying the output to a file and then doing a regex search for `^-` or `^+` to find the actual differences.

If you're satisfied that the code is doing the correct thing and the golden files need to be updated, look for the `if 1:` in the test method and change it to `if 0:`, then rerun the tests. This will write to the files instead of comparing to them. Since there are files for each version of python, you will need to run the tests on all supported interpreters, so tox is recommended.

## Browser screenshots for test failures

`test_interface.py` runs a test using selenium and phantomjs. If it fails, it produces a file `error_screenshot.png` which is helpful for debugging the failure locally. If the test only fails on travis, you can use the `travis_screenshot.py` script to obtain the screenshot. See the module docstring for details.