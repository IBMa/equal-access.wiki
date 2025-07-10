# Welcome to the equal-access Wiki

## About
The [IBM Equal Access Accessibility Checker](https://www.ibm.com/able/toolkit/verify/automated) is an open-source freely available set of tools for web **developers** and **accessibility auditors**. The `accessibility-checker-engine` utilizes a [set of rules](https://www.ibm.com/able/requirements/checker-rule-sets) that map to accessibility standards to detect accessibility issues in web content and applications. The `accessibility-checker-extension` integrates into browser DevTools, providing an integrated scanning experience, a keyboard checker mode visualization, and helps users quickly identify the source of accessibility issues, understand what to do, and try fixes. The Checker is also available as a package for CI/CD environments and automated testing frameworks.

The Checker does not collect or send your web data to any servers:
- all your web data is kept local 
- the rules and engine are downloaded and run locally
- no data is being used, sold, or transferred to 3rd parties

### Extensions
The Checker is available as a browser development tools (DevTools) extension from the following stores:
- [Chrome web store](https://chrome.google.com/webstore/detail/ibm-equal-access-accessib/lkcagbfjnkomcinoddgooolagloogehp)
- [Firefox ADD-ONS](https://addons.mozilla.org/en-US/firefox/addon/accessibility-checker/)
- [Edge Add-on](https://microsoftedge.microsoft.com/addons/detail/ibm-equal-access-accessib/ompccpejakabkmfepbijnagedbdfldka) 

### How-to Videos
* [Intro video](https://www.ibm.com/able/toolkit/tools#develop) - An introduction to the browser web developer tools extension and how to install it
* [Focus view video](https://www.ibm.com/able/toolkit/tools#develop) - A demo of the ‘_Focus view_’ feature for unit testing
* [Create reports video](https://www.ibm.com/able/toolkit/tools#develop) - A demo of how to create reports and scan multiple pages

---
## Packages for test automation 
Packages are available for integrating into your Continuous Integrations/Continuous Development (CI/CD) environments, such as Node Package Manager [NPM](https://www.npmjs.com/) for JavaScript environments and testing frameworks (parsing engines) such as Selenium, Puppeteer, Playwright, and Zombie:
- [NodeJS module](https://www.npmjs.com/package/accessibility-checker)
- [Karma plugin](https://www.npmjs.com/package/karma-accessibility-checker), [Karma deprecated April 2023](https://www.npmjs.com/package/karma)
- [Cypress plugin](https://www.npmjs.com/package/cypress-accessibility-checker)
- [Java package](https://central.sonatype.com/artifact/com.ibm.able/accessibility-checker) on Maven 

### Automated testing in your pipeline

By using a [boilerplate, Node developers](https://github.com/IBMa/equal-access/tree/main-4.x/accessibility-checker/boilerplates) can focus on the unique aspects of their project rather than building automated accessibility testing in their pipeline from scratch. 
- [Java boilerplate](https://github.com/IBMa/equal-access/tree/main-4.x/java-accessibility-checker/boilerplates): Available for the Java package.
- [batch-scan](https://github.com/IBMa/equal-access/blob/main-4.x/accessibility-checker/boilerplates/batch-scan): Example usage of scanning a list (batch) of .html files. 
- [accessibility-checker boilerplates](https://github.com/IBMa/equal-access/tree/main-4.x/accessibility-checker/boilerplates): Folder with a series of boilerplates created. 

#### Baseline basics

Aside from just performing accessibility scanning, the packages provide a framework to validate accessibility scan results against baseline files and/or simply failing their test cases based on the levels of violations found during the scan.

Setting up a baseline:
1. A scan was run that detected some issues.
2. Some of the issues are resolved or identified to be fixed later.
3. The next scan was run to detect the remaining previously known issues.
4. The scan results are saved as a baseline of known issues.
5. Future scans may ignore the known issues stored in the baseline and/or pause the development process because of newly introduced issues detected.

The configuration for the scanner lets you specify where the scan results are stored. The default is the "results" folder from wherever you run from. 
Those scan results files in `json` format can be used as the baselines.

The baseline feature allows a team to snapshot where they're at to catch new issues from being introduced.
This also allows a team to fail on previously known `potential violations` or `Needs review` issues, but then continue their development process because they have stored those previously known/resolved issues in the baseline. 
The baseline issues were assessed and determined they were resolved or identified to be fixed later.

See the following examples of validating automated accessibility testing results against stored baseline files:
- [jest with a baseline](https://github.com/IBMa/equal-access/tree/main-4.x/accessibility-checker/boilerplates/jest)
- [jest-customRS with a baseline](https://github.com/IBMa/equal-access/tree/main-4.x/accessibility-checker/boilerplates/jest-customRS)
- [jest-selenium with a baseline](https://github.com/IBMa/equal-access/tree/main-4.x/accessibility-checker/boilerplates/jest-selenium)

---
## Scanning multiple pages
You might want to simply scan a set of pages. The Checker provides several approaches that will fit your environment and ecosystem to scan a set of pages, repeatedly scan the same set of pages or files, and compare results.

### Browser extension multi-scan
Start storing scans automatically to combine up to 50 scans into a single Microsoft Excel XLS spreadsheet report.
The multi-scan report identifies common issues across pages and states.

You can use your browser’s DevTools [Checker extension](https://github.com/IBMa/equal-access/wiki#extensions) to manually scan and store each scan report.
Checker users scan after navigating through their web pages or application, changing dynamic content with end-user input or scripting, and after loading additional pages.
Remember to _Start storing scans_ automatically and press the _Scan_ button on each desired state of the page(s).
The details include the _Type_ of issue, such as _Violation_, _Needs review_, or _Recommendation_, and a robust listing the _WCAG Success Criteria_, _Element_, _Xpath_, _Toolkit's Pace of progression level_, and a link to _Help_ to learn _What to do_.
See the User guide, link when installed in Chrome: `chrome-extension://lkcagbfjnkomcinoddgooolagloogehp/usingAC.html#t_multi_scan_report`.

### Command-line multi-scan
In addition to using your browser’s Checker extension and manually scanning and storing each scan report, another way to scan multiple pages is via a command-line approach.
The _accessibility-checker_ module provides a basic command-line utility that will allow scanning files, directories, and a list of URLs:
1. Create a .txt file with a path to files, directories, or a list of URLs to be scanned. This list could be the output generated by your favorite crawler.
2. Provide the `npx achecker` command the full path to your .txt file
   - e.g., `npx achecker path/to/your/file.txt` 
3. Run `npx achecker`
   - e.g., run from a macOS or VSCode terminal

#### Pro tip: 
- To install and run npx, you don't need to install it separately as it comes bundled with [NPM](https://nodejs.org/en/download/); simply install the latest version of [Node.js](https://nodejs.org/en/download/), which includes npm and npx.
- **batch-scan**: To repeatedly scan a list of local .html files, see the [batch-scan](https://github.com/IBMa/equal-access/tree/main-4.x/accessibility-checker/boilerplates/batch-scan) boilerplate in the repo as another approach.
 
#### How to use Command-line multi-scan:
- **Run**: to run a command with npx, type `npx <package-name> <arguments>` in your terminal (e.g. macOS or VSCode).
- **Functionality**: npx allows you to execute commands from npm packages without needing to install them globally.
- **Output**: set your configuration to specify the format of your results. 

#### Prerequisites for Command-line multi-scan
1. Get and use a _crawler_ to create a set of pages automatically or manually create a list of URLs to be scanned
2. Install [NodeJS and NPM](https://nodejs.org/en/download/) (new to NPM? read [about the NodeJS](https://www.npmjs.com/about) ecosystem)

---
### Resources
* See the _**Development notes**_, such as [key files](https://github.com/IBMa/equal-access/wiki/Key-files), [extension architecture](https://github.com/IBMa/equal-access/wiki/Accessibility-Checker-Extension-architecture-notes), and other resources.
* [IBM Equal Access Toolkit](https://www.ibm.com/able/) - guidance for product managers, designers, developers, and testers.
* [Alto Mutual](https://ibm.biz/altoromutual) - a sample banking web app for demonstration and testing.
* [Checker's implementation of ACT rules](https://github.com/IBMa/equal-access/wiki/W3C-ACT-Implementation).
  
#### Support
* [**_Submit a Git issue_**](https://github.com/IBMa/equal-access/issues/new/choose)
* [**_Quick guide_**](https://github.com/IBMa/equal-access/blob/main-4.x/accessibility-checker-extension/src/ts/docs/QuickGuideACApp.tsx) (available to users once installed)
* [**_User guide_**](https://github.com/IBMa/equal-access/blob/main-4.x/accessibility-checker-extension/src/ts/docs/UsingACApp.tsx) more in-depth (available to users once installed)
* [Internal IBM - Slack channel #accessibility-at-ibm](https://ibm-cio.slack.com/archives/accessibility-at-ibm) provides internal support
* [Private IBM - Squad channel #ibma-squad-2](https://ibm-studios.slack.com/archives/GSGN38DQE) for squad discussions
