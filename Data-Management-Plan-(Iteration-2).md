# Data Management Page
![image](https://github.com/user-attachments/assets/636aa90f-8e93-4876-9af4-5f7430757e67)

# Summary of Data to be Stored
## 1. Admin Information
- **Admin ID**: A unique identifier for each admin.
- **Name**: The name of the admin.
- **Email**: The email address of the admin.
- **Role**: The role of the admin within the system.

## 2. User Information
- **User ID**: A unique identifier for each user (student or staff).
- **Name**: The name of the user.
- **Email**: The email address of the user.
- **Role**: The role of the user (either Student or Staff).

## 3. Event Details
- **Event ID**: A unique identifier for each event.
- **Admin ID**: The identifier for the admin managing the event.
- **Name**: The name of the event.
- **Description**: A brief description of what the event is about.
- **Time**: The time the event starts.
- **Location**: Where the event will take place.
- **Date**: The date the event is scheduled for.

## 4. Ticket Information
- **Ticket ID**: A unique identifier for each ticket type.
- **Admin ID**: The identifier for the admin managing the event.
- **Event ID**: The identifier for the event associated with the ticket.
- **Type**: The type of ticket (e.g., NOM or VIP).
- **Price**: The cost of the ticket.
- **Availability**: The number of tickets available for purchase.

## 5. Attendance Records
- **Attendance ID**: A unique identifier for each attendance record.
- **Event ID**: The identifier for the event for which the user is attending.
- **User ID**: The identifier for the user attending the event.
- **Status**: The status of the user’s attendance (e.g., checked in or not).

## 6. Notification Details
- **Notification ID**: A unique identifier for each notification.
- **User ID**: The identifier for the user receiving the notification.
- **Message**: The content of the notification message.
- **Type**: The type of notification (e.g., Email, SMS, or App notification).

## 7. Payment Information
- **Payment ID**: A unique identifier for each payment transaction.
- **User ID**: The identifier for the user making the payment.
- **Event ID**: The identifier for the event associated with the payment.
- **Admin ID**: The identifier for the admin managing the event.
- **Amount**: The amount paid.
- **Payment Status**: The status of the payment (e.g., completed, pending, failed).
