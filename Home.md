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

### Packages for test automation 
Packages are available for integrating into your Continuous Integrations/Continuous Development (CI/CD) environments, such as Node Package Manager [NPM](https://www.npmjs.com/) for JavaScript environments and testing frameworks (parsing engines) such as Selenium, Puppeteer, Playwright, and Zombie:
- [NodeJS module](https://www.npmjs.com/package/accessibility-checker)
- [Karma plugin](https://www.npmjs.com/package/karma-accessibility-checker), [package deprecated April 2023](https://www.npmjs.com/package/karma)
- [Cypress package](https://www.npmjs.com/package/cypress-accessibility-checker)
- [Java package](https://central.sonatype.com/artifact/com.ibm.able/accessibility-checker) on Maven 

### Videos
* [Intro video](https://www.ibm.com/able/toolkit/tools#develop) - An introduction to the browser web developer tools extension and how to install it
* [Focus view video](https://www.ibm.com/able/toolkit/tools#develop) - A demo of the ‘_Focus view_’ feature for unit testing
* [Create reports video](https://www.ibm.com/able/toolkit/tools#develop) - A demo of how to create reports and scan multiple pages

### Resources
* See the _**Development notes**_, such as [key files](https://github.com/IBMa/equal-access/wiki/Key-files), [extension architecture](https://github.com/IBMa/equal-access/wiki/Accessibility-Checker-Extension-architecture-notes), and other resources.
* [IBM Equal Access Toolkit](https://www.ibm.com/able/) - guidance for product managers, designers, developers, and testers.
* [Alto Mutual](https://ibm.biz/altoromutual) - a sample banking web app for demonstration and testing.
* [Checker's implementation of ACT rules](https://github.com/IBMa/equal-access/wiki/W3C-ACT-Implementation).
  
#### Support
* [**_Submit a Git issue_**](https://github.com/IBMa/equal-access/issues/new/choose)
* [**_Quick guide_**](https://github.com/IBMa/equal-access/blob/master/accessibility-checker-extension/src/ts/docs/QuickGuideACApp.tsx) (available to users once installed)
* [**_User guide_**](https://github.com/IBMa/equal-access/blob/master/accessibility-checker-extension/src/ts/docs/UsingACApp.tsx) more in-depth (available to users once installed)
* [Internal IBM - Slack channel #accessibility-at-ibm](https://ibm-cio.slack.com/archives/accessibility-at-ibm) provides internal support
* [Private IBM - Squad channel #ibma-squad-2](https://ibm-studios.slack.com/archives/GSGN38DQE) for squad discussions
