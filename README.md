# CreditFlow · Payment simulator

[**Open the interactive demo**](https://kizh0008.github.io/creditflow/)

Explore authorization holds, credit limits, refunds, and cashback using two virtual cards and 107 sample purchases. No sign-in is required. Use synthetic information only.

## Try a partial refund

1. Choose **New payment → Purchase** and set processing to **Authorize only (hold)**.
2. Submit the $37.50 payment. Capture it to post the charge and earn $1.13 at the 3% dining rate.
3. Refund $12.50. The receipt now shows a net charge of $25.00 and $0.75 cashback.
4. Open **Activity log** to see how the hold, posted balance and rewards reconcile. Use the avatar menu to reset the demo.

## Manage cards

Open **Cards** and choose **Remove card**. After confirmation, new payments on that card are blocked. Existing holds, refunds, history and cashback remain available. Choose **Restore** under **Removed cards** to put it back in the wallet.

## Engineering overview

The full project uses a React and TypeScript client, Node.js and Express REST APIs, MySQL transactions, and Docker. Automated tests cover concurrent retries, overspending, refund races, access boundaries and reconciliation.

This repository contains the compiled browser demo for GitHub Pages. Its simulated ledger stays in the current tab, with a sample exchange rate and a built-in support guide. The full project's authentication, database, live currency integration, and model services stay separate from this public demo.

No real card numbers or funds are used. Merchant names and marks identify sample transactions only. See [third-party notices](NOTICE.txt).
