# Use Cases for Bearcat Manager

## Use Case 1: Creating Events for Students & Staff

**Primary Actor:** Admin *(Administrative Director)*

**Scope:** Admin

**Brief:** The Admin inserts information regarding an event idea that details the idea itself, time, location, and date. This event is then monitored with analytics and a list of accepted invites from students and staff.


**Stakeholders:** *Admin, University Administration*

**Postconditions**

    > Minimal Guarantees:
         * The Admin will have a monitorable event with notifications sent to students and staff after one signs up.

    > Success Guarantees:
         * An event card that is viewable by Users and updatable by the Admin.


**Preconditions**

    The system lists event spaces available to the Admin

**Triggers:**


    The Admin clicks on an interface button to "Create a new Event"

**Basic flow:**

    1. The system will present a dashboard of analytics regarding any events previously created or a message to create one if none are created.
    2. The system will have a button interface that links to a form page for the Admin to insert information.
    3. The system will list a series of fillable tabs along with a generated list of locations to select from.
    4. The Admin inputs the necessary information and clicks a save which will send the information to be stored and viewed.
    5. The system returns the Admin to the dashboard with the viewable card that presents the information in a styled manner.

**Use Case Diagram:**
  
  [Use Case 1 Diagram](https://github.com/djgamekid/GDP-Group-I-bearcatmanager/blob/main/Sketches/UseCase1.vpp)

**Extensions:**

1–2.

    a. Welcome Message
        1. The system has a simple greeting after an Admin login.

    b. Editable from Dashboard
        1. The system displays a button for each created event.
        2. The system does not display the aforementioned button if time has passed the set time.

4-5.

    a. Alert Confirming Input
        1. The system provides an alert pop-up ensuring the data entered is correct.

    b. Event Notification of Success
        1. The system sends a notification to the Admin of a successful creation.
---

## Use Case 2: A User (Student or Staff) Registers for an Event

**Primary Actor:** User (Student or Staff)

**Scope:** Event Registration

**Brief:** A User views a list of upcoming events, selects an event they are interested in, and completes the registration process. The system then updates the event's attendee list and sends a confirmation notification to the User.


**Stakeholders:** Users (Students and Staff), Admin, University Administration

**Postconditions**

    > Minimal Guarantees:
         * The system will update the list of attendees for the event.
         * The User will receive a confirmation notification of their registration.
    > Success Guarantees:
         * The User successfully registers for the event.
         * The User receives all necessary information about the event (e.g., date, time, location) in the confirmation notification.

**Preconditions**
The system displays a list of upcoming events available for registration.
The User is logged into the system.

**Triggers:**

The User clicks on an event they are interested in from the list of upcoming events.

**Basic flow:**

    1.

**Extensions:**