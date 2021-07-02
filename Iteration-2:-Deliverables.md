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

## Iteration Summary
For this iteration, we added additional functionality and additional tests. The Investigator Dashboard was further built-out, enabling a logged-on Investigator to select a disposition for the complaint, and save the selection to the database. In addition, an Investigator can also click on the button "See Notes", and bring up another dialog box that will allow the Investigator to view all notes entered. These notes include the initial entry by the Supervisor who created the complaint and are date/time stamped with the person who created the note. All notes are appended to the top of the list. An Investigator may elect to change the disposition at any time prior to an administrator assigning discipline to the complaint.

We also built-out the Administrator Dashboard, which is very similar to the Investigator Dashboard, except the Administrator selects discipline (whereas the Investigator assigns a disposition).  The Administrator can only assign discipline after the Investigator assigns a disposition. Once the discipline is assigned, the complaint is now considered "closed" and will no longer appear in the Complaint List. The Administrator can add notes to the complaint, just like an Investigator. It should be noted that initially there was not a plan to allow Administrators to add notes. However, because the Notes dialog was implemented with user control, it made sense to re-use the same template and code for the Administrator Dashboard.  After all, the Administrator, may desire to make a note justifying his or her assignment of discipline.

Once these user stories were implemented, we realized that closed complaints were no longer accessible and can't even be viewed. In the next iteration, we will add functionality that will allow closed complaints to be viewed, but not altered.

In addition, during this iteration, we also added additional tests, as described below.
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
We added a couple of scenarios to the "Add New Complaint" feature to make sure supervisors can add complaints using citizens that are already exist in the system. In addition, we also added a scenario to ensure a complaint can successfully be added using an existing citizen, where the citizen information is updated on the form before saving the complaint. It was important to test all of these scenarios, since each one invokes different code in  model, view, controller and DAL.

Additional test scenarios were added to verify investigators and administrators can append notes to a complaint. We also check to ensure investigators can assign a disposition to a complaint, and administrators can assign discipline.

We added a scenario step that verifies a complaint can no longer be seen by an investigator when the administrator assigns its discipline.
Finally, we added a scenario that makes sure the complaint list is correctly filtered when selecting an officer from the officer's UI combo box in the investigator and administrator dashboards.

The E2E test results can be found [here](https://cs6290.s3.us-west-1.amazonaws.com/E2ETestsReportI2.html#/document/Standalone).

![E2E Test Statistics](https://raw.githubusercontent.com/alayor-westga/CS6290_PSPro/main/docs/testReports/i2/TestReportAnalytics.png)

### [Scope and initial issues for Iteration 3](https://github.com/alayor-westga/CS6290_PSPro/wiki/Iteration-3)