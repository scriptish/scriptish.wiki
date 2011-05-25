There are two test suites, the QUnit test suite and the Mozmill test suite.  The QUnit tests are available at `about:scriptish?test` which means that they can be run by anyone that is capable of installing Scriptish and typing `about:scriptish?test` in to their location bar.  The Mozmill tests require one to install `mozmill`, clone the Scriptish repo, and run the `./test.sh` file within the repo.

So, clearly the QUnit tests are easier to run, but they also have the advantage of being shipped with Scriptish to users, allowing us to run the tests on a greater number of environments. This is why before writing a test you should ask yourself if the test can be shipped to users; if the answer is yes then write a QUnit test, otherwise write a Mozmill test.

## QUnit tests

You can find [the QUnit documentation here](http://docs.jquery.com/Qunit).

Write the tests in `extension/content/test/`.

## Mozmill tests

You can find [the Mozmill documentation here](https://developer.mozilla.org/en/Mozmill).

Write the tests in `tests/mozmill-tests/tests/`. 