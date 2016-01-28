##Withdraw Cash

##Actor

*Customer

##Precondition

##Post-condition

##Main Success Scenario

1. Customer presents card

2. System requests PIN

3. Customer enters PIN

4. System authenticates and presents menu

5. Customer selects withdraw option

6. System amount to withdraw

7. Customer enters amount

8. System checks balance, debits account and dispenses cash and receipt

##Extensions

4a. Customer entered incorrect PIN:

1. System indicates incorrect entry and requests PIN
2. Resume at step 3

8a. Customer has insufficient funds in account:

1. System indicates insufficient funds
2. Resume at step 6

2-8a. System idle for predetermined timeout period:

1. System requests if customer needs more time
2. Customer requests additional time


      a. System idle for timeout period:
        1. System ends session


3. System resumes at previous screen