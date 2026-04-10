# Automating Employee Data

## 📌 Project Overview

The *Automating Employee Data* project aims to streamline employee record management by eliminating manual data entry and repetitive administrative tasks. The system automates the process of capturing, updating, and validating employee information within a centralized platform.

## 🚀 Features

* Automated employee data import using Import Sets
* Centralized user record management
* Transform Maps for data mapping
* Automatic manager reference mapping
* Incident form enhancement using dot walking
* Priority override using Dictionary Override
* Improved data accuracy and consistency

## 🛠️ Technologies Used

* ServiceNow
* Import Sets
* Transform Maps
* Tables & Forms Configuration
* Dictionary Override

## 📂 Project Structure

* External Data File (Excel/CSV/XML)
* Staging Table
* Transform Map
* User Table (sys_user)
* Incident Table Configuration

## ⚙️ Implementation Steps

### 1. Data Preparation

Prepare an external file with:

* Name
* Email
* Department
* Manager
* Manager Email

### 2. Import Data

* Load data using Import Sets
* Create a staging table
* Verify imported records

### 3. Transform Data

* Create Transform Map
* Map fields to `sys_user` table
* Configure Manager reference mapping

### 4. Validate Records

* Execute transform
* Verify user records in system

### 5. Form Customization

* Use dot walking to display:

  * Department
  * Email
  * Manager details in Incident form

### 6. Dictionary Override

* Override default Priority in Incident table
* Ensure other task tables remain unaffected

### 7. Testing

* Assign incidents to users
* Validate:

  * Manager details display
  * Correct priority value

## 👥 Team Members

* GIRISAN.B (Team Lead)
* KAVIPRIYA P
* PAVITHRA.S
* SIVA ADITHYA.S
* NITHISHKUMAR S

## 📊 Project Stats

* Total Epics: 4
* Total Tasks: 8
* Subtasks: 0

## ✅ Outcomes

* Reduced manual work
* Improved accuracy
* Faster onboarding updates
* Better data consistency

## 📌 Conclusion

This project demonstrates how ServiceNow automation can significantly improve employee data management efficiency while ensuring reliable and consistent information handling.
