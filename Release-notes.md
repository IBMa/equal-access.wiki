The following format should be use for the release notes and PRs. The release notes are autogenerate from the PRs. 

Extension
feature()
fix()
chore()

CI/CD Packages
feature()
fix()
chore()

Rule updates
newrule(rude ID)description
fixrule()
chore()

Sample from 3.1.42release:
What's Changed
Extension
feature(extension) Add FAQ for Content Security Policies in https://github.ibm.com/IBMa/E2E/issues/1234
CI/CD Packages
feature(node) Make new excel spreadsheets from CI packages in https://github.ibm.com/IBMa/E2E/issues/1219
feature(node,karma,cypress) Update the feature list and highlight multi-scan in the user documentation in https://github.ibm.com/IBMa/E2E/issues/1230
fix(node) Handle custom cacheFolder in achecker.yml in https://github.ibm.com/IBMa/E2E/issues/1240
Rule updates
newrule(text_spacing_valid) Check letter and word spacing and line height and map to ACT in https://github.ibm.com/IBMa/E2E/issues/1164
fixrule(WCAG20_Img_HasAlt) Include aria-label check in https://github.ibm.com/IBMa/E2E/issues/1137
fixrule(IBMA_Color_Contrast_WCAG2AA) Check transparency correctly when checking color contrast in https://github.ibm.com/IBMa/E2E/issues/1224
fixrule(WCAG20_Object_HasText) Correctly check when object has child content in https://github.ibm.com/IBMa/E2E/issues/1190
fixrule(WCAG20_Label_RefValid) False positive for label missing content when both label and the labelled for element are hidden in 

