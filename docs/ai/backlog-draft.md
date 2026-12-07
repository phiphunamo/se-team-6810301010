Tool: Claude Opus 5.5 (Anthropic), with the instructor's permission
Date: 2026-12-07
Prompt: docs/ai/backlog-prompt.txt (worksheet block 9.1)

## 1. User stories

### S1 Browse products
As a customer
So that I can find what I want to buy
I want to see every product with its price and the number left in stock
- Happy: the list shows name, price in baht and stock for each product.
- Sad: a product with stock 0 shows "Sold out" and has no Add to cart button.
- Sad: with no products the page shows "No products yet".

### S2 Add to cart
As a customer
So that I can buy several products in one order
I want to add products and quantities to a cart
- Happy: the cart shows each line and the total in baht.
- Sad: a quantity above the stock is refused with "Only N left", and the cart does not change.

### S3 Pay with PromptPay QR
As a customer
So that I can pay without sending a slip by chat
I want to pay for my cart by scanning a PromptPay QR code
- Happy: after the payment service confirms, the order becomes Paid and the stock goes down.
- Sad: if the payment is not confirmed within 15 minutes, the order stays Unpaid and the customer can try again.

### S4 Add and edit products (admin)
As the shop owner
So that the shop shows what I really have
I want to add a product and change its price and stock
- Happy: a saved product appears in the customer list at once.
- Sad: a missing name, or a price or stock below 0, is refused with a message and nothing is saved.

### S5 See orders and mark shipped (admin)
As the shop owner
So that no order is lost between chats
I want to see all paid orders in one list and mark each as shipped
- Happy: an order marked Shipped moves out of the To ship list.
- Sad: an Unpaid order cannot be marked Shipped.

### S6 Check my order
As a customer
So that I know when my parcel will arrive
I want to look up my order status with my order number and phone
- Happy: the page shows Unpaid, Paid or Shipped.
- Sad: a wrong number or phone shows "Order not found" and reveals nothing else.

### S7 Customer account (NOT IN INTENT)
As a customer
So that I do not type my address every time
I want to sign up and log in
- Sad: a used email is refused.

### S8 Product reviews and stars (NOT IN INTENT)
As a customer
So that I can choose good products
I want to read and write reviews with 1 to 5 stars

### S9 Discount codes (NOT IN INTENT)
As the shop owner
So that I can run promotions
I want to create discount codes

### S10 Sales report (NOT IN INTENT)
As the shop owner
So that I know what sells
I want a daily sales chart

## 2. Assumptions
1. Customers order as guests; no account is needed (open question 1 of the intent).
2. Stock is taken only when payment is confirmed, so a product can sell out while it sits in a cart.
3. 15 minutes is long enough to pay a QR code.
4. The owner is the only admin.

## 3. Areas of concern
1. Two customers may pay for the last item at the same time.
2. The PromptPay service may be slow or down.
3. Phone and address are personal data and must be kept safe.
