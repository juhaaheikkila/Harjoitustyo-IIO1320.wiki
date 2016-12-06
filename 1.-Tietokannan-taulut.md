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
* row[s]
* status[es]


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

**JE document status:**
* id
* status
* username
* date
* message

**JE VAT codes**
* id
* status
* code
* description
* percentage
* inputoutput


**companies/company:**
* id
* status
* code
* name
* address
* homecurrency
* approver[s]
* department[s]

**users/user**
* id
* status
* username
* firstname
* lastname
* department
* email
* role[s]

TODO!!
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
