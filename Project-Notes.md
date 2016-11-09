Nov 06, 2016

# Application 

## Index 

- Request Loan
- [$5] [Request Loan]

## My Account Page

* Name
* Other Personal Info
* Credit Score
* Credit History (the amount of credit you have been granted)

## Loan

### Next Action 

- No Payments

- Next Payment: $2 23:59PM EST 1/1/2017

- Overdue Payment: $2


### History

* Loan Disbursed or Rejected
* Show Total Amount Owed
* Show next payment amount and when it is due

## Ledger - CSV


```
1234124321341,UID1,UID2,4
```

* Loan Disbursed or Rejected
* Show Total Amount Owed
* Show next payment amount and when it is due

* Just records each payment transaction
* Need date, amount paid and from/to whom paid
* For model of all needed, see: https://github.com/HumanDynamics/RevolvingLoanHack/issues/13
* We Need to have some interest and cost of PayPal to derive the spread (can be punted on) (just needs the business rules )

# Life Cycle 

## For Users A, B, C and D

A: 2 entries (disbursal and one payback to paydown)
B & C: 3 entries (disbursal and two paybacks to paydown)
D: 1 entry (only disbursal) and no payback or paydown at all.

### On Day Zero/Monday:

* User A Application for $4 Loan
* Button goes to Paypal
* There is a Synthetic user info created, including a Credit Score of 50 (ie: above 20, assuming we loan to 80%)
* Account is created on Automated Loan Fund for User A and populated with the synthetically created info. (We think we may Pull the Name from PayPal)
* Then $4 is paid from Dev accoount to User A.
* An single entry is made to "The Ledger" indicated payment of $4 to User A for loan.

### On Day One/Tue:

* For User A: They see on first day they owe $4 and $2 is due by 11:59pm Tue and overdue on Midnight of 2.

### On Day Two/Wed:

* For User A: They don't pay first payment.  They see on second day they owe $4 total and $2 is overdue as of 12:00am that day (day two) and $2 is due by Midnight of day three.


### On Day Three/Thur:

* For User A: They don't pay first OR second payment.  They see on third day they owe $4 total and $4 is overdue as of 12:00am that day (day three) and 
* Also show Legal Notice of default at end of Day Three.
* For User A: They pay the full amount due ($4). 
* On Loan Page, Create data in second "table" for "history", populate with a "discharge of debt" for the loan repaid. 
* The "History" section of "Loan Page" shows each payment amount and date for each user.


### On Day Four/Fri:

* For User D: They didn't pay at all. 
* User D sees "Loan Default" on Friday in the "history" table section on "Loan Page"


### On Day Five:

* The Automated Loan Fund Entity Dissolved


