<img width="315" height="398" alt="image" src="https://github.com/user-attachments/assets/48059722-4a89-46ae-bec4-544dfe0ad9eb" />

# Presentation Layer
Console based user interface. User sends data to be processed by the Business Logic layer.

# Business Logic
Habit and score classes, necessary scoring calculations, scheduled email alerts, etc.

# Data Access
Controller that reads and writes to the data storage JSON file.

# Data Storage
Data will be stored in a JSON file with this format:
```
{
  "alerts": {
    "recipientEmail": <users email>,
    "applicationEmail": <user created application email>,
    "sendTime": <user designated time to send email>
  },
  "habits": [
    "habit1":{
      "good": false,
      "goal": 2,
      "history": [
        "1-1-2026": 2,
        "1-2-2026": 3,
        "1-3-2026": 1,
        "1-4-2026": 1,
        "1-5-2026": 0,
        "1-6-2026": 2,
        "1-7-2026": 4,
      ]
    },
    "habit2":{
      "good": true,
      "goal": 2,
      "history": [
        "1-1-2026": 2,
        "1-2-2026": 3,
        "1-3-2026": 1,
        "1-4-2026": 1,
        "1-5-2026": 0,
        "1-6-2026": 2,
        "1-7-2026": 4,
      ]
    },
  ]
}
```