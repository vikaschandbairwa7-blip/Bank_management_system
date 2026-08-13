# Use Case Specifications

## UC1 — Open Account

**Primary Actor:** Teller

**Stakeholders and Interests**
- **Customer:** wants an account opened correctly, with the right type and an accurate opening balance.
- **Teller:** wants a quick, error-free way to register a new account.
- **Branch Manager:** wants every new account to be logged with a unique account number for audit purposes.
- **Bank:** wants accurate records and correct enforcement of account-type rules (e.g. minimum opening balance).

**Preconditions**
- The teller is at an active counter session.
- The customer has provided identifying details and an opening deposit amount.

**Postconditions (success guarantee)**
- A new account exists with a unique account number, the chosen account type, and an initial balance equal to the opening deposit.
- An "Initial deposit" transaction is recorded against the account.
- The customer has been notified that the account is open.

**Trigger:** The customer asks to open a new account at the counter.

**Main Flow**
1. Customer tells the Teller they want to open an account and states the account type (Savings, Current, or Fixed).
2. Teller enters the customer's name and the opening deposit amount.
3. System validates that the opening amount is not negative.
4. System generates a new unique account number.
5. System creates the account record with the opening balance and logs it as the first ("Initial deposit") transaction.
6. System sends a welcome notification to the customer (**includes** *Send Notification*).
7. Teller prints the new account details for the customer.

**Alternate Flows**
- **A1 — Opening amount is negative:**
  At step 3, if the amount is negative, the system rejects the request and shows an error. Teller asks the customer for a corrected amount and the flow resumes at step 2.
- **A2 — Fixed Deposit account requested:**
  At step 1, if the customer selects a Fixed Deposit, the Teller additionally collects the tenure in months before continuing at step 2; this tenure is stored on the account and used later to determine when it is allowed to mature.
- **A3 — Opening amount below Savings minimum:**
  At step 3, if the account type is Savings and the amount is below the ₹1,000 minimum balance, the system rejects the request and asks the Teller to collect a higher opening amount.

---

## UC2 — Withdraw Funds

**Primary Actor:** Customer (in person, via Teller)

**Stakeholders and Interests**
- **Customer:** wants to withdraw money quickly and be told clearly if it is not allowed.
- **Teller:** wants the system to enforce account rules automatically, without manual balance checks.
- **Branch Manager:** wants overdrafts and premature Fixed Deposit withdrawals to require explicit approval.
- **Bank:** wants to avoid a Savings account going below its minimum balance and Fixed Deposits being broken early without authorization.

**Preconditions**
- The account exists and is open (not already closed).
- The customer has stated a withdrawal amount greater than zero.

**Postconditions (success guarantee)**
- The account balance is reduced by the withdrawal amount.
- A debit ("DR") transaction is recorded with the description, amount, and timestamp.
- The customer has been notified of the successful withdrawal and new balance.

**Trigger:** The customer requests a cash withdrawal at the counter.

**Main Flow**
1. Teller looks up the customer's account.
2. Customer states the amount to withdraw.
3. System checks that the amount is positive and that the withdrawal is allowed under this account type's rules.
4. System deducts the amount from the balance and logs a debit transaction.
5. System sends a notification confirming the withdrawal and new balance (**includes** *Send Notification*).
6. Teller hands over the cash and a receipt.

**Alternate Flows**
- **A1 — Savings account would drop below minimum balance:**
  At step 3, if the account is a Savings account and the balance after withdrawal would fall below ₹1,000, the system rejects the withdrawal and the Teller informs the customer of the shortfall.
- **A2 — Current account exceeds overdraft limit:**
  At step 3, if the account is a Current account and the withdrawal would exceed the approved overdraft limit, the system rejects the request **unless** the Branch Manager authorizes an overdraft extension (**extends** *Approve Overdraft*, guard: `account.type == CurrentAccount AND amount > available balance`); if approved, the flow resumes at step 4.
- **A3 — Fixed Deposit not yet matured:**
  At step 3, if the account is a Fixed Deposit and its tenure has not elapsed, the system blocks the withdrawal **unless** the Branch Manager grants a premature-withdrawal override (**extends** *Approve Premature FD Withdrawal*, guard: `account.type == FixedAccount AND account.matured == false`); if approved, the flow resumes at step 4.

---

## UC3 — Post Monthly Interest

**Primary Actor:** Interest Posting Job (scheduled, time-triggered)

**Stakeholders and Interests**
- **Customer:** wants correctly and promptly credited interest.
- **Bank:** wants interest applied consistently across all qualifying accounts without manual teller effort.
- **Branch Manager:** wants a record of every interest transaction for reconciliation.

**Preconditions**
- It is the scheduled monthly run time (e.g. the 1st of the month, 00:00).
- At least one Savings account or matured Fixed Deposit exists in the system.

**Postconditions (success guarantee)**
- Every qualifying account has an interest amount calculated and credited to its balance.
- A credit ("CR") transaction labeled "Interest credited" is logged for each account that received interest.
- Each affected customer has been notified of the interest payment.

**Trigger:** The system clock reaches the scheduled monthly interest-posting time.

**Main Flow**
1. Interest Posting Job retrieves the list of all open accounts.
2. For each account, system checks whether the account type earns interest (Savings or matured Fixed Deposit).
3. System calculates the interest amount using the account type's interest rate and current balance.
4. System credits the interest to the account balance and logs an "Interest credited" transaction.
5. System sends a notification to the customer with the interest amount and new balance (**includes** *Send Notification*).
6. System repeats steps 2–5 for every account, then logs a summary of how many accounts were processed.

**Alternate Flows**
- **A1 — Account type does not earn interest:**
  At step 2, if the account is a Current account, or a Fixed Deposit that has not yet matured, the system skips it and moves to the next account.
- **A2 — Notification service unavailable:**
  At step 5, if the notification cannot be delivered, the system still keeps the interest credit and the transaction log entry, but flags the notification as failed for a retry on the next run.
