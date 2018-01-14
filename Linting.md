None of this is strictly required, but may help spot errors to improve the development process.

# Linting Python using mypy (type warnings)

The code has type hints so that `mypy` can be used on it, but there are many false warnings for various reasons. To ignore these, use the `misc/mypy_filter.py` script. The docstring explains in more detail.

# Linting JavaScript using gulp and eslint

1. Install `npm`
2. Change to the `gulp` directory.
3. Run `install-deps.sh`.
4. Run `gulp`. This will lint the JavaScript continuously, checking every time the files change.