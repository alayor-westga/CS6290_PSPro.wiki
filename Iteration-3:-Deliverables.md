## Goal (Scope)
In this iteration, we'll include a couple of user stories previously marked as out of scope.

We'll add functionality for investigators and administrators to see closed complaints and view their details
as well as E2E test scenarios that will cover these features.

Finally, a new report will be included that will show complaint statistics aggregated by year in the past 5 years.

## App Download Links
* [EXE File](https://github.com/alayor-westga/CS6290_PSPro/blob/main/installation/i3/PSPro.exe?raw=true) (v3)
* [Installer](https://github.com/alayor-westga/CS6290_PSPro/blob/main/installation/i3/Setup.zip?raw=true) (v3)

_Note: In case the exe file doesn't work, please try with the installer._

In addition, if you receive the error message in your web browser's download bar: 'PSPro.exe is not commonly downloaded and may be dangerous' or 'this file could harm your computer and was blocked', please click the option to 'see more' or 'keep' in your browser. Once the program launches, if Microsoft Defender prevents the app from running, click 'More info' and then select the option to 'Run Anyway.'

## Credentials
* Supervisor (username: **s-001**, password: **1234**)
* Investigator (username: **i-001**, password: **1234**)
* Administrator (username: **a-001**, password: **1234**)


## Iteration Summary
In this iteration we addressed the issues brought forward by Dr. Yoder in the feedback for Iteration #2. Namely, we provided an alert to the user when searching for a citizen does not yield results, and we implemented functionality in the ComplaintList View to order every column in ascending or descending order.

We also added functionality to view closed complaints in the ComplaintList View, as well as the details of these complaints.  This can be accomplished while logged on as an administrator or an investigator.

In addition, we added an option to the drop down list in the ComplaintList View to show only those complaints for officers having more than three complaints in the past year. This feature is helpful for an administrator or an investigator who wants to obtain a quick snapshot of those officers who may need extra attention. This feature could be considered as an early warning system of sorts.

And finally, we implemented a report (using the report function) to generate aggregated data for the past five years, as outlined below under user stories (Issue #81).  This report provides administrators with a snapshot of critical aggregated data elements.

Regarding e2e tests, several were implemented to test the new functionality outlined above.

## Completed User Stories
### As an investigator, I want to:
10. View a list and the details of any closed complaints. _[Issue #76](https://github.com/alayor-westga/CS6290_PSPro/issues/76)_ , _[Issue #78](https://github.com/alayor-westga/CS6290_PSPro/issues/78)_
11. Sort the complaint list by date, officer, citizen, and allegation. _[Issue #87](https://github.com/alayor-westga/CS6290_PSPro/issues/87)_
12. View complaints of officers who have received more than three complaints within the past twelve months _[Issue #88](https://github.com/alayor-westga/CS6290_PSPro/issues/88)_

### As an Administrator, I want to:
7. Generate a report that provides complaint statistics aggregated by year in the past 5 years that will show the following information: 

_[Issue #80](https://github.com/alayor-westga/CS6290_PSPro/issues/80)_, _[Issue #81](https://github.com/alayor-westga/CS6290_PSPro/issues/81)_

* Total number of complaints by year for the past 5 years.
* Most common complaint made by year for the past 5 years.
* Percentage of sustained complaints by year for the past 5 years.
* Most frequently named officer in complaints by year for the past 5 years.
* Most infrequently named officer in complaints by year for the past 5 years.

10. View a list and the details of any closed complaints. _[Issue #77](https://github.com/alayor-westga/CS6290_PSPro/issues/77)_ , _[Issue #79](https://github.com/alayor-westga/CS6290_PSPro/issues/79)_
13. Sort the complaint list by date, officer, citizen, and allegation. _[Issue #87](https://github.com/alayor-westga/CS6290_PSPro/issues/87)_
14. View complaints of officers who have received more than three complaints within the past twelve months _[Issue #88](https://github.com/alayor-westga/CS6290_PSPro/issues/88)_

## Test Report
### Unit Tests
The link to the unit tests can be found [here](https://github.com/alayor-westga/CS6290_PSPro/blob/main/docs/testReports/i3/UnitTestReport.JPG).
### e2e Tests
For this iteration, we added several more e2e tests.  Under 'Manage Complaint As Investigator', we added 'See closed complaint' and 'Complaints for officers having greater than three complaints in past year' to test the new functionality that we added. Under 'Manage Complaint As Administrator' we added 'See Active Complaints by officer' (which we forgot to add last iteration) and 'Complaints for officers having greater than three complaints in past year', which is new functionality.

The link to the end-to-end test report can be found [here](https://cs6290.s3.us-west-1.amazonaws.com/E2ETestsReportI3.html).
![Test Analytics Report Iteration 3](https://github.com/alayor-westga/CS6290_PSPro/blob/main/docs/testReports/i3/TestReportAnalytics.PNG?raw=true)

## Known Bugs
None

## Future Features (number indicates priority)
### As an Officer, I want to:
1. View a list of <strong>closed</strong> complaints in which I am the accused officer, and the details of those complaints.
### As an Administrator, I want to:
2. Manage officers and supervisors in the system (Create, Update, Delete, List).
### As an Investigator, I want to:
3. Create new complaints just like a supervisor.
4. Search for complaints by the complaining party.
### As the System Administrator, I want to:
5. Manage authorization tokens for the DB user when executing Stored Procedures.
