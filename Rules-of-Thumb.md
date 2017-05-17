# General
* Always run `npm install` after pulling updated codebase
* Eliminate any `eslint` errors and warnings
* Eliminate any test failures
* Avoid adding more dependencies or tools unless there are no alternatives
* Avoid "magic" values for CSS and JS code if possible
* Use ES6 syntax over vanilla syntax if possible
* Single quotes over double quotes for strings
* Shorter syntax over longer equivalent (unless longer equivalent is more readable)
* Avoid nested code if possible
* A file should have only one class; if a file has a class, then file name should be same as class name
* Write tests for any controllers, reducers, services, and utilities that has been changed.
  * Overall unit test coverage should be 80% or higher
  * Stateless React components are not tested

# Naming Convention
* Variable or function names for JS should start with a lowercase letter followed by camel case (e.g. `jobCompare`)
* Class names (or alternatives) for JS should start with an uppercase letter followed by camel case (e.g. `JobCompare`)
    * An alternative to a class may be a function or object (i.e. using a stateless function for React.js)
* Variable names for SCSS should start with a $, all lowercase letters, and followed by snake case (e.g. `$job-compare`)
* Constants for both SCSS and JS, that not used in local scope, should be all caps and snake case (e.g. `JOB_COMPARE`)
* Avoid conflicts with reserved words for JS; if it is necessary to use reserved words, then wrap any section of code using that name with [IIFE](https://en.wikipedia.org/wiki/Immediately-invoked_function_expression)

# Git
* Never push/pull to/from `master`
* Never force push; you may force push to your custom feature branch ONLY if it is necessary
* Always push with your custom feature branch and send pull request to `development` branch
* Always pull from `development` branch to get most up-to-date codebase
* Never push to GitHub repository if there are failures in test and/or errors in lint; skipped tests and warnings are acceptable
* Reduce the number of commits by squashing before sending pull requests
* Pull with rebase: `git pull --rebase origin development`
* Make sure the code in pull request works on your machine (this includes tests and lint)

# Client-side only
* Avoid using `<div>` tag for HTML or JSX unless there are no alternatives
* Strictly follow the latest UI guidelines such as wireframes, mockups, prototypes, color palettes, font choice, etc.
* If wrappers exist in `utils/wrappers`, use them. (i.e. use wrappers from `utils/wrappers/redux` instead of sample code mentioned by Redux tutorials)
* Minimize the number of DOM elements being used.
