# Seed Data

### This data will be used in future demos to demonstrate the pathing of information and will be updatable through API calls.

```
{
  "admin": {
    "adminID": 0110101000,
    "name": "admin_name",
    "email": "admin_email@gmail.com",
    "role": "Owner"
  }
"admin": {
    "adminID": "0110102001",
    "name": "Jordan Smith",
    "email": "jordan.smith@schooladmin.com",
    "role": "Coordinator"
  }
}
{
  "user": {
    "userID": 0000000001,
    "name": "Anthony",
    "email": "user_email@gmail.com",
    "role": "Student"  // Possible values: "Student" or "Staff"
  }
"user": {
    "userID": "0000000002",
    "name": "Sophia Lee",
    "email": "sophia.lee@studentemail.com",
    "role": "Staff"  // Possible values: "Student" or "Staff"
  }
}
{
  "event": {
      "eventID": 0123456789,
    "adminID": 0110101000,
    "name": "Football game",
    "description": "There will be a football game this saturday agaisnt wahsintgton state university, the bearcats got this in the bag",
    "time": "7:00pm",
    "location": "Bearcat Areana",
    "date": 2012-04-23T18:25:43.511Z
  }
"event": {
    "eventID": "0123456790",
    "adminID": "0110102001",
    "name": "Art Exhibition",
    "description": "An exhibition showcasing the artwork created by the senior art students.",
    "time": "5:30pm",
    "location": "Main Hall Gallery",
    "date": "2023-11-15T17:30:00.000Z"
  }
}