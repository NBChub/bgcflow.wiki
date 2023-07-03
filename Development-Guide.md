# Pre-commits
For continuous integration, enable `pre-commit` by:
```bash
pre-commit
```

# Unit test
To run unit test:
```bash
pytest --cov=.tests/unit .tests/unit/
```

PS: might need to do `pip install pytest-cov`