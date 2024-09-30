## Use Case 3: Ticketing System for Event Management

**Use Case Diagram:**

![image](https://github.com/user-attachments/assets/29718648-45b2-4351-b31f-a47abe6854e6)

**Primary Actor:** User (Student or Staff)

**Scope:** Event Ticketing

**Brief:** A User (Student or Staff) can purchase or reserve tickets for an event through the system. The system manages ticket availability, processes payments if applicable, and sends a confirmation and digital ticket to the User.


**Stakeholders:** Users (Students and Staff), Admin, University Administration, Payment Processing Service.

**Postconditions**

    > Minimal Guarantees:
         * The system will update the ticket availability for the event.
         * The User will receive a confirmation notification and a digital ticket.
    > Success Guarantees:
         * The User successfully purchases or reserves a ticket for the event.
         * The User receives a digital ticket with all necessary event information.

**Preconditions**

    * The system displays a list of events with available tickets.
    * The User is logged into the system.
    * The User has a valid payment method.

**Triggers:**

    The User clicks on an event they are interested in and selects the option to purchase or reserve a ticket.


**Basic flow:**

    1. The system presents the User with a list of events that have available tickets.
    2. The User selects an event and clicks the "Buy Ticket" or "Reserve Ticket" button.
    3. The system displays the event details and ticket options (e.g., general admission, VIP).
    4. The User selects the desired ticket option and quantity.
    5. The system prompts the User to confirm their selection and proceed to payment (if applicable).
    6. The User provides payment information (if applicable) and confirms the purchase or reservation.
    7. The system processes the payment (if applicable) and updates the ticket availability.
    8. The system sends a confirmation notification and a digital ticket to the User.
    9. The system returns the User to the list of events, where they can see their ticketed events.

**Extensions:**

2–3.

    a. Event Filtering and Sorting
        1. The system allows the User to filter and sort events by categories such as date, type, or location.
        2. The system displays the filtered and sorted list of events based on the User's selection.

4-5.

    a. Ticket Option Details
        1. The system displays detailed information about each ticket option, including benefits and pricing.
        2. The User can view and compare different ticket options before making a selection.

6-7

    a. Payment Processing
         1. The system integrates with a secure payment processing service to handle payments.
         2. The system displays a payment confirmation page after successful payment processing.

8-9

    a. Notification Preferences
         1. The system checks the User's notification preferences (email, SMS, in-app notification) and sends the confirmation and digital ticket accordingly.
         2. The system logs the notification and ticket sent to the User for auditing purposes.

10-11

    a. View Ticketed Events
         1. The system provides a section or filter on the dashboard where Users can view their ticketed events.
         2. The system allows the User to cancel their ticket if they can no longer attend (subject to event policy).

    b. Refund and Cancellation Policy
         1. The system displays the refund and cancellation policy to the User before confirming the purchase or reservation.
         2. The User can request a refund or cancel their ticket based on the event's policy.


---

