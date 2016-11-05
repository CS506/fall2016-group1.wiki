# Testing

This page steps you through testing the Buckchat application.

## Installation

For executing test cases, you will need to install the following packages.

### Mocha

Install [Mocha](https://mochajs.org/) for running tests:

    npm install mocha -g

### Istanbul

Install [Istanbul](https://github.com/gotwarlost/istanbul) for obtaining code coverage information:

    npm install istanbul -g

## Running tests

Execute test cases:

    npm test

Execute test cases ***with code coverage information***:

    npm test --coverage

## View coverage results

After executing tests, a `coverage` directory will be created within the `buckchat` directory. View the results:

    firefox coverage/lcov-report/index.html