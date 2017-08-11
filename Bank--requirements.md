PaymentService:
method transferMoney(Account from, Account to, int howMuch)
Acceptance criteria
1. transfer Money from first to second account
2. should throw IllegalArgumentException when not enough money on account (less than -500)
2a. Exception should contain text: "I'm very sorry, but you don't have enough money..."

Next improvements:
1. I want to have different Currencies (on account and in transfer money method) transferMoney(Account,Account,Instrument)
2. Should throw IllegalArgumentException when incorrect currencies

Next Requiremnts:
1. Should Be possible to  transfer money in different currencies

