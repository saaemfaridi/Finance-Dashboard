# Finance Dashboard

**Know where your money went, and where it's going.**

Money disappears in small amounts: a coffee, a cab, a subscription you forgot about. Finance Dashboard puts every payment in one place, sorts it for you, and shows what the rest of the month is likely to look like.

![Overview with total balance, a 30-day forecast and spending by category](images/overview.png)

> In active development and not available to the public yet. The name, design and features may change. The code is private, so this page is an overview.

## What it does for you

- **Sorts your spending by itself.** It picks a category for each payment, learns when you correct it, and asks when it isn't sure. Common Hindi names work too.
- **Tells you if your money will last.** See whether you'll make it to your next income, with your bills already counted.
- **Warns you early.** Budgets show how much is left and where the month is heading, before you go over.
- **Helps you save up.** Name what you want and when, and see how much to put aside each month to get there.
- **Catches what you'd miss.** Double charges, price rises, trials that turned into paid plans, and what your bank took in charges.
- **Shows where it quietly goes.** Small payments added up, what changed since last month and which place is behind it.
- **Remembers who still owes you.** Money you sent to people that hasn't come back, until you mark it settled.
- **Works without internet.** Add a payment anywhere. It's saved on your device and sent when you're back online.
- **Brings in your bank history.** Import a CSV statement, and payments you already added by hand are matched instead of counted twice.
- **Handles more than one currency.** Keep accounts in 24 currencies and see one total.

| Every payment, day by day | Budgets at a glance | Goals you save up for | Things worth checking |
|---|---|---|---|
| ![Transactions grouped by day](images/transactions.png) | ![Budgets with the amount left](images/budgets.png) | ![Savings goals with what is left to save](images/goals.png) | ![Will your money last, and charges to check](images/insights.png) |

*Screenshots use made-up data.*

## Your money stays your business

- You never enter your bank password or connect your bank account.
- Your transactions are never sent to an outside AI service. The analysis runs on the app's own server.
- Signing in takes your password and a code sent to your email.
- On a shared device, you can stop the app from keeping an offline copy.
- You can download your data or delete your account at any time.

## Predictions you can check

The app shows its working. Forecasts are tested against your own past and show how far off they usually are, and every alert says why it appeared. They're estimates to help you plan, not financial advice.

## Coming next

- An Android app
- An iPhone app
- A free plan, with a premium plan for people who want more

## Under the hood

Python and Flask, PostgreSQL or SQLite, scikit-learn for the predictions, and plain JavaScript that installs to the home screen like an app. Automatic tests run on both databases with every update.

## License

Copyright © 2025-2026 Saaem Faridi. All rights reserved. This is not open-source software, and neither the app nor this page may be copied or reused without written permission. See [LICENSE](LICENSE).
