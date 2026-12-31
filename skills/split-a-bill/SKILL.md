---
name: split-a-bill
description: Split a shared bill with Tabster by who had what, including tax and tip. Use when the user shares a restaurant check, bar tab, delivery order, grocery receipt, rent, tickets or trip expense that other people owe part of, or asks things like "split this", "who owes what", "what do I owe Lee", "how do I get my friends to pay me back" or "did Ana pay". Works from a photo, typed items, or just a total and a number of people. Not for expense reports, budgets, or purchases that are only the user's own.
---

# Split a bill

Tabster turns a bill into an interactive receipt in the chat, plus a link where friends tap what they had and pay back whoever paid. It uses the Tabster connector that comes with this plugin.

If the Tabster tools aren't available, tell the user to connect Tabster (in the plugin's Connectors tab, or with `/mcp` in Claude Code) and sign in. Offer to do the math in the chat meanwhile.

## Make the receipt

1. Read the bill.
   - **Photo:** attach it as `receipt_image` if you can. Otherwise read it yourself and pass every line in `parsed_receipt`, with names and prices as printed.
   - **Described in words:** pass the items with their prices, and who had each if the user said so.
   - **Only a total:** pass the total, with `split_between` for the number of people, the user included.
2. If the user said how many people but not who, ask for the names once and say they can skip it. Ask nothing else first. The receipt itself asks who paid and about a tip.
3. Call `split_receipt`. Pass `friends`, `paid_by`, `your_name` and the payment username only when the user has given them.

Getting the numbers right:

- An item's `price` is the total for its line. Four hot dogs at $12 each is `quantity` 4 and `price` 48.
- Fold add-ons and options ("extra cheese +$2") into the item they belong to.
- Tax, tip, service charges and delivery fees are not items. Put them in `tax` and `surcharges`.
- Pass `currency` when the bill is not in US dollars.
- If a price can't be read, ask about that line instead of guessing.
- Set `split_evenly` only when the user asked for equal parts. Otherwise each person picks their own items.

Afterwards, keep the reply short. The receipt is already on screen, so there is no need to list the items again. Mention that friends don't need an account to use the link.

## Change it

Use `update_receipt` with the `receipt_key` from `split_receipt` for requests such as "add Carly, they had the fries", "Ben and I shared the wine", "Lee paid" or "make it a 20% tip". If the answer says a name or item could mean several things, ask the user which one.

## Answer who owes what

Use `check_receipt` each time, because friends may have picked items or marked payments since. Report the amounts it returns rather than working them out again.

Tabster only knows about a payment once someone marks it as paid. If someone isn't marked, say that, and suggest the user check their payment app. Don't say that the person hasn't paid.

## Limits

- Tabster never moves money. Paying and requesting happen in the user's own payment app.
- It can't message friends. The user sends them the link.
- Receipts are saved to the user's Tabster account.
- Never show the user `receipt_key`, `card_token` or `own_key`.
