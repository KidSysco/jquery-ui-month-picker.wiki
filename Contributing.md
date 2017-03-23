Thanks you for contributing the the jQuery UI Month Picker project and helping us make the plugin better for everyone!

This project uses [Node.js](https://nodejs.org/en/), [NPM](https://www.npmjs.com/), [Grunt](http://gruntjs.com/) and [Bower](http://bower.io/) to facilitate development and testing in the jQuery UI Month Picker project.

### Development environment setup

1. Click the Fork button on the top right corner to create a your own copy of the repo which you can push (write) to.

2. Download and install the LTS version of [Node.js](https://nodejs.org/) and run the following commands from the project directory:

Install dependencies required for development including Bower dependencies:

    npm install

### Running the unit tests

You can run the tests in any [supported browser](https://github.com/KidSysco/jquery-ui-month-picker/wiki#supported-versions) or from the terminal/command prompt.

To run the tests in a browser open the [/test/test.html](https://github.com/KidSysco/jquery-ui-month-picker/blob/master/test/test.html) file in the browser you want to test/develop the plugin.

To run QUnit tests in a headless [PhantomJS](http://phantomjs.org/) instance from you terminal:

Install grunt globally (might require sudo):
```sh
npm install grunt -g
```

cd to the project directory and run:
```sh
grunt test
```

### Writing test:

Add test code to the [/test/test.js](https://github.com/KidSysco/jquery-ui-month-picker/blob/master/test/test.js) file and the and necessary HTML markup to [/test/test.html](https://github.com/KidSysco/jquery-ui-month-picker/blob/master/test/test.html).

You can also wait for the automated tests to complete to visually mess around with the plugin.

### Preparing for a release

Preparing for a release should be done by the person who merges the pull request.

Make sure to bump the versions in:
1. The VERSION property in the `MonthPicker.js` file.
2. The license comment in the `MonthPicker.js` file.
3. The version property in the `package.json` file.

4. Run the QUnit tests in a headless [PhantomJS](http://phantomjs.org/) instance and generate minified versions of the .js and .css sources if the tests pass:
```sh
grunt
```
5. Add (or overwrite) all files in the `demo` folder in the `master` branch to the `gh-pages` branch and push the `gh-pages` branch to the `origin` remote (which is usually your fork on GitHub):
```sh
grunt gh-pages
```
6. Create a [new release](https://github.com/KidSysco/jquery-ui-month-picker/releases) on GitHub so users can install the new version from bower.