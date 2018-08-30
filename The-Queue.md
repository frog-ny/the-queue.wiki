## Context

Our client is a fast-casual restaurant chain looking to optimize order fulfillment in their stores. To help manage lunch crowds they've asked us to implement an ordering kiosk with a companion app that workers use to manage orders.

### How it works

* Customer places an order at a kiosk.
* Order is sent to the fulfillment app.
* Employee uses the app to indicate what order they are currently working on (assume the restaurant can only work on one order at a time.)
* Employee uses the app to indicate when an order is complete and given to the customer. This is where the order lifecycle ends.

## Challenge

* What does the application state look like?
* What are the key functions of the app that reflect the lifecycle of order creation through fulfillment?