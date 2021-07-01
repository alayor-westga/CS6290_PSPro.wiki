## Goal (Scope)
Provide access functionality to Supervisors, Investigators, and Administrators. 
Add basic functionality to add and view Complaints. We will include DB access in this iteration.

## App Download Links
* [EXE File](https://github.com/alayor-westga/CS6290_PSPro/blob/main/installation/i1/PSPro.exe?raw=true) (v1)
* [Installer](https://github.com/alayor-westga/CS6290_PSPro/blob/main/installation/i1/Setup.zip?raw=true) (v1)

_Note: In case the exe file doesn't work, please try with the installer._

In addition, if you receive the error message in your web browser's download bar: 'PSPro.exe is not commonly downloaded and may be dangerous' or 'this file could harm your computer and was blocked', please click the option to 'see more' or 'keep' in your browser. Once the program launches, if Microsoft Defender prevents the app from running, click 'More info' and then select the option to 'Run Anyway.'

## Credentials
* Supervisor (username: **s-001**, password: **1234**)
* Investigator (username: **i-001**, password: **1234**)
* Administrator (username: **a-001**, password: **1234**)

## Completed User Stories
### As a Supervisor, I want to:
1. Login into the System. _[Issue #25](https://github.com/alayor-westga/CS6290_PSPro/issues/25)_
2. Enter the contact information for a complaining citizen.  _[Issue #27](https://github.com/alayor-westga/CS6290_PSPro/issues/27)_
3. Select the officer who is the subject of the complaint. _[Issue #29](https://github.com/alayor-westga/CS6290_PSPro/issues/29)_
4. Enter the initial details of the complaint from the citizen. _[Issue #30](https://github.com/alayor-westga/CS6290_PSPro/issues/30)_
5. Search for existing Citizens by first or last name, OR by phone number, OR by email _[Issue #51](https://github.com/alayor-westga/CS6290_PSPro/issues/51)_
6. Edit existing citizen information associated with the complaint before saving complaint to the DB _[Issue #46](https://github.com/alayor-westga/CS6290_PSPro/issues/46)_
7. Assign allegation type as excessive force, courtesy, derelict of duty, dangerous driving, officer safety violation, ethics, conduct unbecoming, other policy violation _[Issue #55](https://github.com/alayor-westga/CS6290_PSPro/issues/55)_

### As an investigator, I want to:
1. Login into the System. _[Issue #25](https://github.com/alayor-westga/CS6290_PSPro/issues/25)_
2. View a list of all active complaints. _[Issue #31](https://github.com/alayor-westga/CS6290_PSPro/issues/31)_
3. View a list of active complaints by 'officer'. _[Issue #38](https://github.com/alayor-westga/CS6290_PSPro/issues/38)_

### As an Administrator, I want to:
1. Login into the System. _[Issue #25](https://github.com/alayor-westga/CS6290_PSPro/issues/25)_
2. View a list of all active complaints. _[Issue #32](https://github.com/alayor-westga/CS6290_PSPro/issues/32)_
3. View a list of active complaints by 'officer'. _[Issue #33](https://github.com/alayor-westga/CS6290_PSPro/issues/33)_

### As the System Administrator, I want to:
1. Use credentials of DB user with only permissions to a predefined set of Stores Procedure to be included in the system's source code. _[Issue #39](https://github.com/alayor-westga/CS6290_PSPro/issues/39)_

_See the complete list of user stories [here](https://github.com/alayor-westga/CS6290_PSPro/wiki#user-stories)_

## Iteration #1 Summary
For iteration #1, the team has delivered a functional application. PSPro allows Supervisors, Investigators, and Administrators to access different parts of the system, based on their login credentials.  

Specifically, Supervisors who are logged on gain access to a screen to create a new citizen complaint. The supervisor will enter the contact information for the citizen complaining, indicate the officer who is accused, the type of the allegation and a brief description of the complaint. Alternatively, before generating a complaint, the investigator may elect to search for an existing citizen in the database who has made a past complaint. The supervisor may then choose to select the existing citizen and use this citizen for the new complaint (hence, there can be multiple complaints associated with the same citizen).

Investigators and Administrators who are logged in are shown a screen with all active complaints (that were created by the Supervisors). Both investigators and administrators are also able to select individual officers to display only the complaints associated with that officer.

For this iteration, this team also created the database, which is hosted by a server in Azure cloud. The DB script itself, a stored procedures script and a data script have also been created in case the DB needs to be recreated.

The MVC design principle was employed in the creation of this software application.

And finally, a full spectrum of tests have been implemented, and the details of both unit test and e2e tests are described in the test report below.

Regarding specific user stories, they are described above in detail, and each one has been implemented.

_List of completed Iteration 1 [issues](https://github.com/alayor-westga/CS6290_PSPro/issues?q=is%3Aissue+is%3Aclosed+milestone%3A%22Iteration+1%22)_

## Test Report
For this project, we added two types of tests: Unit Tests and End-to-End (E2E) Tests.

For the Unit Tests, we made use of the framework MSTest integrated with the IDE Visual Studio 2019. We focused our unit test coverage on the Controller classes of our application. Our intention is to implement most of the logic in those classes. We made use of [Moq](https://github.com/Moq/moq4/wiki/Quickstart) to Mock the DAL classes that interact with the Controller classes.

The Unit Tests results can be found [here](https://raw.githubusercontent.com/alayor-westga/CS6290_PSPro/main/docs/testReports/i1/UnitTestsReport.png).

For the E2E Tests, we made use of the frameworks [FlaUI](https://github.com/FlaUI/FlaUI) and [SpecFlow](https://specflow.org/).

FlaUI helped us automatize the interaction with the app by entering information in fields and clicking buttons automatically in order to run assertions on the behavior of the app using the UI components. _E.g. if the wrong credentials are entered in the Login Form, verify that an error message is shown._

SpecFlow helped us implement Behavior-driven Development (BDD) by adding executable sentences that are intended to be read by non-programmers. 

Here's an example:
- Scenario: Add new complaint with empty information 
    - When click on save
    - Then the first name field is labeled as required
    - And the officer field is labeled as required
    - And the allegation field is labeled as required
    - And the complaint summary field is labeled as required

Each of these sentences is a single method being executed. These methods can click buttons and enter information in fields (using FlaUI) or run assertions (using NUnit).

Our E2E tests cover the whole application (UI, Controllers, and Database). Meaning that we didn't implement any kind of [Test Mocking](https://en.wikipedia.org/wiki/Mock_object).
We achieved this by creating a local DB instance with the same schema as the production DB where real information is being saved.

The E2E test results can be found [here](https://cs6290.s3.us-west-1.amazonaws.com/E2ETestsReportI1.html#/document/Standalone).

![E2E Test Statistics](https://raw.githubusercontent.com/alayor-westga/CS6290_PSPro/main/docs/testReports/i1/TestReportAnalytics.png)


### [Scope and initial issues for Iteration 2](https://github.com/alayor-westga/CS6290_PSPro/wiki/Iteration-2:-Deliverables)

