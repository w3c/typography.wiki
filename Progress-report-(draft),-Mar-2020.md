
## Widen participation of expert networks in LE groups, and by extension in W3C work ##

- We recruited new contributors for the Arabic group and the Southeast Asian group, who provided pull requests for several documents. We still hope to attract additional experts to the work of the various groups.
- We have begun discussing how to restaff the Indic group.



## Increase scope and documented output of language enablement work ##

- The Japanese layout task force has been actively meeting and working through issues, and is closing in on the publication of a new edition of the Japanese Layout Requirements document.  The Chinese layout task force has also been meeting regularly, and improving the Chinese Layout Requirements. This work has been driven by the staff supported by this initiative.
- A new approach for developing gap-analysis content was developed, to reduce barriers to participation.
    - GitHub pull requests appear formidable and difficult to use to many of the people we want to involve in developing gap-analysis documents. It was felt that we needed to find a way to make it easier for people to contribute content.
    - All existing content for all gap analysis documents was moved to the GitHub issues. Contributors now edit the content in the GitHub issue, and the gap analysis documents written in HTML, which provide a framework for the document, automatically and immediately pull in the content from those GitHub issues as soon as any changes are made.
    - Benefits: This change makes it easier for contributors to work with content.  Because we can label content in the GitHub issues, it also makes it possible to group and filter information more usefully.  Thirdly, it is now easier to discuss and find discussions related to a particular topic.
    - Example: Japanese layout section, [Vertical text](https://w3c.github.io/jlreq/gap-analysis/#vertical_text) links to various topics, including [issue #117](https://github.com/w3c/jlreq/issues/171).  You can see that some improvements were made to the original content based on the discussion in that thread. [This link](https://github.com/w3c/jlreq/labels/p%3Abasic) produces a list of all Japanese content with the ‘Basic’ priority level.
    - This change has already prompted some improvements to the various gap analysis documents, and reduced the time needed to make those improvements.
- The [Language Enablement Index](https://w3c.github.io/typography/) went through a significant overhaul. The categorisation (which spills out into gap-analysis, tests, and other activities) was improved, and more links to information were added, including some new types of link.  For example, if you want to know what information is available related to how text decoration is done in one or more languages (underlining, etc) go to [that section](https://w3c.github.io/typography/#text_decoration) and look under ‘Requirements’.  If you want to know what questions we have or had for the local community, follow the [Requests for information link lower down](https://github.com/w3c/i18n-activity/issues?utf8=%E2%9C%93&q=is%3Aissue%20label%3Atype-info-request%20label%3Ai:text-decoration) to see a list. There are also links to things such as relevant specifications, tests, and gap-analysis documents, which we have updated.


## Investigate ways to extend the i18n test framework, including to support tests and results for paged media generators ##

- New type of exploratory/interactive test developed to reduce barriers to participation.
    - Writing tests is an essential part of the gap-analysis work.  It should be possible to pull tests together quickly, explore the effect of small tweaks to the test, and record the results.  Although we had guidance for participants about how to write tests that followed the Web Platform Tests format, it was difficult to learn to write those tests and time consuming to generate all the necessary files with the correct content. That file-based approach also made it difficult to explore tests, tweak them to see what happens, and produce many small variants over a number of languages.
    - To provide a solution we created test framework pages which provide form controls that allow the user to add text, change language/font/box size/etc, and apply various CSS property values.  We have so far created 8 framework pages associated with various CSS features, and one more vanilla page that can be used for a wide variety of tests.
    - We then also created a way to record as a URL the state of any page that has been used to test something, with a single click of a button.  We set up various GitHub repositories where the tests and their results could be captured in GitHub issues, which are very simple to edit.  Through the use of labels, these issues are then aggregated into test result summary pages.  See the [List of interactive tests & results](https://github.com/w3c/i18n-tests/wiki/List-of-interactive-tests-&-results) currently available. The Language Enablement Index has also been updated to point to relevant tests, per section.
    - Benefits: This significantly lowers the barriers for test production, and allows for very quick spot checks to be run up and circulated to others.  This is a significant benefit for creating gap-analysis content, but has also been useful for other, unrelated discussions as a way to show examples.
    - Example:  [Interactive test results: Line-breaking & hyphenation](https://w3c.github.io/i18n-tests/results/int-line-breaking) contains the results of (among others) tests related to line-breaking in Amharic. See an [example of a GitHub issue for one such test](https://github.com/w3c/line_paragraph_tests/issues/2) and [the test itself](https://w3c.github.io/i18n-tests/exploratory/line_breaking/int-line-break?lang=am&fontSize=36&width=715&lineBreak=auto&wordBreak=break-all&text=%E1%8A%A5%E1%8B%AB%E1%8A%95%E1%8B%B3%E1%8A%95%E1%8B%B1%E1%8D%A1%E1%88%B0%E1%8B%8D%E1%8D%A1%E1%8A%A8%E1%88%9B%E1%8A%95%E1%8A%9B%E1%8B%8D%E1%88%9D%E1%8D%A1%E1%8A%A0%E1%8C%88%E1%88%AD%E1%8D%A1%E1%88%86%E1%8A%90%E1%8D%A1%E1%8A%A8%E1%88%AB%E1%88%B1%E1%8D%A1). You can also see a list of [all line-breaking tests related to Amharic](https://github.com/w3c/line_paragraph_tests/issues?q=is%3Aopen+label%3Adoc%3ALine_breaking+label%3Ah2%3AAmharic+), or a list of [all line-break tests, irrespective of language](https://github.com/w3c/line_paragraph_tests/labels/doc%3ALine_breaking), etc.
- Additional work on the [i18n test suite](https://www.w3.org/International/tests/) in areas such as ruby styling, and cursive joining, etc.



## Skill building/succession planning ##


- We have begun the shift towards participating/leading horizontal review work, as well as contributing new solution approaches to i18N problems for the additional i18n staff supported by the program.
- They have also stepped up their activity in leading the Japanese and Chinese work.
