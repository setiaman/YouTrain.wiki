# Data Requirement

## Course
| Field Lable    | Field Purpose| Type         |
| :------------- | :----------- | :----------: |
|  Course Code | Unique code of course   | Text(20)    |
| Course Title | Course Title | Text(150)|

## Class
| Field Lable    | Field Purpose| Type         |
| :------------- | :----------- | :----------: |
|  Class Number| Record name   | CLA9999   |
|  Course | Course master detail relationship   | ID    |
| Course Code | Course Code| Formula |
| Start Date | Starting of course | Formula |
| End Date | Ending of Course| Formula |

## Enrolment
| Field Lable    | Field Purpose| Type         |
| :------------- | :----------- | :----------: |
|  Enrolment Number | EnrolmentNumber   | ENR999   |
| Participant Name | Participant Name| Formula |
| Mobile Number | Mobile Number | Phone|
| Email | Email | Email|
| Class | Class master detail relationhip | ID |
