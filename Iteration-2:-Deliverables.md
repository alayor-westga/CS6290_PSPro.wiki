## Goal (Scope)
* Allow investigators and administrators to select and view the details of any complaint from the list
* Allow investigators to add date-time stamped information to the complaint and assign a disposition to the complaints
* Allow administrators to add date-time stamped information to the complaint and to assign discipline to the complaint
* Add unit and/or e2e tests to test all code that will implement the user stories in this iteration

## App Download Links
* [EXE File](https://github.com/alayor-westga/CS6290_PSPro/blob/main/installation/i2/PSPro.exe?raw=true) (v2)
* [Installer](https://github.com/alayor-westga/CS6290_PSPro/blob/main/installation/i2/Setup.zip?raw=true) (v2)

_Note: In case the exe file doesn't work, please try with the installer._

In addition, if you receive the error message in your web browser's download bar: 'PSPro.exe is not commonly downloaded and may be dangerous' or 'this file could harm your computer and was blocked', please click the option to 'see more' or 'keep' in your browser. Once the program launches, if Microsoft Defender prevents the app from running, click 'More info' and then select the option to 'Run Anyway.'

## Credentials
* Supervisor (username: **s-001**, password: **1234**)
* Investigator (username: **i-001**, password: **1234**)
* Administrator (username: **a-001**, password: **1234**)

## Completed User Stories
### As an investigator, I want to:
1. Select and view the details of any complaint from the list. _[Issue #58](https://github.com/alayor-westga/CS6290_PSPro/issues/58)_
2. Add date-time stamped information to complaints. _[Issue #59](https://github.com/alayor-westga/CS6290_PSPro/issues/59)_
3. Add a Disposition to complaints as either sustained, not sustained, exonerated, or unfounded. _[Issue #60](https://github.com/alayor-westga/CS6290_PSPro/issues/60)_

### As an Administrator, I want to:
4. Select and view the details of any complaint from the list. _[Issue #61](https://github.com/alayor-westga/CS6290_PSPro/issues/61)_
5. Add date-time stamped information to the complaint. _[Issue #71](https://github.com/alayor-westga/CS6290_PSPro/issues/71)_
6. Close the Complaint by Assigning a discipline and record it in the system (none, letter of reprimand, suspension, demotion, termination. _[Issue #62](https://github.com/alayor-westga/CS6290_PSPro/issues/62)_

_See the complete list of user stories [here](https://github.com/alayor-westga/CS6290_PSPro/wiki#user-stories)_

## Test Report
### Unit Tests
We added unit tests to the complaint controller to make sure the investigator and administrator can set a disposition and discipline to the complaint, respectively. We also added tests to check both user types can add comments (or notes) to a complaint.

The Unit Tests results can be found [here](https://raw.githubusercontent.com/alayor-westga/CS6290_PSPro/main/docs/testReports/i2/UnitTestReport.png).

### E2E Tests
A total of 7 new E2E test scenarios were included in this iteration. 
We added a couple of scenarios to the "Add New Complaint" feature to make sure supervisors can add complaints from citizens that are already registered on the system. And also, to make sure that any modification to the citizen info is reflected in the database. 

Another couple of test scenarios were added to make sure investigators and administrators can append notes to a complaint. Also, we make sure investigators can add a disposition to a complaint, and administrators can add a discipline.
We added a scenario step that verifies a complaint can no longer be seen by an investigator when the administrator sets its discipline.
Finally, we added a scenario that makes sure the complaint list is correctly filtered when selecting an officer from the officer's UI combo box in the investigator and administrator dashboards.

The E2E test results can be found [here](https://cs6290.s3.us-west-1.amazonaws.com/E2ETestsReportI2.html#/document/Standalone).

![E2E Test Statistics](https://raw.githubusercontent.com/alayor-westga/CS6290_PSPro/main/docs/testReports/i2/TestReportAnalytics.png)

### [Scope and initial issues for Iteration 3](https://github.com/alayor-westga/CS6290_PSPro/wiki/Iteration-3)