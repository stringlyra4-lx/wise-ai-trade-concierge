<img src="assets/wing.svg" width="40" alt="">　**LI XIANG · 李翔**　 /　 [中文版](README.zh-CN.md)

# WISE AI Trade Concierge

A buyer wants 60 days to pay instead of 30. The seller already has an overdue order. **Should the assistant recommend a payment term or ask the seller to check that order first?**

I built a working prototype for small businesses trading across borders. It uses a live AI model with simulated funds and orders. This is an independent product study, unaffiliated with Wise.

[Try the bilingual demo](https://www.lishone.xyz/mvp/)　·　[Walkthrough in Chinese](https://www.lishone.xyz/wise.html)　·　[Research in Chinese](https://www.lishone.xyz/why-wise.html)　·　[Profile](https://github.com/stringlyra4-lx)

## Try it with 12 orders

<img align="right" width="185" src="assets/demo.webp" alt="Demo account before loading the sample orders, showing SGD 3,000 available">

1. Open **AI Trade Concierge** and confirm the import of **12 sample orders**. The screenshot shows the starting balance. Existing trades stay in the workspace. Loading the samples twice will skip duplicates.
2. Allow access to order data and ask, “Which orders are overdue?” Of the **six sample orders awaiting settlement, one is overdue**. Check the date and status against the order details.
3. Start a new order, enter the amount, goods and risk details, and request a payment term assessment. Check how the existing overdue order affects the result.

<br clear="right">

## What I designed

Starting from an existing trade prototype, I defined three tasks, designed the consent and confirmation flows, and used AI coding tools to iterate on the interface, backend and acceptance tests. I separated the calculations from the model’s explanation so users can check the figures before acting.

| Task | What the application checks | How the assistant helps |
| --- | --- | --- |
| Look up an exchange rate | Currency coverage, date and freshness of ECB reference data | Explains what the rate represents and links to the source |
| Review open orders | Status, funds on hold and due dates in the authorized workspace | Highlights orders that need attention and points to their details |
| Compare payment terms | Evaluates 30, 60 and 90 days. Withholds a recommendation if risk is high or key information is missing | Explains what prevented a recommendation and what the user can check next |

**A balance calculation worth testing.** An account has SGD 2,500 available and SGD 500 already reserved. Subtracting the reserve again would understate the available funds. The test keeps those figures separate. A new SGD 500 order leaves a minimum balance of SGD 2,000 in the example scenario.

**Who makes the decision?** The user controls access and can revoke it. The model receives a summary that excludes company identifiers and document contents. The server rechecks the latest balance and draft before applying a term. A chat message alone cannot release funds.

## Verification

All **seven local assistant test groups passed**. Three checks illustrate how the prototype handles common failure modes.

| Scenario | Observed behavior |
| --- | --- |
| Load the sample set twice | Only one set is added. Existing orders and consent settings are preserved. |
| Model service fails | The failure is visible and the calculated report remains available. |
| An overdue order is present | The assessment flags the overdue order and leaves the recommendation empty. |

For the next study, I would ask small business operators to find the same overdue order using the order list and the AI report. I would measure completion time, count how often they cross-check the details and ask them to explain why the recommendation was withheld. The impact on real users is still an open question.

**Prototype stack**　React · TypeScript · Node.js · Cloudflare Workers AI

This repository shares the case study, a demo screenshot and test results. The implementation, deployment configuration and workspace data stay in the original project.
