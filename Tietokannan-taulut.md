Data structure:

**Journal entry document:**
* id
* status
* period
* documenttype
* documentnumber
* date
* companycode
* companyname
* author
* department
* headertext
* homecurrency
* currency
* currencyrate
* information
* totaldebet
* totalcredit
* totaltax
* rows / row


**JE document row:**
* id
* company
* account
* debetcredit
* project
* dim1
* element
* total
* country
* vatcode
* reference


**tax codes**
* taxcode
* amount
* type
* description


**companies/company:**
* id
* code
* name
* address
* homecurrency
* approvers/approver
* approvers/approver
* departments/department
* departments/department

**users/user**
* id
* username
* firstname
* lastname
* department
* email
* roles/role
* roles/role


**indexes**
* companyid
* departmentid
* documenttype
* startnumber


**runningindexes**
* companyid
* departmentid
* documenttype
* year
* runningnumber


**parameters**
* reminderinterval
* remindermessagebody
* remindermessagetitle
* accounts
* automaticnumbering
