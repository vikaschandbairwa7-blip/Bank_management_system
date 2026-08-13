# Problem Statement — Bank Account Management System

Our branch currently manages customer accounts using paper ledgers and a
spreadsheet, and it is slowing us down and causing mistakes. Tellers spend too
long searching for a customer's passbook, balances get updated late, and
customers only find out about a transaction when they check their passbook in
person. We want a simple system that lets our tellers open accounts, take
deposits and withdrawals, and print statements on the spot, without any of
that manual bookkeeping.

We offer three kinds of accounts — Savings, Current, and Fixed Deposit — and
each behaves a little differently. A Savings account must always keep at
least ₹1,000 in it, or the withdrawal should be refused. A Current account is
for our business customers, so it is allowed to dip into a small overdraft
instead of being blocked outright. A Fixed Deposit is money the customer has
locked away for a set number of months; it should not accept extra deposits
once opened, and it should not release any money until the term is over,
unless the teller specifically overrides it for an early withdrawal.

Every account needs a running list of its transactions — what happened, how
much, and when — so a teller can print a statement whenever a customer asks
for one, and so we always know how a balance was arrived at. Customers should
never be able to walk in and simply tell us to "set" their balance to some
number; the balance may only ever move because of an actual deposit,
withdrawal, or interest payment that we can point to in the transaction list.

Once a month, interest should be calculated automatically for every Savings
account and Fixed Deposit that qualifies, without a teller having to do it by
hand for each customer. And whenever money moves in or out of an account —
whether a teller did it or the system posted interest — the customer should
get an alert about it, the same way they would get an SMS or email from any
bank today. We are not building online banking yet, so there is no login and
no OTP for customers; all of this happens at the counter, with a teller
acting on the customer's behalf.

For this first version, we do not need loans, joint accounts, or cheque
processing — just clean, reliable account management for these three account
types, one teller counter at a time.
