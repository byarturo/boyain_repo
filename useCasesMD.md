

**Software Engineering**

            **Object-oriented analysis and design**

# **PhD. Cristian Boyain**

## Current professor at the Software Engineering department

## **Arturo Córdova**

Current Software Engineering student at Universidad Autónoma de Zacatecas  
4th Semester, group D.

Use case UC-01: take order

Primary actor: Waiter  
Stakeholders and interests: Customer (correct food, fast service); Chef (Clear orders on arrival order); Owner (Higher revenue, sales data)  
Description: The waiter records a customer's menu selections and submits the order.  
Preconditions: The restaurant is open and the menu is available.  
Postconditions: The order is recorded and sent to the chef with a unique order number.

Happy path:

1. The waiter selects the menu items and quantities the customer requested.  
2. The system verifies that each item is available.  
3. The waiter confirms the order.  
4. The system records the order and sends it to the chef.  
5. The system displays the order number to the waiter.

Extensions:  
2a \= An item is unavailable: The system notifies the waiter, who informs the customer and returns to step 1\.  
3a \= The customer cancels before confirmation: The use case ends without saving.

Use case UC-02: Modify order

Primary actor: Waiter  
Stakeholders and interests: Customer (Correct food); Chef (Clear orders)  
Description: The waiter changes an existing order that has not started preparation.  
Preconditions: The order exists and its status is “Pending”.  
Postconditions: The order reflects the changes, and the Chef is notified.

Happy path:

1. The waiter select the existing order.  
2. The waiter adds, removes, or changes items as requested by the customer.  
3. The system updates the order.  
4. The system notifies the chef of the changes.  
   

Extensions: 1a \= The order status is “In preparation”: The system rejects the change and informs the waiter.

Use case UC-03: Cancel order

Primary actor: waiter  
Stakeholders and interests: Customer (Correct bill); Manager (Control over menu and dish availability); Chef (clear orders).  
Description: The waiter cancels an order at the customer’s request.  
Preconditions: The order exists.  
Postconditions: The order status is “canceled”, and the Chef is notified.

Happy path

1. The waiter selects the order and requests cancellation.  
2. The system checks the order status.  
3. The system cancels the order and notifies the chef.

Extension:  
2a \= The order status is in “Preparation”: The system requests manager approval.  
2a1 \= The manager approves: The flow continues at step 3\.  
2a2 \= The manager denies: The use case ends and the order remains active.

Use case UC-04: Prepare order

Primary actor: Chef  
Stakeholders and interests: Waiter (Orders ready on time); Customer (Correct food, fast service).  
Description: The chef prepares orders in arrival order and marks them ready.  
Preconditions: At least one order is in “Pending” status.  
Postconditions: The order is marked “Ready”, and the waiter is notified.

Happy path:

1. The Chef views the list of pending orders in arrival order.  
2. The Chef marks an order as “In preparation”.  
3. The Chef marks the order as “Ready”.  
4. The system notifies the waiter.

Extensions:  
1a \= The order isn’t received by the system: The system alerts the Chef and the waiter, and the order is taken manually.   
3a \= The order is cancelled while in preparation: The system notifies the Chef, who stops preparation, and the order is marked “canceled”.  
3b \= An ingredient is missing: the Chef marks the item as “unavailable”, and the system notifies the waiter, who informs the customer. Returns to step 1

Use case UC-05: Process Payment

Primary actor: Cashier  
Stakeholders and interests: Customer (Correct bill,no delay); Owner (Lower errors, sales data).  
Description: The cashier closes the bill for a completed order.  
Preconditions: The order status is “Ready” or “Served.”  
Postconditions: The order is closed, and receipt is issued.

Happy path:

1. The system calculates the total, including taxes, without manual calculation.  
2. The cashier selects the payment method the customer chose.  
3. The system processes the payment.  
4. The system closes the order and prints a receipt.

Extensions:  
3a \= Payment is declined: The system displays an error and returns to step 2\.

Use case UC-06: Manage Menu

Primary actor: Manager  
Stakeholders and interests: Wonder (Lower errors, sales data); Waiter (Accurate menu for customers)

Description: The manager maintains the menu and dish availability.  
Preconditions: The manager is authenticated.  
Postconditions: The menu reflects the changes.

Happy path:

1. The manager selects an add, edit, or remove action.  
2. The manager enters or updates the item details, including price and availability.  
3. The system saves the changes and updates the menu shown to waiters and customers.

Extension:  
2a \= Required fields are missing: The system highlights them and returns to    
step 2

