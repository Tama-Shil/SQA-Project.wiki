# Chapter 1: Introduction

## 1.1	Purpose
A Hospital Management System (HMS) integrates and streamlines a variety of clinical and administrative
duties essential to the effective operation of healthcare institutions.
The purpose of a Hospital Management System is:
• To centralize patient information for efficient management of records and treatment plans.
• To optimize appointment scheduling and resource allocation.
• To facilitate easy communication among healthcare professionals.
• To manage inventory, billing and financial processes optimally.
• To digitize medical records to enhance accuracy and accessibility, aiming to elevate the standard of
healthcare.
## 1.2	Intended Audience
In a hospital management system, the intended audience refers to the various stakeholders, professionals, or
users who are expected to use, benefit from, or interact with the system. This includes administrators, health-
care providers, patients, support staff, and other relevant parties who are the primary users or beneficiaries of
the system’s functionalities and features. The system is designed to meet the needs and requirements of these
specific groups within the healthcare environment.
The intended audience for a hospital management system typically includes:
• Hospital Administrators: Responsible for overseeing the overall functioning and operations of the
hospital.
• Healthcare Providers: Including doctors, nurses, and other medical staff directly involved in patient
care.
• Patients: Accessing their own medical records, scheduling appointments, and interacting with the
healthcare system.
• Medical Records Staff: Involved in maintaining and managing patient records.
• Finance and Billing Departments: Handling financial transactions, invoicing, and budgeting within
the hospital.
• Pharmacists: Involved in inventory management and prescription dispensing.
Each audience has specific needs and uses different aspects of the hospital management system to fulfill their
roles within the healthcare ecosystem.
## 1.3	Intended Use
The intended use of a Hospital Management System (HMS) is to integrate and enhance various aspects of
healthcare administration and patient care within a hospital or healthcare facility. Some key intended uses
include:
• Patient Information Management: An effective Hospital Management System (HMS) centralizes
patient information, creating a comprehensive database that includes medical history, current diagnoses,
treatment plans, prescriptions, and follow-up appointments. This centralized repository ensures that
healthcare providers have quick access to accurate and up-to-date patient data, enabling them to make
informed decisions and provide personalized care. Moreover, it minimizes the chances of errors arising
from incomplete patient records.
• Appointment Scheduling: The HMS streamlines appointment scheduling for patients and healthcare
professionals. It introduces efficiency by allowing patients to schedule appointments online or through
designated interfaces. For healthcare providers, it optimizes their schedules, reducing waiting times
and ensuring that resources, including doctor availability and necessary equipment, are appropriately
allocated. This not only enhances patient satisfaction by minimizing waiting periods but also improves
the overall operational efficiency of the healthcare facility.
• Inventory and Resource Management: Efficient management of hospital inventory and resources
is critical for ensuring smooth operations. The HMS facilitates real-time tracking and management of
medical supplies, equipment, and medications. By maintaining optimal stock levels and automating
inventory replenishment processes, it minimizes the risk of shortages or excess stock, leading to better
resource utilization and cost management.
• Billing and Financial Management: A robust HMS streamlines billing processes, invoicing, and
payment tracking. It automates billing tasks, reducing manual errors and ensuring accuracy in financial
transactions. It generates detailed invoices that reflect the services provided to patients, tracks payments,
and manages insurance claims. This not only simplifies the billing process for patients but also helps the
hospital maintain a transparent and efficient financial system.
• Patient Care Enhancement: Ultimately, the core purpose of an HMS is to improve patient care. By
consolidating patient information, optimizing appointment scheduling, managing resources efficiently,
and streamlining financial processes, the HMS contributes to enhancing the overall quality of care.
Access to accurate and comprehensive patient data enables healthcare providers to make informed deci-
sions, reducing the chances of medical errors and ensuring that patients receive personalized and timely
treatments, ultimately leading to improved health outcomes.
These functionalities collectively contribute to creating a well-organized, efficient, and patient-centric health-
care environment within the hospital.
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
**As a** hospital staff member, **I want** the ability to call an ambulance directly from the Hospital Management System, **so that** we can quickly and efficiently respond to emergency situations and provide timely medical assistance to patients in need.

**Acceptance Criteria:**

1. Initiating the Ambulance Request: The system should provide a clear and user-friendly interface for initiating an ambulance request.
1. Patient Information Input: When initiating the ambulance request, the system should prompt the user to enter essential information about the patient and a brief description of the medical emergency.
1. Emergency Contacts and Notifications: The system should allow users to specify emergency contacts who will be notified automatically when an ambulance is requested.
1. Cancellation Feature: The system should provide a confirmation prompt to avoid accidental cancellations.
1. Logging and Reporting: The Hospital Management System should maintain a log of all ambulance requests, including details such as the date, time, patient information, and the ambulance assigned.

**Success:**
* The patient will be redirected to ambulance request page, if he/she provides information successfully.
* After successful ambulance request, the ambulance will be allocated for specific patient
* If the request is cancelled successfully, the ambulance call will be immediately terminated.
* After successful check in the hospital, ambulance will be reported.

**Failure:**
* If there is an issue in providing information, try again after some time.
* If the ambulance request is not initiated, then troubleshoot and fix it.
* If there is an error cancelling ambulance, the error message will appear to user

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
1. The medical report should include details such as test type, date and any important notes.
1. The medical report should be available to be downloaded in commonly used formats (e.g. PDF).
1. I should be notified when my reports become available.
1. Lastly, my medical information should be kept confidential and secured.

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
1. I should be able to access HMS admission section and provide necessary information.
1. I should receive confirmation of admission and allocated bed with assigned room.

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
1. Access Bed Occupancy Status: As a user, I want to access the hospital management system to view the current bed occupancy status beds along with their types (e.g., general, private, intensive care).
1. Real-time Bed Availability Updates: The system should provide real-time updates on bed availability to avoid double allocations.
1. Update Patient's Record: After allocation, the system should update the patient's record with the assigned bed details.
1. Trigger Notifications: The bed allocation process should trigger notifications to relevant hospital staff, including nurses and administrative personnel.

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
1. Verify Prescription Details: The system should allow patient to review and verify the details of the prescribed medicines.
1. Add Medicines to Cart: Patient should be able to add the prescribed medicines to a virtual cart within the patient portal for easy purchase.
1. View Total Cost: The system should calculate and display the total cost of the selected medicines in the cart, including any applicable taxes or fees.
1. Provide Secure Payment Options: The system should offer secure payment options, such as credit/debit cards or other approved methods, for the purchase of prescribed medicines.
1. Track Order Status: After completing the purchase, the system should provide real-time updates on the status of the order.
1. Access Digital Receipt: The system should generate and make available a digital receipt for the purchased medicines, accessible to the patient through the patient portal for reference or reimbursement purposes.

**Success:**
* After confirming the purchase, patient should receive a success message indicating that the purchase order has been successfully submitted.
* The system should update the inventory to reflect the purchased medicines and their quantities.

**Failure:**
* If selected medicine is out of stock, the system should notify the user and provide alternatives or suggest a backorder option.
* In case of any failure scenario like failure in payment, the system should provide a clear error message indicating the nature of the problem and appropriate steps for resolution.
* A log of the failure should be generated for system administrators to review and address the issue promptly


### 3.1.9: Create bill and discharge patient
***
**As a** Billing and Discharge Coordinator in the hospital, **I want** to efficiently create a detailed bill for a patient’s medical services and initiate the discharge process, **So that** the patient can receive a transparent summary of charges and complete the hospital stay seamlessly.

**Acceptance Criteria:**

1. The user should easily access the patient’s record from the hospital management system.
1. The system should automatically calculate total charges, considering treatment details and additional services.
1. The system should provide the user with the option to apply discounts or waivers, ensuring flexibility in billing.
1. The system should notify the financial department promptly for seamless processing.
1. The user should initiate the discharge process for the patient once the bill is settled.
1. The system should generate a discharge summary for the patient, including treatment details, medications, and follow-up instructions.

**Success:**
* Upon successful bill generation, a confirmation message should be provided
* The patient should receive a copy of the bill for review and payment.
* The patient’s status should be updated to "Ready for Discharge."
* After discharge confirmation, the patient’s record should be updated to "Discharged," and the room should be marked as available.
* Upon successful discharge, a confirmation message should affirm that the patient has been successfully discharged.
* The system should prompt me to provide any additional feedback or notes related to the discharge process.

**Failure:**

* In case of errors in the treatment details, the system should provide a notification, allowing correction before bill generation.
* If the bill is not settled, the system should prevent the discharge process and notify me to ensure payment completion.

### 3.1.10: Pay bill
***
**As a** Patient, **I want** to conveniently and securely pay the hospital bill for medical services received, **So that** the financial transaction is smooth, and I can complete the payment process efficiently.

**Acceptance Criteria:**
1. The user should have access to the hospital’s billing portal to view the detailed bill for the medical services received.
1. The system should display a clear breakdown of charges, including medical procedures, medications, and any additional services.
1. The user can choose from various payment methods such as credit card, debit card, phone pay or other accepted modes of payment.
1. The system should provide a secure and user-friendly interface for entering payment details.
1. The payment status should be updated in the hospital management system.

**Success:**
* Upon successful payment, a confirmation message should be displayed, providing details of the completed transaction.
* The payment status should be updated in the hospital management system, reflecting the successful transaction.
* The system should update the patient’s record, marking the bill as paid.
* A payment confirmation receipt should be generated and made available for download or print.

Failure:
* If there are issues with the payment transaction, the system should display an error message with guidance on resolving the issue.
* In case of multiple failed attempts, the system should prompt the user to contact support for assistance.
## 3.2	Non Functional Requirements
***
1. **Performance Requirements:**
* **Response Time:** System should respond within 2 seconds.
* **Throughput:** Handle 100 concurrent user sessions efficiently.
* **Scalability:** Scale horizontally for a 20 percent increase in users in two years.
* **Availability:** Maintain 99.5 percent up time, allowing for scheduled maintenance.
* **Reliability:** Experience no more than one critical failure per month; recover within 30 minutes.
1. **Security Requirements:**
* **Access Control:** Role-based access to patient information.
* **Authentication and Authorization:** Secure user authentication; role-based authorization.
* **Data Encryption:** Encrypt data transmission and stored data using industry standards.
1. **Safety Requirements:**
* **Patient Safety:** Provide accurate and up-to-date patient records.
* **Error Handling:** Implement robust mechanisms to prevent data corruption.
* **Backup and Recovery:** Regularly backup the database; establish a disaster recovery plan.
1. **Quality Requirements:**
* **Usability:** Intuitive and user-friendly interface; minimal training required.
* **Compliance:** Comply with healthcare data protection regulations (e.g., HIPAA).
* **Performance Monitoring:** Implement continuous performance monitoring tools.
* **Software Maintenance:** Regular updates for bug fixes, security, and stability.

## Appendices
### Glossary:
* HIPAA: Healthcare data protection regulations
* CSS: Cascading Style Sheets. CSS is a computer language for laying out and structuring web pages (HTML or XML).
* JS: JavaScript is a lightweight interpreted (or just-in-time compiled) programming language with first- class functions
