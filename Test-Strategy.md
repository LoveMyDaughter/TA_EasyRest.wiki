This document is common to the entire project. It does not change often, describes the general principles that govern the testing process, and answers the questions: how, where, and with what help we will conduct testing.


***

## Testing Flow
According to the testing pyramid, we have a current flow.

|Stages|When|Where|How|Responsible persons|Notes|
|-|-|-|-|-|-|
|Testing requirements|Before starting work on tasks|Requirements in Wiki|Analyzing the clearness and testability|QA team|Requirements are made from the product investigation|
Code review|On pull-request; on demand|GitHub|GitFlow; Code Conventions|Teammates|Pull-requests must be approved at least by 2 teammates. The teachlead’s approve is obligatory. The pull-request’s owner is responsible for the merge. No one can push to main branch directly
Static code analysis|Unavailable|On dev  environment|||The code is unavailable
Unit testing|Unavailable|||Dev team|The code is unavailable
Integration testing|On demand|Local / QA  environment|Manual running tests from VisualStudio|QA team|We don’t have acceptance flow for integrations tests
UI-testing|Scheduled daily regression testing; on demand testing|CI server|According to manual test cases|QA team|Selenium based tests. OS: Windows. Browser: Chrome. Reporting: ReportPortal.
Deployment|Needless|CI/CD server|Automatically||We don’t have product code changes
Acceptance testing|Needless||||Because of the absence of code changes UI-testing is enough

