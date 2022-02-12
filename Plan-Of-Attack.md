#

## Problem Statement

Applicants fill out an "Application for Aid" via an Airtable form that creates a record in the Airtable database with the applicant's info. We need for an applicant to securely view and update their info, as well as check the status of their application's progress.

## Proposed Solution

An applicant creates an account on a webapp that verifies their connection with a record and establishes authentication credentials for future access as users. Users of the webapp will be able to view and edit select portions of their Airtable records and check the status of their application. Non-user-applicants will be able (after verification) to view select portions of their record and check the progress of their application.

### Assumptions about Applicants

Applicants or their caretaker are assumed to have the means to access the internet and navigate to the "Application for Aid" and "Webapp"

### Assumptions about Users

Users are assumed to have mobile phone or email address and have the means to access the internet and navigate to the "Application for Aid"

## Acceptance Criteria

- An applicant can verify their connection to a record in the Airtable with an email or mobile phone number
- After verification an applicant can:
  - View select portions of their associated record
  - View the status of their application
- An applicant can become a user by creating an account
- After authentication a user can:
  - View select portions of their associated record
  - Edit select portions of their associated record
  - View the status of their application

## Terms and Definitions

- Application for aid
- Application status
- Applicant
- Airtable
- Record
- Record association
- Verification
- User
- Authentication
- Webapp 
- Account