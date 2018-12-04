# How to Contribute

There are lots of opportunities for people to contribute to the EPUBCheck project. There are bug fixes to be addressed, documentation to be written, test cases to be reviewed and releases to be tested.

If you'd like to contribute to the EPUBCheck project, you'll probably want to:

* Join the [W3C EPUB3 Community Group](https://www.w3.org/community/epub3/) and/or the [EPUBCheck TaskForce](https://github.com/w3c/publ-cg/wiki#testing-and-validation)
* Report problems and bugs to the [issue tracker](https://github.com/idpf/epubcheck/issues/new) and submit test cases that expose these problems, either as full `.epub` archives, or as single files.
  * You get bonus points if you use our [minimal epub template](https://github.com/IDPF/epubcheck/tree/master/src/test/resources/minimal-epub) to create a minimal testcase for your issue
* Clone this [github repository](https://github.com/idpf/epubcheck), start fixing issues, and submit [pull requests](https://help.github.com/articles/using-pull-requests)
  * A good starting point are issues labeled ["reviewed & ready for implementation"](https://github.com/IDPF/epubcheck/issues?q=is%3Aissue+is%3Aopen+label%3A%22reviewed+%26+ready+for+implementation%22) or ["bug"](https://github.com/IDPF/epubcheck/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20label%3A%22bug%22%20) or ["missing"](https://github.com/IDPF/epubcheck/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20label%3A%22missing%22%20).
  * If there are open issues in a current [milestone](https://github.com/IDPF/epubcheck/milestones), go grab them first.
  * Have a look at the [[WorkPlan]] wiki page to see what our primary focus is at the moment.
  * Add JUnit tests for all your code changes in the appropriate test classes
  * Perform JUnit testing in eclipse or run `mvn clean test` before you commit your changes and make sure, no tests are broken

## Developer Requirements

* Java development skills
  * Maven
  * Test driven development (Unit tests with JUnit)
  * XML processing (mostly SAX)
* Schemata development skills
  * RelaxNG
  * Schematron
* In any case, very good knowledge of EPUB specifications (or aptitude to read and understand them!) is needed
