## Context

Our client is a fast-casual restaurant chain looking to optimize order fulfillment in their stores. To help manage lunch crowds they've asked us to implement an ordering kiosk with a companion app that workers use to manage orders.

### How the experience works.

* Customer arrives at the restaurant and places an order at a kiosk.
* Order is sent to the fulfillment app.
* Employee uses the app to indicate that they are starting to work on an order (assume the restaurant can only work on one order at a time.)
* Employee uses the app to indicate when an order is complete and given to the customer. This is where the order lifecycle ends.

---

## The Challenge

Structure an application that reflects the lifecycle of order fulfillment from order placement through fulfillment. The objective is to define a system with features to...

* Identify current order being worked on.
* Show queue of orders in the backlog.
* Show a list of all completed orders.
* Enable workers to record the start and completion of orders.

**Focus areas...**

* What the application state looks like?
* How does state change through the lifecycle of the order?
* What are the key functions of the app that reflect the lifecycle of order creation through fulfillment?

**Deprioritized areas...**

* UI **isn't** a priority for this exercise. Eg. working out the screen flows, css etc. is not a focus here.
* Storing and fetching data is not a priority. Assume all current order data is readily available in your application.
* Networking is not a priority. Assume the orders from the customer kiosk are already integrated with the employee workstation.
* Complete working code. This isn't about speed-implementation. Pseudo-code and companion notes to show your thought process and your technical approach to the problem are the ideal outputs. 

## Format for the challenge

**Take 30 minutes** think about your approach. You can ask the frog team any questions to help you clarify the need. If you're ready to get started you have the option to use the whiteboard or work at your laptop. 

**30 minutes** we'll join you to discuss progress and continue to work with you. Continue to use the frog team to answer questions, act as a sounding board etc..
