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

Clone the git repository, then using a command line shell navigate to your clone of Scriptish and run the `./test.sh` file.

You can also execute tests individually, with specific profiles, and applications using the `mozmill` command line tool, read `mozmill -h`.
