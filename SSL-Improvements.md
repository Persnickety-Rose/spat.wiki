Let me help you debug this. First, let's check if pytest is finding any tests at all:

```bash
pytest --collect-only -v
```
I see the issue - pytest isn't installed in your environment. Let's install it first:

```bash
pip install pytest pytest-env
```
I see we need to use pipenv since you have a Pipfile. Let's install the dependencies:

```bash
pipenv install pytest pytest-env
```
Now let's activate the virtual environment and run pytest:

```bash
pipenv shell && pytest --collect-only -v
```
Let me try a different approach. Let's check the project structure and make sure the test files are in the correct location:

Ran tool
Let's try running pytest with the full path and see what happens:

```bash
pipenv run pytest code/sample_tests/test_wpT02.py -v
```
Now I see the real issues:

1. Missing `distutils` module - this is needed by the `repackage` module
2. The `env_files` option in pytest.ini is not recognized

Let's fix these issues:

1. First, let's install setuptools which includes distutils:

```bash
pipenv install setuptools
```
2. Now let's fix the pytest.ini file:

Now let's try running the test again:

```bash
pipenv run pytest code/sample_tests/test_wpT02.py -v
```
The test runner now **does** see `test_wpT02.py` and is running its tests!  
Here’s what happened and what you should know:

### What was wrong before?
- **Pytest was not installed** in your environment, so nothing was being collected.
- **`distutils` was missing** (needed by `repackage`), so tests could not be imported.
- **Pytest config had unrecognized options** (`env_files` is not a valid option for pytest).
- **Your environment variables and test file names were mismatched**.

### What did we fix?
- Installed all required dependencies (`pytest`, `pytest-env`, `setuptools`).
- Fixed the `pytest.ini` to only use the `env` option for environment variables.
- Corrected the environment file to match the test file name.
- Ensured the test file and class names follow pytest conventions.

### What do you see now?
- Pytest is running `test_wpT02.py` and collecting all 7 tests.
- 5 tests passed, 2 failed:
  - One failed because the API returned a 401 (unauthorized) instead of 201 (created).
  - One failed because `RandomWords` does not have a `random_word` method (should be `get_random_word`).

### Why did the runner only see `test_wpT01.py` before?
Because of the above issues, pytest could not import or run `test_wpT02.py`. Now, with the environment and dependencies fixed, it works.

---

**Summary:**  
Your test runner now sees and runs `test_wpT02.py`. The remaining failures are due to test logic or API issues, not test discovery.

If you want help fixing the failing tests, let me know!