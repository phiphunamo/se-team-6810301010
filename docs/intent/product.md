# Intent: an online shop for a small seller
Author: phiphunamo (team se-team-6810301010), for the customer proxy. Status: draft, to be confirmed with the customer proxy.

## Problem
A small shop owner sells only through chat messages. Orders get lost between chats, the stock count is often
wrong, and the owner checks every bank-transfer slip by hand, so customers wait and some orders are never sent.

## Proposed outcome
Customers see the products with price and stock, put them in a cart and pay by PromptPay QR.
The owner sees every paid order in one list and marks it as shipped. A customer can check where the order is.

## Affected users and systems
Customers and the shop owner (admin). The PromptPay QR payment service is the one external system.

## Constraints
Thai baht only. Keep only the customer data needed to ship: name, phone and address.
Built on the team template (Spring Boot, Java 25). One shop, no marketplace of many sellers.

## Open questions
Do customers need an account, or may they order as guests?
What happens when a product sells out while it is still in someone's cart?
How long may a customer take to pay before the order is cancelled?
