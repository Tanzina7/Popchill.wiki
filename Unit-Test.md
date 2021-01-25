# Mocha — Unit testing framework
[JavaScript Unit Testing Tool(Mocha)](https://github.com/Tanzina7/Popchill/blob/main/Unit%20Testing%20Tool.docx)


## Overview
Mocha is a reasonably easy and straightforward test system for JavaScript. It is one of the simplest test suites for Node.js available, and allows for fairly accurate reporting, asynchronous tests, test coverage reports and, most importantly, can use any assertion library. The best library to pair Mocha with would be Chai. It's a BDD/TDD library that works very well with this tool.


## Test Features
When we write a function, we can usually imagine what it should do, which parameters give which results. We can verify the function during development by running it and comparing the result with the anticipated one. For instance, we can do it in the console. If something is wrong – then we fix the code, run again, check the result – and so on till it works. But such manual “re-runs” are imperfect. When testing a code by manual re-runs, it’s easy to miss something.


## Test Runner
In order to run our tests in a browser, we need to set up a simple HTML page to be our test runner page. The page loads Mocha, the testing libraries and our actual test files. To run the tests, we’ll simply open the runner in a browser.


Below is the code we’ll use for the test runner, testrunner.html


<!DOCTYPE html>
<html>
  <head>
    <title>Mocha Tests</title>
    <link rel="stylesheet" href="node_modules/mocha/mocha.css">
  </head>
  <body>
    <div id="mocha"></div>
    <script src="node_modules/mocha/mocha.js"></script>
    <script src="node_modules/chai/chai.js"></script>
    <script>mocha.setup('bdd')</script>

    <!-- load code you want to test here -->

    <!-- load your test files here -->

    <script>
      mocha.run();
    </script>
  </body>
</html>




The important bits in the test runner are:
We load Mocha’s CSS styles to give our test results nice formatting.
We create a div with the ID mocha. This is where the test results are inserted.
We load Mocha and Chai. They are located in subfolders of the node_modules folder since we installed them via npm.
By calling mocha.setup, we make Mocha’s testing helpers available.
Then, we load the code we want to test and the test files. We don’t have anything here just yet.
Last, we call mocha.run to run the tests. Make sure you call this after loading the source and test files.



## Test Building Blocks
We’ll begin by creating a new file test/arrayTest.js. An individual test file such as this one is known as a test case. I’m calling it arrayTest.js because for this example, we’ll be testing some basic array functionality.
Every test case file follows the same basic pattern. First, you have a describe block:
describe('Array', function() {
  // Further code for tests goes here
});
describe is used to group individual tests. The first parameter should indicate what we’re testing — in this case, since we’re going to test array functions, I’ve passed in the string 'Array'.
Secondly, inside the describe, we’ll have it blocks:
describe('Array', function() {
  it('should start empty', function() {
    // Test implementation goes here
  });

  // We can have more its here
});



it is used to create the actual tests. The first parameter to it should provide a human-readable description of the test. For example, we can read the above as “it should start empty”, which is a good description of how arrays should behave. The code to implement the test is then written inside the function passed to it.
All Mocha tests are built from these same building blocks, and they follow this same basic pattern.
First, we use describe to say what we’re testing – for example, “describe how array should work”.
Then, we use a number of it functions to create the individual tests – each it should explain one specific behavior, such as “it should start empty” for our array case above.



#  Unit Testing

We have used Mocha alongside Chai for our testing endeavors.
Mocha is a JavaScript test framework for Node.js programs, featuring browser support, asynchronous testing, test coverage reports, and use of any assertion library. But here we used Chai as our assertion library

In Mocha we group tests using the “describe” function and define tests using the “it” function. These two functions can be used to make our test suite complete, maintainable, and expressive in the following ways.

* Structure our test suite: we can organize tests into nested groups that reflect the structure of our implementation code.
* Provide informative messages: we can define our tests using human-readable strings.


Here, we are checking whether the read from DB is returning the true value or not.

## What is Test Suit:

A collection of tests for a web application is called a test suite. Here, we ran a test suite with “npm test” in the terminal. In that case the test suite contained all tests for the application.

Test code is included with and structured similarly to implementation code. Often times changes to test code are associated with changes to implementation code and vice versa. Both are easier to maintain when they are stored in the same place.



## how to start unit testing?

We will start by creating an empty directory.

`$ mkdir converter`
`$ cd converter`

Node’s official package manager — npm — will help us set up an empty project. Npm’s init command-line option will launch a wizard, which creates a package.json for our project.

For the purpose of this tutorial, answer its questions as follows:

For the purpose of this tutorial, answer its questions as follows:

For the purpose of this tutorial, answer its questions as follows:

`$ npm init`

`{`
  `"name": "converter",`
  `"version": "0.0.0",`
  `"description": "",`
  `"main": "index.js",`
  `"scripts": {`
    `"test": "echo \"Error: no test specified\" && exit 1"`
  `},`
  `"author": "",`
  `"license": "ISC"`
`}`

Our project’s structure will contain an app directory that with the main code, and a test directory with the Mocha test files:

`$ mkdir app`
`$ mkdir test`

Next, we will install our testing framework, and an expectation library called Chai that serves as a nice replacement for Node’s standard assert function.

`$ npm install --save mocha chai`

Note that we are using the --save option to automatically save these dependencies in our package.json file.

During the server testing phase, we will need a way to send HTTP requests. Request is an excellent choice. Install it as follows:

`$ npm install --save request`

Finally, we will also need the Express package that defines a simple DSL (domain-specific language) for routing and handling incoming HTTP requests:

`$ npm install --save express`

At this point, we are finished with the bootstrap process. However, we will configure one more thing to make running the test suite easier. We will set up the test command inside the package.json file, in order to run our tests simply by executing npm test from the command line.

The following command is used to invoke the Mocha binary installed locally in the ./node_modules directory:

`$ npx mocha --reporter spec`

Note that we have many different report formats to choose from. You can explore other reporters on Mocha’s official website.

Next, we will update the test command in package.json to contain the above command. That file should now look like this:

`{`
  `"name": "converter",`
  `"version": "0.0.0",`
  `"description": "",`
  `"main": "index.js",`
  `"scripts": {`
    `"test": "mocha --reporter spec"`
  `},`
  `"author": "",`
  `"license": "ISC"`
`}`



# Our Project's Unit Testing:

`const assert = require('assert');`

`describe('+', () => {`
  `it('returns the value read from DB', () => {`
    
`assert.ok(firebase.database.ref((/user/username) === Name);`
  `});`
`});`

Here, we are checking whether the read from DB is returning the true value or not.
* the test was positive for the reading "username" from the database.


