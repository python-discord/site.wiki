Unit-testing executes the project code and makes sure it runs. 

It's a good way to verify that code changes still give the expected outcome.

## Prerequisites

To run unit tests, make sure to install the required libraries defined in `requirements-ci.txt`.

>pytest requires admin/root privileges to install

```bash
pip install -r requirements-ci.txt
# or
python3.6 -m install -r requirements-ci.txt
```
## Run the tests

The tests are defined in the root of the project and is called `app_test.py`

to run all the tests simply execute pytest like so:

```
pytest app_test.py --cov .
```

and you should see the following output:

```
==================== test session starts ====================

platform linux -- Python 3.6.3, pytest-3.4.0, py-1.5.2, pluggy-0.6.0
rootdir: /vagrant, inifile:
plugins: cov-2.5.1
collected 19 items

app_test.py ...................                                                                                                      [100%]

------ coverage: platform linux, python 3.6.3-final-0 -------
Name                                      Stmts   Miss  Cover
-------------------------------------------------------------
pysite/__init__.py                            7      0   100%
pysite/base_route.py                         58      1    98%
pysite/constants.py                          14      0   100%
pysite/database.py                           92     40    57%
pysite/decorators.py                         43      3    93%
pysite/mixins.py                             21      2    90%
pysite/route_manager.py                      53     24    55%
pysite/views/__init__.py                      0      0   100%
pysite/views/api/__init__.py                  0      0   100%
pysite/views/api/bot/__init__.py              0      0   100%
pysite/views/api/bot/tag.py                  22      0   100%
pysite/views/api/bot/user.py                 16      0   100%
pysite/views/api/healthcheck.py               7      0   100%
pysite/views/api/index.py                     7      0   100%
pysite/views/error_handlers/http_404.py       7      0   100%
pysite/views/error_handlers/http_5xx.py       7      0   100%
pysite/views/main/__init__.py                 0      0   100%
pysite/views/main/datadog.py                  7      0   100%
pysite/views/main/index.py                    6      0   100%
pysite/views/main/invite.py                   7      0   100%
pysite/views/main/ws_test.py                  7      0   100%
pysite/views/staff/__init__.py                0      0   100%
pysite/views/staff/index.py                   6      0   100%
pysite/views/tests/__init__.py                0      0   100%
pysite/views/tests/index.py                  13      0   100%
pysite/views/ws/__init__.py                   0      0   100%
pysite/views/ws/echo.py                      17      7    59%
pysite/websockets.py                         29     13    55%
-------------------------------------------------------------
TOTAL                                       446     90    80%

================= 19 passed in 0.58 seconds =================
```

## Generate a HTML report

A html report can be generated that highlights all the code that has not been touched by unit tests.

This helps identify what code that needs testing!

```
pytest app_test.py --cov . --cov-report=html
```

Now open the `htmlcov/index.html` file with your browser, and you're presented with a simple navigation interface to each file run by tests.

## Excluding lines

If a particular line of code just won't be covered by unit tests because of python trickeries, it's possible to add a comment that excludes that particular line from the overall coverage percentage.

```python
def func(x):
  return x+1  # pragma: no cover
```
This excludes the `return` line and will not count against the overall coverage percentage.

## Excluding files

If you feel particularly lazy about not wanting to test your code, you can exclude an entire file.

1. Open the file called `.coveragerc`
2. append `pysite/mycode.py` to `omit = ` with a comma separation

example

```
[run]
omit = /usr/*, gunicorn_config.py, deploy.py, app_test.py, app.py
```

## Gotcha's

To make it easy to write unit testing, it's a good idea to have many functions in your code.

A monolith function with a lot of if/else statements can get tricky to test.

Testing code should be as easy as possible!