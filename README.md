<img src="images/icon.png" width="80" alt="Pennymoth logo">

# [Pennymoth](https://pennymoth.fiardia.com)

by [Fiardia](https://fiardia.com)

**Know where your money went, and where it's going.**

Money disappears in small amounts: a coffee, a cab, a subscription you forgot about. Pennymoth puts your payments in one place, sorts them for you, and shows what the rest of the month is likely to look like.

![Overview with total balance, a 30-day forecast and spending by category](images/overview.png)

> Pennymoth isn't open to the public yet. The code is private, so this page is an overview.

## What it does for you

- **Sorts your spending for you.** Every payment gets a category. Correct one, and Pennymoth remembers. Common Hindi shop names work too.
- **Tells you if your money will last.** See if you'll make it to your next income, with the bills still to come already counted.
- **Warns you before you overspend.** Each budget shows what's left, and how the month is likely to end.
- **Helps you save up.** Say what you want and when you need it, and see how much to put aside each month.
- **Spots charges you'd miss.** Double charges, price rises, free trials that became paid, and fees your bank took.
- **Adds up the small things.** See what all those small payments cost together, and what you're spending more on than usual.
- **Remembers who owes you.** Money you sent to someone stays on your list until it comes back or you mark it settled.
- **Works without internet.** Add a payment anywhere. It's saved on your device and added to your account when you're back online.
- **Reads your bank statement.** Import the CSV file from your bank. Payments you already added yourself aren't counted twice.
- **Finds any payment.** Search by name, or filter by month, category and account.
- **Works in 24 currencies.** Keep accounts in several of them and see one total.
- **Fits your phone and your computer.** Install it straight from your browser, in dark or light.

| Every payment, day by day | Budgets at a glance | Goals you save up for | Things worth checking |
|---|---|---|---|
| ![Transactions grouped by day](images/transactions.png) | ![Budgets with the amount left](images/budgets.png) | ![Savings goals with what is left to save](images/goals.png) | ![Will your money last, and charges to check](images/insights.png) |

*Screenshots use made-up data.*

## Your money stays your business

- You never enter your bank password or connect your bank account.
- Your transactions are never sent to an outside AI service. The analysis runs on the app's own server.
- Signing in takes your password and a code sent to your email.
- On a shared device, you can stop the app from keeping an offline copy.
- There are no ads and no tracking, and your data is never sold.
- You can download your data or delete your account at any time.

## Predictions you can check

The app shows its working. Forecasts are tested against your own past and show how far off they usually are, and every alert says why it appeared. They're estimates to help you plan, not financial advice.

## Coming next

- Android and iPhone apps, which are built and being tested
- A free plan that tells you if your money will last, and a Premium plan with the rest of Insights

## Under the hood

- **Server:** Python with Flask, and PostgreSQL or SQLite for the data
- **Predictions:** scikit-learn, running on the app's own server
- **Screens:** plain JavaScript, shared by the website and the Android and iPhone apps
- **Testing:** automatic tests with every update, on both databases

## Contact

Pennymoth is made by [Fiardia](https://fiardia.com). For questions, write to [support@fiardia.com](mailto:support@fiardia.com).

## License

Copyright © 2025-2027 Saaem Faridi. All rights reserved. This is not open-source software, and neither the app nor this page may be copied or reused without written permission. See [LICENSE](LICENSE).
