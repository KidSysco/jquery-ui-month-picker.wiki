<p>This repo includes references for <a ref="https://nodejs.org/en/">Node.js</a>, <a href="https://www.npmjs.com/">NPM</a>, <a href="http://gruntjs.com/">Grunt</a> and <a href="http://bower.io/">Bower</a> to facilitate further development and testing in the jQuery UI Month Picker project.</p>

<p><b>npm install</b><br /> This command will install all required dependencies including all resources needed from Bower.</p>

<p><b>grunt</b><br /> This command will re-compile minified versions of the .js and .css codes before running both through the QUnit tests tests in a headless <a href="http://phantomjs.org/">PhantomJS</a> instance.</p>

<p><b>grunt test</b><br /> This command will simply re-run all QUnit tests in a headless <a href="http://phantomjs.org/">PhantomJS</a> instance.</p>

<p><b>grunt gh-pages</b><br /> This command will merge code from the Demo folder in the Main branch to the gh-pages branch for publishing to GitHub Pages. The Demo folder contains a copy of the gh-pages branch so that all examples are included when the main branch is cloned.</p>