Fortunately the two big components of h ([annotator](https://github.com/okfn/annotator) and [annotator-store](https://github.com/okfn/annotator-store)) have excellent test suites. The [annotator](https://travis-ci.org/okfn/annotator) and [annotator-store](https://travis-ci.org/okfn/annotator) tests are run by [Travis-CI](https://travis-ci.org) when code is pushed to Github. If you have a fork of either of these projects for development purposes you can log in to Travis-CI and enable your repository, so that the tests are run when you push to your fork on Github.

To support development of h we have some [functional tests](https://en.wikipedia.org/wiki/Functional_testing) and [unit tests](https://en.wikipedia.org/wiki/Unit_testing) as well. Functional tests use [Selenium](http://docs.seleniumhq.org/) to test a real live instance of h running in a browser. Unit tests are for testing a smaller component of h in relative isolation. When hacking on h we strongly encourage that you design your code so that it can be tested, and that your pull requests for new functionality include some kind of tests. 

You should be able to find the tests in the tests directory in your repository. We are using [pytest](http://pytest.org/latest/) to discover and run them. To make it easy to run both sets of tests in your development environment you just need to:

    make test

Unit Tests
----------

pytest allows you to write unit tests as a very simple function, or using [xUnit](https://en.wikipedia.org/wiki/XUnit) style. Here is an example of a simple test function that ensures that the h module can be loaded:

```python
def test_loaded():
    import h
    assert True
```

However if your test involves the database at all you will probably want to write a xUnit style test with unittest, so that you don't have to set up the test database yourself. Here's an example of writing a unit test that tests that user passwords are encrypted in the database:

```python
from h.models import User
from . import AppTestCase

class UserTest(AppTestCase):

    def test_password_encrypt(self):
        """make sure user passwords are stored encrypted instead of plain text
        """
        u1 = User(username=u'test', password=u'test', email=u'test@example.org')
        assert u1.password != 'test'
        self.db.add(u1)
        self.db.flush()
        assert u1.password == 'test'
```

Do you see how `UserTest` extends `AppTestCase` instead of `unittest.TestCase`? This will automatically create and teardown a test database for each test. As you can see in UserTest, if you need to access the database itself during your test the `sqlalchemy.orm.session.Session` is available via the `db` property on the TestCase. 

One other thing to note in both the function and class based approaches is you can use assert statements in your tests. pytest will [make sure](http://pytest.org/latest/assert.html#assert-with-the-assert-statement) to print something useful if your test fails for some reason.

Functional Tests
----------------


