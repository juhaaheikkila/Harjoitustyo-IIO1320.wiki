Data structure:

**Journal entry document:**
* period
* type
* number
* date
* companyid
* Author
* departmentid
* headertext
* currency
* currencyRate
* furtherinformation
* totaldebet
* totalcredit
* totaltax


**JE document row:**
* rownumber
* account
* debet/credit
* description
* amount
* taxcode
* taxamount


** Tax Codes **
* taxcode
* amount
* type
* description


**companies/company:**
* id
* name
* address
* departments/department
* departments/department
* approvers/approver
* approvers/approver
* homecurrency


**users/user**
* id
* name
* email
* roles/role
* roles/role


**Indexes**
* companyid
* departmentid
* documenttype
* startnumber


**RunningIndexes**
* companyid
* departmentid
* documenttype
* year
* runningnumber


**Parameters**
* reminderinterval
* remindermessagebody
* remindermessagetitle
* accounts
* automaticnumbering
