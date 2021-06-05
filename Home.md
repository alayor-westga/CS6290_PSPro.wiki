# Project Overview
The purpose of this new software application is to track complaints from the public against police officers as well as have the ability to create new records of complaints, update these records, assign them to different investigators, close them out, and other similar features.

This software will be built using WinForms and C#.  It will be delivered as a desktop application.

It is intended to be a full-featured internal affairs case management system. The deliverables include:

* Secure login module; personnel are assigned roles, and each role will be able to access defined elements of the program's functionality
* Module to receive and document complaints from the public - to include capture of the citizen's contact information, supervisor making the initial entry, and a summary of the complaint received
* Module for an internal affairs investigator to modify the initial complaint, including adding additional summary notes to the complaint record
* Means for the investigator to record the "findings" of the investigation (generally this will either be not sustained, sustained, exonerated or unfounded)
* Means for the the investigator to close out the investigation
* An administrator module where discipline can be assigned for every case that has been closed
* A reports module that will produce a variety of reports designed to provide aggregated data, as well as data that will enable administrators to identify employees with an above average complaint history

# Vision Statement
Implement a desktop application that enables law enforcement administrators a means to document and investigate citizen complaints against police officers.

# Elevator Pitch
The target audience for the elevator pitch are police administrators.

In conjunction with a tenured police chief and other police leaders, we've developed a software product that will enhance the level of professionalism within your progressive police agency. The software will enable your staff to intake, document and investigate complaints against police officers. This is an important tool that will build greater community trust and accountability within your department. The software will also feature "early warning" reports to help you identify problems early.

# Actors
* **Supervisor**: The person who will receive or intake complaints.
* **Investigator**: The people that will investigate the complaints
* **Administrator**: The person responsible for deciding how to respond to the complaint – the person who will determine discipline

# User Stories
### As a Supervisor, I want to:
1. Login into the System ([Iteration 1](https://github.com/alayor-westga/CS6290_PSPro/wiki/Iteration-1))
2. Enter the contact information for a complaining citizen ([Iteration 1](https://github.com/alayor-westga/CS6290_PSPro/wiki/Iteration-1))
3. Select the officer who is the subject of the complaint ([Iteration 1](https://github.com/alayor-westga/CS6290_PSPro/wiki/Iteration-1))
4. Enter the initial details of the complaint from the citizen ([Iteration 1](https://github.com/alayor-westga/CS6290_PSPro/wiki/Iteration-1))
5. Assign allegation type as: excessive force, courtesy, derelict of duty, dangerous driving, officer safety violation, ethics, conduct unbecoming, other policy violation
6. Search the system for citizens who may have complained in the past about any officer


### As an Investigator, I want to:
1. Login into the System ([Iteration 1](https://github.com/alayor-westga/CS6290_PSPro/wiki/Iteration-1))
2. View the details of complaints 
3. Search for complaints by an officer ([Iteration 1](https://github.com/alayor-westga/CS6290_PSPro/wiki/Iteration-1))
4. Search for complaints by complaining party
5. View all active complaints
6. Add date-time stamped information to complaints
7. Add a Disposition to complaints as either sustained, not sustained, exonerated, or unfounded
8. Close complaints once the investigation is completed 

### As an Administrator, I want to:
1. Login into the System ([Iteration 1](https://github.com/alayor-westga/CS6290_PSPro/wiki/Iteration-1))
2. View a list of all complaints ([Iteration 1](https://github.com/alayor-westga/CS6290_PSPro/wiki/Iteration-1))
3. View a list of complaints by 'officer' ([Iteration 1](https://github.com/alayor-westga/CS6290_PSPro/wiki/Iteration-1))
4. View complaints of officers who have received more than three complaints within the past twelve months
5. Assign discipline and record it in the system (none, letter of reprimand, suspension, demotion, termination
6. Generate a report that provides an overview of all complaints and provides some useful aggregated data (TBD)

# Out Of Scope User Stories 
### As an Administrator, I want to:
* Manage officers and supervisors in the system (Create, Update, Delete, List).

