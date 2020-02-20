All relevant tables for the database.

### Budget Account
The account where the entire budget is based off of for an individual, or set of users.  

##### Budget Account Table Fields
- Id BIGINT
- Create_Date DATE
- Status INT

### User Account
An individual account that is associated with a budget account belonging to one particular user.

##### User Account Table Fields
- ID BIGINT
- First_Name VARCHAR
- Last_Name VARCHAR
- Email VARCHAR
- Date_Of_Birth VARCHAR
- Gender VARCHAR
- Create_Date DATE
- Status INT

### User Budget Association
The association of a user to a particular budget account. Allows for multiple users to connect to the same account and one user to connect to multiple budgets

##### User Budget Association Table Fields
- User_Id BIGINT (FK)
- Budget_Account_Id BIGINT (FK)
- Create_Date DATE
- Status INT

### Bank Account
A bank account associated with a budget account.

##### Bank Account Table Fields
- Id BIGINT
- Budget_Account_Id BIGINT (FK)
- Bank_Account_Type SMALLINT ''Just a hardcoded enum for now (chequing/savings)
- Current_Balance DECIMAL(10,2) ''whatever cash is best represented in
- Currency VARCHAR ''Potentially FK this
- Interest_Rate FLOAT/DECIMAL
- Bank_Account_Name VARCHAR
- Default_Payment_Option BOOL
- Original_Balance DECIMAL(10,2)
- Original_Balance_Date DATETIME
- Create_Date DATE
- Status INT

### Credit Card
A credit card associated with a budget account.

##### Credit Card Table Fields
- Id BIGINT
- Budget_Account_Id BIGINT (FK)
- Current_Balance DECIMAL(10,2) ''whatever cash is best represented in
- Currency VARCHAR 
- Interest_Rate FLOAT/DECIMAL
- Credit_Card_Name VARCHAR
- Default_Payment_Option BOOL
- Original_Balance DECIMAL(10,2)
- Original_Balance_Date DATETIME
- Create_Date DATE
- Status INT

### Budget Period
An individual period of time with a start and end date and a target budget to fit all variable-cost expenses within.

### Recurring Budget Period
A recurring period of time (i.e. 1 week, 2 weeks, 15 days, 1 month) with a target budget to fit all variable-cost expenses within during the period.

### Cash Inflow
An instance of cash coming into the account where the budget is established on.

### Recurring Cash Inflow
A recurring instance of cash coming into the account where the budget is established on.  
I.e. Paycheque, pension collection, etc.

### Expense Type
A type of expense to be generalized and defined by a word or two.  
I.e. Groceries, gas, utility bill

### Expense Payment
An instance of a particular expense being paid. This can be a recurring fixed expense payment or variable one-time payment.  
I.e. Grocery purchase, February rent payment, alcohol purchase

### Recurring Expense Payment
A recurring instance of cash coming out of the account where the budget is established on.
I.e. Monthly rent, insurance bill, phone bill

### Savings Contribution
A contribution to the savings account from the account where the budget is established on.
I.e. $250 transfer to savings

### Recurring Savings Contribution
An automatic contribution to savings for a defined period of time.
I.e. $100 transferred from chequing to savings every paycheque