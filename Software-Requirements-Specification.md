# Chapter 1: Introduction

## 1.1	Purpose
## 1.2	Intended Audience
## 1.3	Intended Use
## 1.4	Product Scope
## 1.5	Risk Definition 

# Chapter 2: Overall Description
## 2.1	User Classes and Characteristics
## 2.2	User Needs
## 2.3	Operating Environment

Operating environment for Hospital Management System is shown as below-

### • Hardware Requirements:
* Personal Computers (PCs) or laptops with at least :
(Processor: Intel Core i3 or equivalent,
RAM: 4 GB or higher,
Storage: 250 GB HDD or SSD)

* Mobile Devices:( Compatible with iOS and Android platforms)
### • Software Requirements:

_1. Operating System:_

* Server: Linux (Ubuntu, CentOS) or Windows.

*  Workstations: Windows, macOS, or Linux.
* Mobile Devices: iOS or Android.


_2. Database Management System:_

* MySQL or Microsoft SQL Server

_3. Programming Languages:_
* HTML, CSS, JavaScript (UI).
* Backend: Python

_4. Security Software:_
* Encryption for data transmission.
* Firewall, antivirus.

_5. Authentication and Authorization_
* Secure login methods
* Role-based permissions

### • Environmental Considerations:

_1.Backup and Disaster Recovery:_
* Regular data backups.
* Robust disaster recovery plan.

_2.Scalability:_
* Design for easy Scalability.

### • Network Requirements
* wired (Ethernet) and wireless (WiFi) network connection
## 2.4	Constraints
### 1. Technology Constraints:
* Compatibility with existing technologies in the hospital infrastructure.
* Adherence to technology standards and protocols.
### 2. Time Constraints:
* Project timelines and deadlines for system development and deployment.
* Time required for testing, training, and implementation.
### 3. Budget Constraints:
* Financial limitations for the development, maintenance, and ongoing support of the system.
* Cost-effective technology solutions.
### 4. Regulatory Compliance:
* Adherence to local building codes and regulations.
* Compliance with healthcare and data protection laws.
### 5. Resource Availability:
* Availability of skilled architects, developers, and project managers.
* Access to necessary construction materials and equipment.
### 6. Building Codes:
* Adherence to local and international building codes.
* Compliance with safety and accessibility standards.
### 7. Energy Efficiency:
* Design considerations for energy-efficient technologies.
* Compliance with environmental standards and sustainability goals
## 2.5	Assumptions 
There are some potential factors and assumptions that may impact the fulfillment of requirements. Here are
some factors and assumptions to consider:
### Factors that may impact fulfillment of requirements:
**1. Budget Constraints:**
* Limited financial resources may impact the ability to implement certain features or acquire necessary hardware and software.

**2. Time Constraints:**
* Tight project deadlines may affect the thorough testing and validation of the system, potentially leading to compromises in quality.

**3. Resource Availability:**
* Availability of skilled personnel, can impact the speed and quality of system development.

**4. Technological Changes:**
* Rapid changes in technology may impact the compatibility and longevity of the chosen technologies for the HMS(Hospital Management System).

**5. User Acceptance:**
* User acceptance is critical for the success of the system; resistance or reluctance from end-users may impact the effectiveness of the HMS.

### Assumptions that may turn out to be false:

**1. User Adoption:**
* Assuming that all users will seamlessly adopt the new system without resistance might be overly optimistic. User training and change management strategies should be robust.

**2. Data Accuracy:**
* Assuming that all data entered into the system will be accurate may not hold true. Data validation and cleansing processes should be in place to handle potential inaccuracies.

**3. Hardware/Software Compatibility:**
* Assuming that the chosen hardware and software will remain compatible over time may lead to issues as technologies evolve. Regular updates and compatibility checks are necessary.

**4. Scalability:**
* Assuming that the system will seamlessly scale to accommodate future growth may be unrealistic. Periodic assessments and scalability planning should be part of the long-term strategy.

**5. Stakeholder Involvement:**
* Assuming consistent and active stakeholder involvement throughout the project might be optimistic. It’s essential to have mechanisms in place to ensure ongoing communication and collaboration.


# Chapter 3: Requirements

## 3.1	Functional Requirements

### 3.1.1: Book ambulance
***


### 3.1.2: Make appointment
***

### 3.1.3: Prescribe patient
***

### 3.1.4: Conduct medical test
***

### 3.1.5:  Collect report
***
**As a** patient, **I want** to access, view and download my test reports, **so that** I can access my medical reports, understand about my health and actively take part in my treatment decisions.

**Acceptance Criteria:**

* The medical report should include details such as test type, date and any important notes.

* The medical report should be available to be downloaded in commonly used formats (e.g. PDF).

* I should be notified when my reports become available.

* Lastly, my medical information should be kept confidential and secured.

**Confirmation:**

**Success:**

* Each time I access a report, a success message should appear, displaying the report details and
confirming successful retrieval.

* After initiating the download, a success confirmation should display, indicating the successful down-
load of the report.

* Whenever a new report or update is available, a notification should pop up, confirming the avail-
ability of new information.

* An assurance message confirming the security of the patient’s medical information should appear
within the portal.

**Failure:**

* If there is an issue retrieving a report, an error message should appear, indicating the failure and
advising to try again later.

* In case of download failure, an error message should appear, notifying the patient about the issue
and suggesting alternative actions.


### 3.1.6: Get admitted
***
**As a** patient, **I want** to initiate the process of admission through the Hospital Management System (HMS), **so that** I can receive necessary medical care and treatment at the hospital.

**Acceptance Criteria:**
* I should be able to access HMS admission section and provide necessary information.
* I should receive confirmation of admission and allocated bed with assigned room.

**Confirmation:**

**Success:**

1. Upon successful submission of personal and medical details, a confirmation message should display, indicating that the admission process has been initiated.
2. Upon verification and approval of the admission request by hospital staff, a confirmation message should appear, indicating the successful approval of the admission, providing details about the bed number and room.

**Failure:**
1. If there is a submission failure due to incomplete or incorrect information, an error message should appear, guiding the patient to fill in the necessary details accurately.
2. In case of rejection due to any reason, an error message should be displayed, informing the patient about the rejection and providing alternative instructions or options and if there is an issue with bed allocation, an error message should appear, advising the patient to contact the hospital staff
for assistance.

### 3.1.7: Allocate Bed
***
**As a** hospital administrator, **I want to** be able to allocate beds for patients, **So that** I can efficiently manage the hospital's bed occupancy and provide timely care to patients.

**Acceptance Criteria:**

_1.	Access Bed Occupancy Status:_

As a user, I want to access the hospital management system to view the current bed occupancy status beds along with their types (e.g., general, private, intensive care).

_2.	Real-time Bed Availability Updates:_

The system should provide real-time updates on bed availability to avoid double allocations.

_3.	Update Patient's Record:_

After allocation, the system should update the patient's record with the assigned bed details.

_4.	Trigger Notifications:_

The bed allocation process should trigger notifications to relevant hospital staff, including nurses and administrative personnel.

**Success:**
* Upon successful bed allocation, a confirmation message should be displayed, indicating the assigned bed details for the patient.
* The patient's status should be updated to "Admitted," reflecting the successful bed allocation.

**Failure:**

* If there are issues accessing the bed information, an error message should guide user on corrective actions.
* If all beds of a specific type are occupied, the system should notify user, and user should have the option to allocate a different bed type or wait for availability.
* If there are technical issues during the allocation process, the system should provide an error message.

### 3.1.8: Buy medicine
***

**As an** admitted patient, **I want** to purchase prescribed medicines through the hospital management system, **So that** I can conveniently obtain the necessary medications prescribed by my doctor. 

**Acceptance Criteria:** 

_1.	Verify Prescription Details:_

The system should allow patient to review and verify the details of the prescribed medicines.

_2.	Add Medicines to Cart:_

Patient should be able to add the prescribed medicines to a virtual cart within the patient portal for easy purchase.

_3.	View Total Cost:_

The system should calculate and display the total cost of the selected medicines in the cart, including any applicable taxes or fees.

_4.	Provide Secure Payment Options:_

The system should offer secure payment options, such as credit/debit cards or other approved methods, for the purchase of prescribed medicines.

_5.	Track Order Status:_

After completing the purchase, the system should provide real-time updates on the status of the order.

_6.	Access Digital Receipt:_

The system should generate and make available a digital receipt for the purchased medicines, accessible to the patient through the patient portal for reference or reimbursement purposes.

**Success:**
* After confirming the purchase, patient should receive a success message indicating that the purchase order has been successfully submitted.
* The system should update the inventory to reflect the purchased medicines and their quantities.

**Failure:**
* If selected medicine is out of stock, the system should notify the user and provide alternatives or suggest a backorder option.
* In case of any failure scenario like failure in payment, the system should provide a clear error message indicating the nature of the problem and appropriate steps for resolution.
* A log of the failure should be generated for system administrators to review and address the issue promptly


### 3.1.9: Create bill and discharge patient
***
 
### 3.1.10: Pay bill
***

## 3.2	Non Functional Requirements
***
**Performance Requirements:**

**Security Requirements:**

**Safety Requirements:**

**Quality Requirements:**

## Appendices
### Glossary: