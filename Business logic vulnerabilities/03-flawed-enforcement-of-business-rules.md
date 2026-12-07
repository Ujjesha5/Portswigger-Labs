## Lab: Flawed Enforcement of Business Rules

## Category: Business Logic Vulnerabilities
## Difficulty: Practitioner
Lab link: https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-flawed-enforcement-of-business-rules

## Overview

The store enforces a business rule that a given discount/coupon code may only be applied once per order, but this restriction is enforced only at the point the coupon is applied, not re-validated at checkout. By removing and reapplying the (single-use) coupon multiple times before completing the purchase, an attacker can stack its discount repeatedly, reducing the order total far beyond what the "one-use" rule should allow.

## Vulnerability Point Identified
Endpoint: POST /cart/coupon (apply coupon) and the cart display logic, which do not prevent the same coupon from being reapplied after being removed within a single session/order.

## Analysis
1. Add the target expensive item to the cart and apply the available discount coupon (e.g. a student/promotional code), noting the resulting reduced total.

![alt text](screenshots/3.1.png)

2. Remove the coupon from the cart and confirm it can be reapplied, rather than being marked as already consumed for this order.

3. Repeat the apply/remove/apply cycle for the coupon multiple times, observing the discount stacking further on each successful reapplication.

![alt text](screenshots/3.2.png)

4. Continue until the cart total is reduced to zero (or a trivial amount), then proceed to checkout before the server re-validates the accumulated discounts.
Complete the purchase of the target item at the fully discounted (effectively free) price.

## Result

The lab is solved once the target item is purchased for free by repeatedly stacking the single-use coupon. PortSwigger marks the lab as Solved.

![alt text](screenshots/3.3.png)

## Key Concepts
- "Apply once" rules must be enforced at the point of final validation, not just at the point of action: If a coupon's single-use restriction is only checked when it's first applied, any flow that lets the user remove and reapply it bypasses the intended limit entirely.
- State transitions in a shopping cart need to be idempotent and auditable: The cart should track which discounts have been consumed for an order in a way that survives add/remove cycles, rather than resetting that state whenever the user removes an item.
- Business rules are easy to state but hard to enforce correctly: Developers often implement the "happy path" of a rule (apply once) without considering the full state space of user actions (remove, reapply, repeat) that could violate it.