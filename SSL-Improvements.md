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
