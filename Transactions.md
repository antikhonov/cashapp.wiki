# Overview
Transactions allow to change amount of money available on the accounts. Transaction is the key object of the application. Transactions can be on of the three types:
* 0: Income
* 1: Expense
* 2: Transfer

Transfer transactions use exchangeRate property to change account balance, because source and destination accounts may have different currency.

# Changing transactions
Changes to transactions also affects accounts used as source and destination. There are 2 methods to handle this: `commit()` and `rollback()`. The following properties cannot be modified for the committed transaction:
* sourceAccount
* destinationAccount
* exchangeRate

