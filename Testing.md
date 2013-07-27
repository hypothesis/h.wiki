Fortunately the two big components of h ([annotator](https://github.com/okfn/annotator) and [annotator-store](https://github.com/okfn/annotator-store)) have excellent test suites. The [annotator](https://travis-ci.org/okfn/annotator) and [annotator-store](https://travis-ci.org/okfn/annotator) tests are run by [Travis-CI](https://travis-ci.org) when code is pushed to Github. If you have a fork of either of these projects for development purposes you can log in to Travis-CI and enable your repository, so that the tests are run when you push to your fork on Github.

To support development of h we have some [functional tests](https://en.wikipedia.org/wiki/Functional_testing) and [unit tests](https://en.wikipedia.org/wiki/Unit_testing) as well. Functional tests use [Selenium](http://docs.seleniumhq.org/) to test a real live instance of h running using a real browser. Unit tests are for testing a smaller component of h in relative isolation. When hacking on h we strongly encourage that you design your code so that it can be tested, and that your pull requests for new functionality include some kind of tests. 

You should be able to find the tests in the tests directory in your repository. We are using [pytest](http://pytest.org/latest/) to discover and run them. To make it easy to run both sets of tests in your development environment you just need to:

    make test

Unit Tests
----------

pytest allows you to write unit tests as a very simple function, or using [xUnit](https://en.wikipedia.org/wiki/XUnit) style. Here is an example of a simple test that can be found in tests/unit/load.py, that ensures that the h module can be loaded:

```python
def test_loaded():
    import h
    assert True
```

However if your test involves the database at all you will probably want to
write an xUnit style test with unittest, so that you don't have to set up the test database yourself. Here's an example of writing a unit test that tests that user passwords are encrypted in the database:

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

Note that `UserTest` extends `AppTestCase` instead of `unittest.TestCase`. This will automatically create and teardown a test database for each test. As you can see in UserTest, if you need to access the database itself during your test the `sqlalchemy.orm.session.Session` is available via the `db` property on the TestCase. 

One other thing to note in both the function and class based approaches is you can use assert statements in your tests. pytest will [make sure](http://pytest.org/latest/assert.html#assert-with-the-assert-statement) to print something useful if your test fails for some reason.

Functional Tests
----------------

Unlike unit tests functional tests will test an actual running instance of h, rather than some sub-component of h. We use [Selenium's webdriver for Python](https://selenium.googlecode.com/svn/trunk/docs/api/py/index.html) to handle starting up a browser, and controlling it from test code. When you run `make test` the Makefile will handle starting up a test instance of h, and then pointing our tests at it.

If you want you can write the webdriver code yourself, using the existing tests in `tests/functional` as an example. However you might find it easier to start out by using [Selenium IDE](http://docs.seleniumhq.org/projects/ide/) to record a session and save it as a Python webdriver script. Selenium IDE handles the somewhat tedious work of figuring out CSS selectors for the forms to fill in, buttons to click, links to follow. 

To get started with Selenium IDE start up Firefox, and install the [plugin](http://docs.seleniumhq.org/projects/ide/). Also start up an instance of h using the test configuration:

    ./run test.ini

Then point your browser at https://localhost:4000, and start Selenium IDE by clicking on the icon at the upper right.

[[images/selenium-01.png]]

When you click to activate the annotator, you should see that Selenium IDE
records your click.

[[images/selenium-02.png]]

Most tests will require you to be logged in. It is the responsbility of each
test to register, which will log in. You can assume that the user database will
be wiped clean after each test. For consistencies sake it's probably best to use
username `test`, email `test@example.org` and a password of `test`.

[[images/selenium-03.png]]

Once you've logged in you can click around, and Selenium will keep recording
your actions. It can be handy for tests to verify that specific text is 
present on the screen. To do that highlight some text as in this contrived
example where "credentials" is highlighted. Then control click on the highlight
and you should see a menu where you can select `verifyTextPresent credentials`.

[[images/selenium-04.png]]

Once you are happy with your test you can export it to become part of our
automated test suite. Select `File` from the Firefox menu, `Export Test Case As`
then `Python 2 / unittest / WebDriver`.

[[images/selenium-05.png]]

And then save your test to the `tests/functional` directory in your development
environment with a meaningful name like `tests/functional/test_credentials.py`.

[[images/selenium-06.png]]

At this point you will have some new Python code in
`tests/functional/test_credentials.py` but we need to modify it slightly to work
with the rest of our tests. First import `SeleniumTestCase` and modify the
`TestCredentials` class so that it extends `SeleniumTestCase` instead of
`unittest.TestCase`. You can also remove all the methods on `TestCredentials`
except for `test_credentials` unless you notice they are used. This should leave
you with something like:

```python
from selenium import webdriver
import unittest, time, re

from . import SeleniumTestCase

class TestCredentials(SeleniumTestCase):
    
    def test_credentials(self):
        driver = self.driver
        driver.get(self.base_url + "/")
        driver.find_element_by_css_selector("div.tri").click()
        driver.find_element_by_link_text("Sign in").click()
        driver.find_element_by_link_text("Create an account").click()
        driver.find_element_by_css_selector("form[name=\"register\"] > input[name=\"username\"]").clear()
        driver.find_element_by_css_selector("form[name=\"register\"] > input[name=\"username\"]").send_keys("test")
        driver.find_element_by_css_selector("form[name=\"register\"] > input[name=\"email\"]").clear()
        driver.find_element_by_css_selector("form[name=\"register\"] > input[name=\"email\"]").send_keys("test@example.org")
        driver.find_element_by_css_selector("form[name=\"register\"] > input[name=\"password\"]").clear()
        driver.find_element_by_css_selector("form[name=\"register\"] > input[name=\"password\"]").send_keys("test")
        driver.find_element_by_name("sign_up").click()
        self.assertRegexpMatches(driver.find_element_by_css_selector("BODY").text, r"^[\s\S]*credentials[\s\S]*$")

```

Selenium IDE is DOM based, and unfortunately doesn't record when you've left one
frame and gone into another. Since h embeds the Annotator as an iframe we need 
to manually tell Selenium that we're clicking around in the Annotator iframe. To
make this easier `SeleniumTestCase` provides the `Annotator` context manager 
that you can put around your interactions that are in the Annotator iframe. The
context manager will handle changing the context to the iframe, and then back
again. Here's the modified script:

```python
from selenium import webdriver
import unittest, time, re

from . import SeleniumTestCase, Annotator

class TestCredentials(SeleniumTestCase):
    
    def test_credentials(self):
        driver = self.driver
        driver.get(self.base_url + "/")

        with Annotator(driver):
            driver.find_element_by_css_selector("div.tri").click()
            driver.find_element_by_link_text("Sign in").click()
            driver.find_element_by_link_text("Create an account").click()
            driver.find_element_by_css_selector("form[name=\"register\"] > input[name=\"username\"]").clear()
            driver.find_element_by_css_selector("form[name=\"register\"] > input[name=\"username\"]").send_keys("test")
            driver.find_element_by_css_selector("form[name=\"register\"] > input[name=\"email\"]").clear()
            driver.find_element_by_css_selector("form[name=\"register\"] > input[name=\"email\"]").send_keys("test@example.org")
            driver.find_element_by_css_selector("form[name=\"register\"] > input[name=\"password\"]").clear()
            driver.find_element_by_css_selector("form[name=\"register\"] > input[name=\"password\"]").send_keys("test")
            driver.find_element_by_name("sign_up").click()

        self.assertRegexpMatches(driver.find_element_by_css_selector("BODY").text, r"^[\s\S]*credentials[\s\S]*$")

```

At this point you should be able to run your new functional test with a:

     make test
