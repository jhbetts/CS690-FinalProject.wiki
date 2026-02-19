# Scenerio

A Day in the Life of Maya

Morning

Maya wakes up and checks her phone. A reminder from her fitness app pops up, but she swipes it away. “I know I need to stretch, but I’ll do it later,” she mutters.

At breakfast, she remembers her goal of drinking eight glasses of water daily. “How many did I drink yesterday?” she wonders, realizing she hasn’t been keeping track.


Late Morning

At work, Maya grabs a second cup of coffee, feeling guilty. She promised herself to cut down on caffeine, but it’s hard to stick to.

During a meeting, a coworker mentions using a habit-tracking app. Maya considers it but dismisses the idea—it feels too rigid and complicated. “I just want something simple to track the basics,” she thinks.


Lunch

Over lunch, Maya scrolls through a blog about productivity. One post suggests breaking habits into small, manageable steps. “That makes sense,” Maya thinks. But how would she keep track of her progress? Her notebook is already cluttered with random to-do lists and ideas.


Afternoon

On the way home, Maya stops at a bookstore. A self-help book about habits catches her eye, but she hesitates. “I don’t need more advice,” she mutters. “I just need to actually do the things I keep promising myself.”


Evening

Back home, Maya sits down to reflect on her day. She remembers her goal to read more and picks up a book, only to put it down 10 minutes later. “If I could just stay consistent,” she thinks. She scribbles a few goals on a sticky note—drink more water, read 20 minutes a day, stretch—but the note ends up stuck to her desk, quickly forgotten.

# Business Requirements

Create a game that helps users create good habits, and break bad habits.

# Use Cases
UC1: Add and remove good and bad habits with desired number of occurrences per day.
* [FR: Add Actions Menu](https://github.com/jhbetts/CS690-FinalProject/issues/1)
* [FR: Add Habit ](https://github.com/jhbetts/CS690-FinalProject/issues/5)
* [FR: Remove habit](https://github.com/jhbetts/CS690-FinalProject/issues/8)
* [NFR: System should be simple to use.](https://github.com/jhbetts/CS690-FinalProject/issues/10)
***

UC2: Count occurrences of habits and apply that to desired score.
* [FR: Habit occurrence counting](https://github.com/jhbetts/CS690-FinalProject/issues/2)
* [FR: Apply scores to total](https://github.com/jhbetts/CS690-FinalProject/issues/7)
***

UC3: View progress toward score
* [FR: Display Current Score on Menu Header](link)
* [FR: Score Detail Page](link)
***

UC4: Track Habit Score History
* [FR: Score reporting](https://github.com/jhbetts/CS690-FinalProject/issues/3)
* [FR: Output daily scores to file](https://github.com/jhbetts/CS690-FinalProject/issues/9)
***

UC5: Alert User to their score status on a schedule
* [FR: Enable Progress Alerts](https://github.com/jhbetts/CS690-FinalProject/issues/4)
* [FR: Set Schedule](link)
* [NFR: Limit alerts to one per day](https://github.com/jhbetts/CS690-FinalProject/issues/11)

# Constraints
* The UI will be console-based
* You have to use dotnet latest version (10 Currently)

# Prototype
[Prototype](https://github.com/jhbetts/CS690-FinalProject/wiki/Prototype)

# Prioritization
Requirements are prioritized by how critical they are to the achievement to the goal of helping users maintain good habits, and the order in which they are needed for basic functionality. For example, the Action Menu is high priority, because without it, no other function in the app can be used. Other requirements, like historical data reporting, is lower priority, because other functions do not rely on this one, and it is not required to achieve the business requirement. 

# Data Storage Example
```
{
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


