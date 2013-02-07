<a name="2/6/2013"></a>
## 2/6/2013

Sauce Labs integration is almost done! Code coverage merged with master! New demo mode! More below.

### 7 issues closed last week

* [#6](https://api.github.com/repos/venusjs/venus/issues/6) Implement code coverage
* [#131](https://api.github.com/repos/venusjs/venus/issues/131) Add JSDoc comments: Venus.js
* [#134](https://api.github.com/repos/venusjs/venus/issues/134) Add flag to require test files to include a @venus annotation
* [#141](https://api.github.com/repos/venusjs/venus/issues/141) (PR) JSDoc for Venus.js - fixes #131
* [#139](https://api.github.com/repos/venusjs/venus/issues/139) (PR) Fix for issue #134 -- require @venus annotations in test f
iles.
* [#138](https://api.github.com/repos/venusjs/venus/issues/138) (PR) Adding demo mode
* [#136](https://api.github.com/repos/venusjs/venus/issues/136) (PR) Code coverage implemented, using istanbul.

### seth

* Added flag to require @venus annotations in test files (inject blocker)
* Worked on venusjs.org project site
* Added demo mode `venus demo`
* Created install script for Venus (internal LI)

Next up: work on making code pass jslint, refactor executor to be more modular

### roel

* Focused on other projects.
* Will be out of office until 18th.

Next up: Relax in hawaii for a while :)

### ryan c.

* Created some markdown files with annotations to get existing tests written with qunit
* Added JSDoc comments to Venus.js file

Next up: will take a look at polishing up project site

### anh

* Worked on Sauce Labs support. Sent Pull Request. Needs some more design and testing.

Next up: finish up sauce labs support and get it merged to master!

<a name="1/30/2013"></a>
## 1/30/2013

Code coverage is well underway. Venusjs.org launching this week.

### seth

* implemented code coverage. still working on formatting reports, should have pull request ready later this week.
* working on tutorial screencasts
* working on inject blocker issues

### asa

* Worked on venusjs.org project page

### roel

* Prepping venusjs.org

### anh

* Working on sauce labs integration, exploring options. Prototype by next week.

### @ryan

* QUnit generic documention conversion guide -- took barebones example from qunit site.
* Will do one for mocha and jasmine.
* Thinking about whether we could create an auto convert tool for migrating tests to venus.

<a name="1/21/2013"></a>
## 1/21/2013

Venus 1.0 release has been cut. Code coverage is major feature planned for 1.1.

### 27 issues closed since last update

* [#37](https://api.github.com/repos/venusjs/venus/issues/37) Run Lu unit tests
* [#45](https://api.github.com/repos/venusjs/venus/issues/45) Selenium Grid UAC
* [#53](https://api.github.com/repos/venusjs/venus/issues/53) Annotate the Venus source code
* [#64](https://api.github.com/repos/venusjs/venus/issues/64) PhantomJS 1.7 compat
* [#66](https://api.github.com/repos/venusjs/venus/issues/66) Run inject.js unit tests
* [#70](https://api.github.com/repos/venusjs/venus/issues/70) Run Dust unit tests
* [#75](https://api.github.com/repos/venusjs/venus/issues/75) Improve Phantom UAC
* [#76](https://api.github.com/repos/venusjs/venus/issues/76) Allow user to specify path to PhantomJS
* [#114](https://api.github.com/repos/venusjs/venus/issues/114) Show usage info if invalid command line args are specified
* [#120](https://api.github.com/repos/venusjs/venus/issues/120) Reduce repo size by purging old binary files
* [#124](https://api.github.com/repos/venusjs/venus/issues/124) Namespace Venus app paths in executor server
* [#129](https://api.github.com/repos/venusjs/venus/issues/129) (PR) Unit tests for routes functionality
* [#113](https://api.github.com/repos/venusjs/venus/issues/113) (PR) Added tests to see if docco and Pygments is installed before trying to generate documentation
* [#111](https://api.github.com/repos/venusjs/venus/issues/111) (PR) Now compatible with PhantomJS 1.7.
* [#122](https://api.github.com/repos/venusjs/venus/issues/122) (PR) Updating the readme
* [#121](https://api.github.com/repos/venusjs/venus/issues/121) (PR) Improving PhantomUAC test
* [#123](https://api.github.com/repos/venusjs/venus/issues/123) (PR) Small readme tweak
* [#119](https://api.github.com/repos/venusjs/venus/issues/119) (PR) Updating version of phantomjs-please dependency
* [#117](https://api.github.com/repos/venusjs/venus/issues/117) (PR) Absolute paths to tests
* [#128](https://api.github.com/repos/venusjs/venus/issues/128) (PR) Executor testability
* [#127](https://api.github.com/repos/venusjs/venus/issues/127) (PR) Allow custom routes specified through config
* [#112](https://api.github.com/repos/venusjs/venus/issues/112) (PR) Add Casper Examples
* [#125](https://api.github.com/repos/venusjs/venus/issues/125) (PR) Fixes issue #124, namespace URL path to Venus resources.
* [#116](https://api.github.com/repos/venusjs/venus/issues/116) (PR) Removing dead overlord code
* [#118](https://api.github.com/repos/venusjs/venus/issues/118) (PR) Fix phantom UAC issue
* [#110](https://api.github.com/repos/venusjs/venus/issues/110) (PR) Basic CasperJS Integration
* [#115](https://api.github.com/repos/venusjs/venus/issues/115) (PR) Fixes issue #114.

### @asakusuma

* Has been working on venusjs.org designs

### @sethmcl

* Starting work on code coverage
* New meeting time: Wednesday at 3pm.

### @ryanone

* Implemented custom routing for static content, needed by inject team.
* Going to work on simple qunit --> venus conversion guide guide
* Add JSdoc documentation (seth to open issue)

### @roelramirez

* Working on styling venusjs.org

<a name="12/17/2012"></a>
## 12/17/2012

Venus is running in PCL now...Casper support is coming soon

### 1 issues closed this week

* [#108](https://api.github.com/repos/venusjs/venus/issues/108) (PR) Add {host} and {port} template variables to the test harness template.

### @asakusuma

* Still working on casper integration. Thought is to let a test opt in to casper with `@venus-type casper` annotation

### @sethmcl

* Got Venus turned on in PCL (hurrah)
* Worked on Lu integration but still some outstanding issues. Seems that not all Lu tests are currently passing, so it has been challenging to determine what is a venus problem and what is a Lu test problem.

### @ryanone
* Working through Travis CI integration, needed by InjectJS (issue #66)

### @roelramirez
* Working on tutorials and public contributor guide

<a name="12/12/2012"></a>
## 12/12/2012

Inject tests are working! Selenium Grid is supported!

### 7 issues closed this week

* [#29](https://api.github.com/repos/venusjs/venus/issues/29) Fix socket.io issues for test fixture page --> server communication
* [#102](https://api.github.com/repos/venusjs/venus/issues/102) Cannot run multiple test files from the command line
* [#106](https://api.github.com/repos/venusjs/venus/issues/106) (PR) Fix test failures
* [#105](https://api.github.com/repos/venusjs/venus/issues/105) (PR) Venus now returns proper exit codes
* [#104](https://api.github.com/repos/venusjs/venus/issues/104) (PR) Fix for broken socket.io connection between client and executor
* [#103](https://api.github.com/repos/venusjs/venus/issues/103) (PR) Selenium Integration
* [#68](https://api.github.com/repos/venusjs/venus/issues/68) (PR) A few changes to make Lu work with Venus

### @ryanone
* Ryan ported the inject qunit tests from HTML to js files with venus annotations.
* He will e-mail inject team to see if there are any more requests, and then send a pull request to the inject project.

### @roelramirez

* Working on more detailed documentation, tutorials, and contributor guide (for open source project site).

### @asakusuma

* Has been investigating casper to see if we can do any sort of integration with Venus

### @sethmcl

* Implemented Selenium Grid integration. Working on PCL and Lu next week.

<a name="12/3/2012"></a>
## 12/3/2012

No meeting this week because Seth was on vacation. Progress from last week below.

### 10 Issues closed last week

* [#14](https://api.github.com/repos/venusjs/venus/issues/14) Implement socket.io connection between test harness page and executor server
* [#79](https://api.github.com/repos/venusjs/venus/issues/79) Support multiple include files with same name
* [#95](https://api.github.com/repos/venusjs/venus/issues/95) (PR) Issue 53 - Annotate the Venus source code
* [#101](https://api.github.com/repos/venusjs/venus/issues/101) (PR) Renaming example files to be consistent
* [#100](https://api.github.com/repos/venusjs/venus/issues/100) (PR) Brief install guide
* [#99](https://api.github.com/repos/venusjs/venus/issues/99) (PR) Modifying filenames of all @venus-includes to reflect path structure.
* [#98](https://api.github.com/repos/venusjs/venus/issues/98) (PR) Re-enable killing Venus after test results are printed on CLI.
* [#54](https://api.github.com/repos/venusjs/venus/issues/54) (PR) Added socket.io support for the test results.
* [#97](https://api.github.com/repos/venusjs/venus/issues/97) (PR) Support for @venus-includes with same filenames (but different paths)
* [#96](https://api.github.com/repos/venusjs/venus/issues/96) (PR) Fix for issue #14


<a name="11/26/2012"></a>
## 11/26/2012

### 10 Issues closed last week

* [#86](https://api.github.com/repos/sethmcl/venus/issues/86) @venus-include filenames containing dashes does not work
* [#88](https://api.github.com/repos/sethmcl/venus/issues/88) Clean up test harness templates
* [#89](https://api.github.com/repos/sethmcl/venus/issues/89) Allow HTML fixture file to be referenced relative to test file
* [#91](https://api.github.com/repos/sethmcl/venus/issues/91) Add more complex spec example using mocha and AJAX
* [#93](https://api.github.com/repos/sethmcl/venus/issues/93) Print test URLs on startup
* [#80](https://api.github.com/repos/sethmcl/venus/issues/80) (PR) Fixed Venus adapter failure status bug for suites with multiple tests
* [#87](https://api.github.com/repos/sethmcl/venus/issues/87) (PR) Allow test include paths to contain dashes
* [#92](https://api.github.com/repos/sethmcl/venus/issues/92) (PR) Adding a new, more complex sample spec.
* [#85](https://api.github.com/repos/sethmcl/venus/issues/85) (PR) venus init command
* [#90](https://api.github.com/repos/sethmcl/venus/issues/90) (PR) Relative Paths in test fixtures

### @sethmcl
* Bug fixing, new features, and documentation
* Worked closely with Dust and Mobile teams

### @asakusuma
* LI LiX front-end now has venus tests for DSLs

### @roelrz
* Worked on docco scripts for code annotation

### @ryanone
* Still working on injectJS integration

### Scott P.
* No update

<a name="11/19/2012"></a>
## 11/19/2012
Aiming for version 1.0 release by end of year -- issues have been marked.

### 14 Issues closed last week
* [#71](https://api.github.com/repos/sethmcl/venus/issues/71) Create project page
* [#69](https://api.github.com/repos/sethmcl/venus/issues/69) Add example test cases / specs
* [#12](https://api.github.com/repos/sethmcl/venus/issues/12) Implement adaptor for Jasmine
* [#30](https://api.github.com/repos/sethmcl/venus/issues/30) express.createServer() is deprecated
* [#35](https://api.github.com/repos/sethmcl/venus/issues/35) Travis CI integration
* [#36](https://api.github.com/repos/sethmcl/venus/issues/36) Dust Partial Support
* [#38](https://api.github.com/repos/sethmcl/venus/issues/38) IE and FF 3.6 don't fire the window.venus.done event
* [#11](https://api.github.com/repos/sethmcl/venus/issues/11) Modify test harness page to isolate test code
* [#8](https://api.github.com/repos/sethmcl/venus/issues/8) Force Executor server to pick an open port
* [#43](https://api.github.com/repos/sethmcl/venus/issues/43) Document the available venus annotations
* [#41](https://api.github.com/repos/sethmcl/venus/issues/41) Sample Mocha tests are no longer working
* [#9](https://api.github.com/repos/sethmcl/venus/issues/9) Create install script to install PhantomJS
* [#52](https://api.github.com/repos/sethmcl/venus/issues/52) Get venus working with NPM
* [#84](https://api.github.com/repos/sethmcl/venus/issues/84) Add venus init command

### @sethmcl
* Moving sample tests to new `examples` folder, under project root
* Created Jasmine adaptor, needed by DustJS
* Created github project page (http://sethmcl.github.com/venus)

### @ryanone
* Working on injectjs integration:
** Migrating an existing test suite file to use Venus annotations
* Next steps are to e-mail Inject team to work on setting best practices for using Venus

### Scott P.
* Will look in to making the Phantom UAC able to self close when tests finish running

### @asakusuma
* Working on Selenium integration, learning APIs

### @roelrz
* Working on annotation with docco, hope to finish this week
* Won't check in documentation output, but will create build script for generating documentation