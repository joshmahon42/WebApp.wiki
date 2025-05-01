Run ionic serve to start

# features:
Weekly calendar with days and hourly time slots
Add and delete events with two way data binding
Device info displayed using capacitor plugin
Displays events from JSON

# How it works:
Events are stored in array
Events can be loaded from JSON file
The user can add events to day and timeslot with desired name
User can remove events from calendar
Can access device info from capacitor plugin

# JSON data format:
[
  {
    "title": "Team Meeting",
    "day": "Tuesday",
    "time": "10:00"
  },
  {
    "title": "Doctor Appointment",
    "day": "Friday",
    "time": "14:00"
  }
]

# Feature breakdown:
Calendar Grid: Displays 7 days of the week and hourly slots from 09:00–15:00
Event Form (FormModule): Allows users to enter new events using inputs with [(ngModel)]
Event Removal: Each event can be removed from the calendar
JSON Initialization: On app load pre-made events are loaded from the JSON file
Capacitor Plugin: Retrieves and displays device info like OS, platform, and model

# UNIMPLEMENTED
Ionic storage is not implemented as it caused issues with page display but is commented out and still present in code