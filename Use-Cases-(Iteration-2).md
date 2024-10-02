# Use Cases for Bearcat Manager

## Use Case 1: Ticketing System for Event Management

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



## Use Case 2: Event Check-In for Registered Users

**Use Case Diagram:**
![image](https://github.com/user-attachments/assets/44d1382c-30fc-464e-8915-979c44837340)

**Primary Actor:** User (Student or Staff)

**Scope:** Event Check-In

**Brief:** A registered User checks into an event on the day of the event. The system verifies the User’s registration, marks them as "checked in," and updates the attendance list. The system can also allow the User to check in via a mobile app or through a Self-service System at the event venue.

**Stakeholders:** Users (Students and Staff), Admin, Event Organizers

**Postconditions**

    > Minimal Guarantees:
         * The system will mark the User as "checked in" for the event.
         * The system provides a real-time attendance report for event organizers, showing all checked-in attendees.
       
    > Success Guarantees:
         * The User is successfully checked into the event and their attendance is recorded.
         * The system logs the attendance data for further analytics and reporting.
         
**Preconditions**

    * The User is registered for the event.
    * The event is active (ongoing or about to start).
    * The system has check-in options available (via app or Self-service System).

**Triggers:**
    The User arrives at the event venue and clicks "Check-In" from the mobile app or checks in using a self-service system at the event location.
    
**Basic flow:**

    1. The system displays a "Check-In" button for the event on the User's dashboard or in the mobile app.
    2. The User selects the event they want to check into and clicks "Check-In."
    3. The system verifies the User’s registration status for the event.
    4. Upon successful verification, the system marks the User as "checked in."
    5. The system updates the event's attendance list to reflect the User's check-in.
    6. The system sends a confirmation notification to the User, confirming the successful check-in.
    7. The system updates the event organizer's dashboard to show the User's attendance.
     

**Extensions:**

2–3.

    a. Self-service Check-In
        1. The User scans their event QR code or taps their ID card at the event.
        2. The self-service system displays a confirmation screen, marking the User as "checked in."

4-5.

    a. Error During Check-In
        1. If the User is not registered, the system displays an error message and prompts them to contact event support.
        2. The system logs the error for auditing purposes.

6-7

    a. Late Check-In 
         1. The system allows for a grace period after the event start time for late check-ins.
         2. If the User checks in after the grace period, the system sends a notification indicating they are late.


---

---
## Use Case 3: Event Feedback Collection

**Use Case Diagram:**
![image]()

**Primary Actor:** User (Student or Staff)

**Scope:** Event Feedback

**Brief:** After attending an event, a User provides feedback on their experience. The system collects and analyzes the feedback to help improve future events.

**Stakeholders:** Users (Students and Staff), Admin, Event Organizers

**Postconditions**

    > Minimal Guarantees:
         * The system will save the feedback provided by the User.
         * The User will receive a confirmation notification that their feedback has been submitted.
       
    > Success Guarantees:
         * The feedback is successfully recorded and accessible to event organizers for review and analysis.
         * The system generates a summary report of the feedback for event organizers.
         
**Preconditions**

    * The User has attended an event.
    * The system displays an option for the User to provide feedback.

**Triggers:**
    The User receives a prompt or notification to provide feedback after attending an event.
    
**Basic flow:**

    1. The system sends a feedback prompt to the User after the event has concluded.
    2. The User clicks on the feedback link or navigates to the feedback section.
    3. The system displays a feedback form with various questions and rating options.
    4. The User fills out the feedback form and submits it.
    5. The system saves the feedback and updates the User's feedback history.
    6. The system sends a confirmation notification to the User.
    7. The system generates a summary report for event organizers to review the feedback.
     

**Extensions:**

2–3.

    a. Feedback Reminders
        1. The system sends reminder notifications if the User has not provided feedback after a certain period.
        2. The User can opt-out of receiving further feedback reminders.


---

## Use Case 4: Event Promotion

**Use Case Diagram:**

![image]

**Primary Actor:** Admin (Administrative Director)

**Scope:** Event Promotion

**Brief:** The Admin promotes an event to increase awareness and attendance. The system provides tools for creating promotional materials and sending notifications to potential attendees.

**Stakeholders:**  Admin, Users (Students and Staff), University Administration

**Postconditions**

    > Minimal Guarantees:
         * The system will save the promotional materials created by the Admin.
         * The targeted Users will receive notifications about the promoted event.
    > Success Guarantees:
         * The event receives increased visibility and a higher number of registrations.
         * The system tracks the effectiveness of the promotional efforts.

**Preconditions**

    * The Admin has created an event.
    * The system provides tools for creating and sending promotional materials.

**Triggers:**

    The Admin decides to promote an event to increase attendance.

**Basic flow:**

    1. The Admin logs into the system and navigates to the event promotion section.
    2. The system provides tools for creating promotional materials (e.g., posters, emails).
    3. The Admin creates the promotional materials and selects the target audience (e.g., specific student groups, departments).
    4. The system sends notifications and promotional materials to the selected audience.
    5. The system tracks the response rate and registration numbers resulting from the promotion.
    6. The system provides analytics on the effectiveness of the promotional efforts. 

**Extensions:**

2–3.

    a. Social Media Integration:
        1. The system allows the Admin to share promotional materials on social media platforms.
        2. The Admin can track engagement metrics from social media promotions.

---

