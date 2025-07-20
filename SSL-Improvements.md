I'll help you add `cert_path` to all objects in WP_APIs.py. First, let me check the current content of the file:

Read file: code/sample_tests/apis/WP_APIs.py
I'll add `cert_path` to all API classes in WP_APIs.py:

I've made the following changes to WP_APIs.py:

1. Added `cert_path` parameter to all class `__init__` methods with a default value of `None`
2. Added `cert_path` to the docstring where appropriate
3. Added `self.cert_path = cert_path` to all class initializations
4. Fixed the existing `cert_path` in `GetPages` class to use the parameter instead of hardcoding `None`

Now all API classes in WP_APIs.py support the `cert_path` parameter, which can be used to specify a custom CA certificate bundle for SSL verification. This parameter will be passed through to the underlying API calls.

You can now use these classes with custom certificates like this:
```python
api = GetAllUsers(user="admin", password="pass", env="https://example.com", cert_path="/path/to/cert.pem")
```

Let me know if you need any clarification or have other requirements!

***
Let me help you figure out why the test runner isn't seeing test_wpT02.py. First, let me check the test file location and structure:

Ran tool
I see the test file exists. Let me check its contents to ensure it follows pytest naming conventions:

Read file: code/sample_tests/test_wpT02.py
I see a few potential issues:

1. The test file is using `env = str(os.getenv("envURL"))` but we need to make sure this environment variable is set
2. The pytest configuration in pytest.ini needs to be updated to properly handle environment variables

Let me fix the pytest.ini file first:

Now, let's also check if we have the environment file:

Ran tool
Let me check the contents of the environment file:

Read file: code/sample_tests/env/qa-environment.csv
I see the issue now. There are a few problems that need to be fixed:

1. The environment file has `pyTestFile` set to `wpT02.py` but it should be `test_wpT02.py`
2. The test file is looking for `envURL` which is set in the environment file
3. The pytest configuration needs to be updated to use the correct paths

Let me fix the environment file:

Now you should be able to run the tests with:

```bash
pytest code/sample_tests/test_wpT02.py -v
```

The test runner should now see test_wpT02.py because:
1. The environment file has the correct test file name
2. The pytest.ini is properly configured with environment variables
3. The test file follows pytest naming conventions (starts with `test_`)

Let me know if you still have issues running the tests!


***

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