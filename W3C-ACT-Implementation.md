## Overview - Accessibility Conformance Testing (ACT)

The W3C established a community of developers of accessibility evaluation methodologies and testing tools and some accessibility Subject Matter Experts (SMEs). The community establishes and documents _ACT Rules_ for testing the conformance of [WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/) and [ARIA](https://www.w3.org/WAI/standards-guidelines/aria/). These test rules address automated, semi-automated, and manual testing, but since the Checker is primarily an automated test tool, that is the primary interest. ACT’s goal is to make accessibility testing more transparent, and thus reduce confusion caused by different interpretations of the standards (WCAG Success Criteria). ACT members write & share with the community and implement ACT Rules into their products and services.  They also test their tool against the ACT Rules and measure consistency and accuracy as reported in their [ACT Implementation reports](https://www.w3.org/WAI/standards-guidelines/act/implementations/). ACT is _**not**_ intended for end-users of accessibility tools, web developers, content authors, QA testers, etc. For more overview and background information, see [Accessibility Conformance Testing (ACT) Overview](https://www.w3.org/WAI/standards-guidelines/act/).

## ACT Rules

1. [All ACT rules are listed](https://www.w3.org/WAI/standards-guidelines/act/rules/) by the standard or specification that they cover, including WCAG, ARIA, Proposed Rules, and beyond.

1. All ACT rules follow a [review and publishing process](https://www.w3.org/WAI/standards-guidelines/act/#who-develops-act).

1. Each ACT rule has a 6 character Rule ID, description, applicability, expectations, assumptions, the WCAG criteria it maps to (reports against), and example test cases.

1. Each rule’s Test Cases include _Passing_ examples, _Failing_ examples, and _Inapplicable_ examples 

   * See an example - [Rule ID: 2779a5 - HTML page has non-empty title](https://www.w3.org/WAI/standards-guidelines/act/rules/html-page-non-empty-title-2779a5/) [[w3.org/WAI/standards-guidelines/act/rules/2779a5/](https://www.w3.org/WAI/standards-guidelines/act/rules/2779a5/)]. 

   * The ACT Rule ID is found in the URLs, such as:

      * Rule `97a4e1` description URL: e.g.  [w3.org/WAI/standards-guidelines/act/rules/97a4e1/](https://www.w3.org/WAI/standards-guidelines/act/rules/97a4e1/) 

      * Rule `97a4e1` test case URL: e.g.  [w3.org/WAI/content-assets/wcag-act-rules/testcases/97a4e1/….html](https://www.w3.org/WAI/content-assets/wcag-act-rules/testcases/97a4e1/a4cc71b0434f71f4ea0069c409f73e0207dfb403.html)

## Checker mapping to ACT

The ACT community describes how implementations, such as the Checker, should approach the [Mapping to Rules](https://act-rules.github.io/pages/implementations/mapping/). Individual Checker rules may test and report against (map to) one or more ACT rules by identifying the ACT rule's ID (6 character) in its `checker_rule_name_.ts` file using the `act: [ _act_6_character_rule_ID_here_ ],` declaration:

- See example [img_alt_valid.ts](https://github.com/IBMa/equal-access/blob/master/accessibility-checker-engine/src/v4/rules/img_alt_valid.ts), this Checker rule maps to `act: "23a2a8"` at around line 53 in the rule’s logic code.

- See example [aria_id_unique.ts](https://github.com/IBMa/equal-access/blob/master/accessibility-checker-engine/src/v4/rules/aria_id_unique.ts) where a single Checker rule maps to two ACT rules: `act: ["59796f", "6a7281"],`

- See example [aria_graphic_labelled.ts](https://github.com/IBMa/equal-access/blob/master/accessibility-checker-engine/src/v4/rules/aria_graphic_labelled.ts) where a single Checker rule maps to multiple ACT test cases depending on the Fail reasons: `act: [{ "7d6734": {"Pass_0": "pass", "Fail_1": "inapplicable", "Fail_2": "fail", "Fail_3": "inapplicable" } }],`. These more complex mappings may be due to the Checker rules having a different scope than the related ACT rule, or the Checker rule is split across multiple ACT rules.

- See example [aria_img_labelled.ts](https://github.com/IBMa/equal-access/blob/master/accessibility-checker-engine/src/v4/rules/aria_img_labelled.ts) where a single Checker rule maps to multiple ACT Rules and multiple test cases:
```
act: ["23a2a8", { "7d6734": {
                  "Pass_0": "pass",
                  "Fail_1": "inapplicable",
                  "Fail_2": "fail",
                  "Fail_3": "inapplicable"
                 }
      }],
```

- The Checker reports the individual ACT test case results with one of the following values in the outcome:
   - `earl:passed`: A node in the test case passed the rule
   - `earl:failed`: A node in the test case failed the rule
   - `earl:inapplicable`: The rule is inapplicable in the test case
   - `earl:cantTell`: The tool could not be sure whether or not a node passed or failed the rule
   - `earl:untested`: The rule was not executed on the test case

## ACT Results

1. See [.../accessibility-checker/test-act-w3/main.js](https://github.com/IBMa/equal-access/blob/master/accessibility-checker/test-act-w3/main.js) in the Checker repo that uses Puppeteer to run the ACT test cases and report the results. 
   - The data sent to W3C ACT is [...@next/act-report-v2.json](https://unpkg.com/accessibility-checker-engine@next/act-report-v2.json).  
   - The `isPartOf` is the mapping (reporting) to WCAG that the Checker reports in the results and ACT will use to match the results. 
   - How the Success Criteria #'s (`scID`'s) are defined is in the [...accessibility-checker-engine/src/v4/sc-urls.json](https://github.com/IBMa/equal-access/blob/master/accessibility-checker-engine/src/v4/sc-urls.json). Some examples:
      - `"isPartOf": ["WCAG2:identify-input-purpose"` is defined by `"scId": "WCAG2:non-text-content"` that maps to `"num": "1.1.1"`.
      - `"isPartOf": [ [] ]` is defined by `ARIA` and `HTML` as  `"scId": [],` so those map to `None` by ACT.
   - The scID's, such as `"WCAG2:non-text-content"` were originally defined by ACT at [github.com/act-rules/act-tools/blob/main/src/data/sc-urls.json](https://github.com/act-rules/act-tools/blob/main/src/data/sc-urls.json).

1. See the _ACT Test Results_ (act-report-v2.txt) Artifact created from [Actions](https://github.com/IBMa/equal-access/actions) by each PR build. This results file details the results of running the Checker against the ACT rule _Test Cases_. The results file is available in _Actions_ for debugging and QA purposes.

   1. Each ACT rule is listed, each test case is listed, and if there is a mismatch, then there is a message, such as “Expected passed, but returned earl:failed”

   1. If no Checker rule maps to an ACT rule, then a message: “_? No checker rules_“ is listed under that ACT rule.

   1. See example _ACT Test Results_ ([act-report-v2.txt](https://ibm.box.com/s/m47bxupo5hew0jgsxgb5hlm0502zyjv7)) file saved to Box. But, it is best to view the _Artifact_ file from _Actions_ for the most current results. 

## ACT Implementation report

- After each deployment to the stores, the Checker sends the [test results to ACT](https://unpkg.com/accessibility-checker-engine@next/act-report-v2.json). The data is published using the [EARL+JSON-LD data format](https://act-rules.github.io/pages/implementations/earl-reports/).

- The “official results” are publicly available a day later on the [ACT Implementation Reports](https://www.w3.org/WAI/standards-guidelines/act/implementations/) page when ACT formats it into the common-looking report. See the latest public [Equal Access Accessibility Checker ACT Implementation Report](https://www.w3.org/WAI/standards-guidelines/act/implementations/equal-access/) linked from that page. Results from other test tools are also publicly available. Note the _**date**_ in the report. Ignore the Checker version in the report until ACT fixes that issue.

- Internal to IBM is a spreadsheet tracking the trends of the Checker's status of consistent implementation of the ACT rules.  See the [ACT Master 2024 Implementation trends](https://ibm.box.com/s/evec4kfixgzjw8tmghnr9f13xxw99e33) file for more information.

## Background for contributors

The following statements help clear up the purpose and high level understanding of these related topics and specs:

- The ACT Community uses the GitHub repo at [act-rules.github.io/rules](https://act-rules.github.io/rules/2779a5/). The JSON file that indexes all the rules is at [act-rules.github.io/testcases.json](https://act-rules.github.io/testcases.json).

- The Evaluation and Report Language ([EARL](https://www.w3.org/WAI/standards-guidelines/earl/)) is a machine-readable format for expressing test results (not the rules) that tool developers use to send their results to ACT.

- EARL is an RDF vocabulary (not rules & not results), the terms of which are defined by [Evaluation And Report Language (EARL) 1.0 Schema](http://www.w3.org/TR/EARL10-Schema/).

- Some of the terms defined by EARL are being used by the [Accessibility Conformance Testing (ACT) Rules Format](https://www.w3.org/TR/act-rules-format/) (v 1.0 Oct 31 2019).

- The [ACT Rules Format](https://www.w3.org/TR/act-rules-format/) defines a format for writing accessibility test rules (not the results). This format is intended to enable a consistent interpretation of how the test was / is to be done ... and promote consistent results between complementary and competing 3rd party tools and test engines in reporting accessibility testing. Example tools include [Axe-core](https://github.com/dequelabs/axe-core), [SortSite](https://www.powermapper.com/products/sortsite/), [Alpha (SiteImprove)](https://github.com/siteimprove/alfa), etc. As of 2022 it is not clear yet if/when [WebAIM's WAVE engine](https://wave.webaim.org/) plans to publish an ACT implementation report. See the [list of automated tools implementation reports](https://www.w3.org/WAI/standards-guidelines/act/implementations/#automated-test-tools) for the current published implementations.

- [Accessibility Conformance Testing (ACT) Overview](https://www.w3.org/WAI/standards-guidelines/act/) - introduces the [ACT Rules Format](https://www.w3.org/TR/act-rules-format/), lists the [ACT Rules formally published by W3C](https://www.w3.org/WAI/standards-guidelines/act/rules/), _Who ACT is for_, and _Who develops ACT rules_.

- Each ACT rule has the following sections: these links go to an example rule: [ARIA required context role](https://www.w3.org/WAI/standards-guidelines/act/rules/aria-required-context-role-ff89c9/)):
[Applicability](https://www.w3.org/WAI/standards-guidelines/act/rules/aria-required-context-role-ff89c9/#applicability), [Expectation](https://www.w3.org/WAI/standards-guidelines/act/rules/aria-required-context-role-ff89c9/#expectation), [Assumptions](https://www.w3.org/WAI/standards-guidelines/act/rules/aria-required-context-role-ff89c9/#assumptions), [Accessibility Support](https://www.w3.org/WAI/standards-guidelines/act/rules/aria-required-context-role-ff89c9/#accessibility-support), [Background](https://www.w3.org/WAI/standards-guidelines/act/rules/aria-required-context-role-ff89c9/#background), [Test Cases](https://www.w3.org/WAI/standards-guidelines/act/rules/aria-required-context-role-ff89c9/#test-cases), [Glossary](https://www.w3.org/WAI/standards-guidelines/act/rules/aria-required-context-role-ff89c9/#glossary), [Implementations](https://www.w3.org/WAI/standards-guidelines/act/rules/aria-required-context-role-ff89c9/#implementations), [Change log](https://www.w3.org/WAI/standards-guidelines/act/rules/aria-required-context-role-ff89c9/#changelog). 

- ACT Community Git repo also includes an additional section called Acknowledgements of who created / submitted the rule (see example at [act-rules.github.io/rules/ff89c9#acknowledgments](https://act-rules.github.io/rules/ff89c9#acknowledgments)

- Both the ACT Community Git repo and the [W3C list of ACT Rules](https://www.w3.org/WAI/standards-guidelines/act/rules/) contain an _Implementation_ section for each rule showing which tool supports that particular ACT rule. For example, see ACT rule `97a4e1` [_Button has non-empty accessible name_](https://www.w3.org/WAI/standards-guidelines/act/rules/97a4e1/#implementations).

- The Checker does not list the ACT rules it implements in its own user documentation. See the [Equal Access Accessibility Checker](https://www.w3.org/WAI/standards-guidelines/act/implementations/equal-access/) implementation report on the ACT website.

