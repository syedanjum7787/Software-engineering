## Story A: Order persistence with idempotent retry (5 points)
- **A1 Order saved**: Given a customer has a valid cart, when they click Place Order, then the order is saved locally with a unique order key and status "Pending Payment".
- **A2 Negative: payment timeout**: Given a saved order whose payment request gets no reply in 30 seconds, when the system retries with the same order key, then only one order and at most one charge exist.
- **A3 Negative: double click**: Given the customer is on the checkout page, when they click Place Order twice quickly, then only one order is created and the same order number is shown.

## Story B: Cart and checkout UI (5 points)
- **B1 Update cart**: Given a cart has one item priced Rs. 500, when the customer changes the quantity to 2, then the total shows Rs. 1000 before taxes and delivery.
- **B2 Negative: out of stock**: Given an item in the cart has stock 0, when the customer clicks Checkout, then checkout is stopped and "Item out of stock" is shown.
- **B3 Negative: missing address**: Given the address field is empty, when the customer clicks Place Order, then the field is highlighted and no order is created.

## Story C: Inventory reservation API (8 points)
- **C1 Reserve stock**: Given a product has 5 units, when the API gets a request to reserve 2, then it returns success and 3 units are available.
- **C2 Negative: not enough stock**: Given a product has 1 unit, when a request to reserve 2 arrives, then it returns "insufficient stock" and the stock stays 1.
- **C3 Negative: two buyers**: Given only 1 unit is left, when two requests arrive at the same time, then only one succeeds and stock never goes below 0.

## Story D: Order-tracking status page (3 points)
- **D1 View status**: Given a logged-in customer has a packed order, when they open the tracking page, then the order number, status "Packed" and last update time are shown.
- **D2 Negative: wrong order**: Given an order belongs to another customer, when the customer enters its number, then "Order not found" is shown and no details appear.
- **D3 Negative: service down**: Given the status service is not responding, when the customer opens the page, then "Status unavailable, try again" is shown instead of a blank page.

## Story E: Support-console order lookup (3 points)
- **E1 Search order**: Given a support agent is logged in, when they search a valid order number, then order items, payment status and delivery status are shown.
- **E2 Negative: invalid number**: Given a support agent is logged in, when they search a number that does not exist, then "No order found" is shown.
- **E3 Negative: no permission**: Given a user does not have the support role, when they open the support console, then access is denied.
