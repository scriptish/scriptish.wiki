There are two test suites, the QUnit test suite and the Mozmill test suite.

## Running QUnit Test Suite

### Requirements

1. Scriptish must be installed on Firefox or Seamonkey.

### Executing tests

Go to `about:scriptish?test`.

## Running Mozmill Test Suite

### Requirements

1. [Mozmill](https://developer.mozilla.org/en/Mozmill) must be installed.
2. Firefox must be installed.

### Executing tests

1. Clone the git repository `git clone git://github.com/scriptish/scriptish.git`
2. Clone the mozmill-tests repo in the same folder, alongside your `scriptish` directory `hg clone http://hg.mozilla.org/qa/mozmill-tests/`
2. Then using a command line shell navigate to your clone of Scriptish `cd scriptish`
2. Run the test suite with the following command `./test.sh`.

You can also execute tests individually, with specific profiles, and applications using the `mozmill` command line tool, read `mozmill -h`.
