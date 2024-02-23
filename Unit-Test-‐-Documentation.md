# Unit Testing Documentation for Hospital Management System

## 1. Introduction

This document outlines the unit testing procedures for the Hospital Management System project developed using Django framework. Unit testing ensures that each feature of the system works as expected, helping to maintain system integrity and reliability.

## 2. Testing Framework

The unit tests will be written using Django's built-in testing framework along with the Python `unittest` module.

## 3. Test Setup

### 3.1 Requirements:
- Python 3.x
- Django framework
- IDE (Integrated Development Environment) for development and testing

### 3.2 Installation:
- Install Python from [Python Official Website](https://www.python.org/downloads/)
- Install Django using pip: 
```bash
pip install django
```
- Set up the development environment and project structure.

## 4. Test Strategy

The unit tests will focus on testing each feature of the Hospital Management System individually to ensure that it functions correctly. Each feature will have its own set of test cases.

## 5. Test Cases

### 5.1 Book Ambulance

- Test booking an ambulance with valid data.
- Test booking an ambulance with invalid data.
- Test booking multiple ambulances simultaneously.

### 5.2 Make Appointment

- Test making an appointment with valid data.
- Test making an appointment with invalid data.
- Test rescheduling an appointment.
- Test cancelling an appointment.

### 5.3 Prescribe Patient

- Test prescribing medication to a patient.
- Test prescribing medication with invalid data.

### 5.4 Conduct Medical Test

- Test conducting a medical test for a patient.
- Test conducting a medical test with invalid data.

### 5.5 Collect Report

- Test collecting medical reports for a patient.
- Test collecting medical reports with invalid data.

### 5.6 Get Admitted

- Test admitting a patient.
- Test admitting a patient with invalid data.

### 5.7 Allocate Bed

- Test allocating a bed to an admitted patient.
- Test bed allocation when all beds are occupied.

### 5.8 Buy Medicine

- Test purchasing medicine for a patient.
- Test purchasing medicine with invalid data.

### 5.9 Create Bill and Discharge Patient

- Test creating a bill for a patient.
- Test creating a bill with invalid data.
- Test discharging a patient after bill settlement.
- Test discharging a patient with outstanding bills.

### 5.10 Pay Bill

- Test paying a bill for a patient.
- Test paying a bill with invalid data.

## 6. Running Tests

To run the unit tests, execute the following command in the terminal:

```bash
python manage.py test
```

This command will automatically discover and run all tests within the project.

## 7. Conclusion

Unit testing is vital for ensuring the reliability and correctness of the Hospital Management System's features. Thoroughly testing each feature in isolation helps identify and rectify issues early in the development process, leading to a robust and stable application.
