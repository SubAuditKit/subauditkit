# SubAuditKit

Find the recurring charges hiding in a bank statement, without linking your bank.

SubAuditKit reads a transaction file you already have. You choose the file, it is read in your browser, and it is never sent to a server. What comes back is a list of possible recurring payments, each with the evidence behind it: the dates it charged, the amounts, and the merchant string that matched. You confirm each one against your own billing provider.

**Live at [subauditkit.com](https://subauditkit.com)**

## What it refuses to do

- It does not connect to your bank, and it has no bank integrations to connect.
- It does not upload your statement anywhere. The file is read on your own machine.
- It does not ask for an account, an e-mail address or a card to run a check.
- It does not keep your transactions after you close the page.

## What is in it

- **Subscription Check**: reads a transaction file and names the recurring charges it can see evidence for.
- **Who's billing me?**: identifies the merchant behind an unfamiliar charge.
- **Cancellation follow-up** and **free trial reminder**: the parts people forget after they decide to cancel.
- **Bill negotiation kit** and a plain-language guide to your rights.
- **Effective hourly rate**: what a subscription costs you in hours of your own work.
- **Subscription directory** and official regulatory updates.

Editions for the US, UK, Canada, Australia, New Zealand and Ireland, in local currency.

## Why it exists

Most budgeting apps ask for exactly the access this tool refuses to ask for. A statement is the one record of spending a subscription cannot hide from, so it is the only thing the tool needs.

## About this repository

This repository is the project's public page, not its source code. It exists so that the tool has somewhere to live outside its own domain: what it does, what it refuses to do, and where to find it. The site's code is not open source.

Issues are open if you want to report something the tool gets wrong about a statement, or a merchant it fails to recognise. Please do not paste real transaction data into an issue.

## Elsewhere

- Site: [subauditkit.com](https://subauditkit.com)
- Operator: Zenvirox Media LLC
