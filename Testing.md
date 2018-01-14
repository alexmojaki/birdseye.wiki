Run `python setup.py test` to install test requirements and run all tests with a single Python interpreter. You will need to have [`phantomjs`](http://phantomjs.org/download.html) installed, e.g. via `npm install --global phantomjs`.

Run [`tox`](https://tox.readthedocs.io/en/latest/) (`pip install tox`) to run tests on all supported versions of Python: 2.7, 3.5, and 3.6. You must install the interpreters separately yourself.

Pushes to GitHub will trigger a build on Travis to run tests automatically. This will run `misc/travis_test.sh`.

## Browser screenshots for test failures

`test_interface.py` runs a test using selenium and phantomjs. If it fails, it produces a file `error_screenshot.png` which is helpful for debugging the failure locally. If the test only fails on travis, you can use the `travis_screenshot.py` script to obtain the screenshot. See the module docstring for details.