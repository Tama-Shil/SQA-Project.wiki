**Date/Location**: February 26, 2024, Discord Event

**Attendees:** Sadia Afrin (SA), Tama Shil (TS), Prokash Maitra (PM), Pritam Saha (PS), Nasim Hossain (NH)

**Meeting Length:** 35 minutes

**Start time:** 5.00pm
**End time:** 5.35pm
## Discussion about Sprint-2 
## Sprint-2 backlog:

•	Make Appointment(PM)

•	Conduct Medical Test(NS)

•	Collect Report(SA)

•	Buy Medicine(PS)

•	Discharge Patient(TS)

## Completed features for sprint-2:

During Sprint-2, our team focused on implementing core functionalities for the Hospital Management System (HMS) project using the Agile Scrum model. All the features that were assigned to sprint-2 have been completed following the instructions provided by our teacher including TDD, CI, Coding standards and Documentation tools.

### Each group members completed the features with-

•	Test Driven Development (TDD) with Pytest

•	Continuous Integration (CI) with Github Actions

•	Group discussed coding standards 

•	Sphinx documentation tool

## Features description:

### Make Appointment
**Done feature: **

* Implemented basic appointment scheduling functionality allowing users to select a date and time slot.
* A notification will be sent to user about the time.
* Applied TDD with pytest to the features for testing.
* Applied CI with github actions to automate testing, ensuring code quality and reliability throughout development.

**Not Done feature: **

* Future enhancement: Implement email notifications to remind users of upcoming appointments and provide relevant details.
* Future enhancement: Integration with a notification system for healthcare providers to receive real-time updates on appointment schedules.


### Conduct Medical Test
**Done feature: **
* PDF Generation: Generates a PDF document using ReportLab.
* Table Creation: Creates a styled table with the provided data.
* PDF Attachment: Attaches the generated PDF to an HTTP response.
* Form Submission: Handles form submission and saves the test record.
* Success Message: Displays a success message after saving the test record.

**Not Done features: **
* Displaying Test Record Details: Does not display test record details to the user.
* User Interface for Test Record Display: No dedicated page or UI for viewing test records.
* Testing Views and Functionality: Lack of unit tests or integration tests.
* Styling the Test Record Display Page: If implemented, lacks styling for better user experience.


### Collect Report
**Done feature: **
* Added a feature where a patient has to submit a form if he wants to collect reports of conducted medical tests. 
* If the report is not found in the database, a failure message is shown.
* Applied TDD with pytest to the features for testing.
* Applied CI with github actions to automate testing, ensuring code quality and reliability throughout development.

**Not Done feature: **
* If the desired report is found in the database, then it is fetched from the database and shown to the user(patient) and an option to download the report appears by clicking which, the user(patient) can download the report in pdf format. (will be done when login authentication is implemented).

### Buy Medicine
**Done feature: **
* Added features for buying medicines prescribed on prescription of the patient. The medicines are listed based on the availability. 
* The patient can select and provide a quantity of medicines.
* After confirming a list will be provided with patient’s information with name,id and cabin number and medicine list with total bill.
* Applied TDD with pytest to the features for testing.
* Applied CI with github actions to automate testing, ensuring code quality and reliability throughout development.

**Not Done feature: **
* Did not add online payment option for buying payment as the patient will do all the payment at once.
* If the medicine is out of stock or not available the notification system is not created( Working on it)


### Discharge Patient

**Done feature: **  
* Added features for patient’s discharge process based on payment clearance.
* If the payment is paid, the patient’s discharge is confirmed,
* If the payment is not paid a message is shown notifying about payment clearance.
* Applied TDD with pytest to the features for testing.
* Applied CI with github actions to automate testing, ensuring code quality and reliability throughout development.

**Not Done feature: **
* The cabin number is not made available (As it was built in another app. It will be done in final product)
* The payment due do not redirect to make payment options it just show a message.

