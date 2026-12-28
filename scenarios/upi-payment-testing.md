# How Would You Test a UPI Payment?

A common QA interview question: *"How would you test a UPI payment?"*
Most answers stop at "enter amount, enter PIN, check success." Below is a structured set of test cases that goes beyond the happy path.

> Tip for interviews: group your answer by category (functional, negative, pending/refund, API, security, compatibility). It shows the interviewer how you think, not just what you remember.

---

## 1. Functional

| # | Test case | Expected result |
|---|-----------|-----------------|
| 1 | Pay using a UPI ID | Payment succeeds; success screen shows amount, receiver and transaction ID |
| 2 | Pay by scanning a QR code | Receiver details auto-filled from QR; payment succeeds |
| 3 | Pay using a phone number | Correct receiver name fetched before paying |
| 4 | Enter correct UPI PIN | Payment processed |
| 5 | Enter wrong UPI PIN | Clear error; no debit |
| 6 | Enter wrong PIN 3 times | PIN blocked as per bank rules; user told how to reset |
| 7 | Add a note / remark | Note visible in sender and receiver history |
| 8 | Pay from a different linked bank account | Debit from the selected account only |

## 2. Amount validation (BVA / equivalence partitioning)

| # | Input | Expected result |
|---|-------|-----------------|
| 1 | ₹0 | Pay button disabled or validation error |
| 2 | ₹1 (minimum) | Payment allowed |
| 3 | Maximum per-transaction limit | Payment allowed |
| 4 | Limit + ₹1 | Clear limit error; no debit |
| 5 | Decimal amount (₹10.50) | Accepted with 2 decimals; more than 2 decimals rejected |
| 6 | Negative, letters, special characters | Not accepted in the field |
| 7 | Daily transaction limit already reached | Error message; no debit |

## 3. Negative and edge cases

| # | Scenario | Expected result |
|---|----------|-----------------|
| 1 | Insufficient balance | Clear failure message; no debit |
| 2 | Network drops right after entering PIN | App shows pending/processing, not a false success or failure |
| 3 | App killed mid-transaction | On reopen, correct final status shown in history |
| 4 | User taps "Pay" twice quickly | Only one transaction created (no double debit) |
| 5 | Receiver's bank server is down | Failure or pending shown; money reversed if debited |
| 6 | Invalid or deactivated UPI ID | Receiver validation fails before PIN screen |
| 7 | Phone call / notification during payment | Flow resumes correctly |
| 8 | Device time changed manually | Transaction timestamps still come from the server |

## 4. Pending transactions and refunds

| # | Scenario | Expected result |
|---|----------|-----------------|
| 1 | Money debited, status "Pending" | Status shown clearly with expected resolution time |
| 2 | Pending transaction fails | Auto-reversal to sender within the bank's timeline |
| 3 | Pending transaction succeeds later | History and notification update to success |
| 4 | Raise a complaint/dispute on a transaction | Ticket created with transaction ID |

## 5. API and data validation

| # | Check | Expected result |
|---|-------|-----------------|
| 1 | Payment API status codes | Correct codes for success, validation error, auth failure, server error |
| 2 | Transaction ID | Unique for every transaction |
| 3 | DB record | Transaction stored with correct amount, status, sender, receiver, timestamp |
| 4 | Sender debit vs receiver credit | Amounts always match |
| 5 | Retry of the same request (idempotency) | Does not create a second transaction |
| 6 | Response time under normal load | Within the agreed limit |

## 6. Security

| # | Check | Expected result |
|---|-------|-----------------|
| 1 | UPI PIN display | PIN is masked and never shown |
| 2 | Logs | PIN and full account details never logged |
| 3 | Screenshots on PIN screen | Blocked |
| 4 | Session inactivity | User logged out / re-auth required after timeout |
| 5 | Tampering with amount in the request | Server rejects the modified request |

## 7. Notifications and history

| # | Check | Expected result |
|---|-------|-----------------|
| 1 | SMS / push notification after payment | Received with correct amount and status |
| 2 | Transaction history | Entry appears with correct status, sorted by time |
| 3 | Receiver side | Receiver gets credit notification |

## 8. Compatibility and usability

| # | Check | Expected result |
|---|-------|-----------------|
| 1 | Low-end Android device | Flow works without crashes or lag |
| 2 | iOS | Same behaviour as Android |
| 3 | Slow network (3G) | Proper loaders; no duplicate submissions |
| 4 | Dark mode, large font size | All text and buttons readable |
| 5 | Different screen sizes | Layout does not break |

---

## What could be automated?

- **UI (e.g. Playwright / Appium):** payment flow happy path, amount validation, error messages.
- **API (e.g. Postman):** status codes, transaction ID uniqueness, idempotency, debit = credit checks.
- **Keep manual / exploratory:** network drops, app killed mid-payment, real-device compatibility.

---

Have a test case that's missing? Open an issue or a pull request.

Part of [QA Automation FAANG Interview Prep](../README.md).
