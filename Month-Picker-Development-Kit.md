This repo includes references for [Node.js](https://nodejs.org/en/), [NPM](https://www.npmjs.com/), [Grunt](http://gruntjs.com/) and [Bower](http://bower.io/) to facilitate further development and testing in the jQuery UI Month Picker project.

    npm install

This command will install all required dependencies including all resources needed from Bower.</p>

    grunt

This command will re-compile minified versions of the .js and .css codes before running both through the QUnit tests tests in a headless <a href="http://phantomjs.org/">PhantomJS</a> instance.</p>

    grunt test

This command will simply re-run all QUnit tests in a headless <a href="http://phantomjs.org/">PhantomJS</a> instance.

    grunt gh-pages

This command will merge code from the Demo folder in the Main branch to the gh-pages branch for publishing to GitHub Pages. The Demo folder contains a copy of the gh-pages branch so that all examples are included when the main branch is cloned.