# Data Requirement

## Course
| Field Lable    | Field Purpose| Type         |
| :------------- | :----------- | :----------: |
|  Course Code | Unique code of course   | Text(20)    |
| Course Title | Course Title | Text(150)|

## Course
| Field Lable    | Field Purpose| Type         |
| :------------- | :----------- | :----------: |
|  Course Code | Unique code of course   | Text(20)    |
| Course Title | Course Title | Text(150)|

## Course Fee Calc
| Field Lable    | Field Purpose| Type         |
| :------------- | :----------- | :----------: |
|  Course | Master detail relationship   | Text(20)    |
| Component Name | Pick List Fee name | Pick List|
| Amount | price Amount | Pick List |
| Add or Minus | -/+ | Pick List |
| MinusType | Funding/Subsidy | Pick List |
| MinusCalc | Fixed Amount / Percentage /  | Pick List |
| MinusUnit | 0 for fixed amount | Number |
| MinusAmount | Amount | Number |

## Class
| Field Lable    | Field Purpose| Type         |
| :------------- | :----------- | :----------: |
|  Class Number| Record name   | CLA9999   |
|  Course | Course master detail relationship   | ID    |
| Course Code | Course Code| Formula |
| Start Date | Starting of course | Formula |
| End Date | Ending of Course| Formula |

## Sponsorship
| Field Lable    | Field Purpose| Type         |
| :------------- | :----------- | :----------: |
|  Sponsorship Number | Sponsorship Number   | SP9999   |
| Sponsorship Type | Global Sponsorship | PickList |
| Sponsor Company | Master Detail from Account | Phone|


## Enrolment
| Field Lable    | Field Purpose| Type         |
| :------------- | :----------- | :----------: |
|  Enrolment Number | EnrolmentNumber   | ENR999   |
| Participant Name | Participant Name| Formula |
| Mobile Number | Mobile Number | Phone|
| Email | Email | Email|
| Class | Class master detail relationship | ID |
