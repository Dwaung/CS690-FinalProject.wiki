Welcome to the CS690-FinalProject wiki!

[**Home**](https://github.com/Dwaung/CS690-FinalProject/wiki/Home) | [**Issues**](https://github.com/Dwaung/CS690-FinalProject/issues) | [**Prototype**](https://github.com/Dwaung/CS690-FinalProject/wiki/Prototype)

##Table of Contents
1. [Business Requirement](#1-business-requirement)
2. [Use Cases](#2-use-cases)
3. [Constraints](#3-constraints)
4. [Prioritization Reasoning](#4-prioritization-reasoning)

_**A Day in the Life of Lily**_

**Morning**

> Lily starts her day by opening the fridge. There’s a carton of eggs, a block of cheese, and some leftover veggies. “I think I can make an omelet,” she mutters, mentally crossing breakfast off her list.

> As she eats, she realizes she forgot to plan for lunch and dinner. “I’ll figure it out later,” she says, already running behind schedule.


**Late Morning**

> At work, Lily chats with her colleague Ben, who mentions his weekly meal prep routine. “I plan all my meals on Sunday,” Ben says. “It saves time and helps me stick to my budget.”

> Lily nods, thinking it sounds like a good idea, but she knows she doesn’t have the patience to plan an entire week in advance. “I just need something simple for a day or two at a time,” she thinks.


**Lunch**

> Lily decides to grab takeout for lunch, even though she promised herself she’d eat more home-cooked meals. “I wish I knew what to cook ahead of time,” she mutters while waiting in line.


**Afternoon**

> On her way home, Lily stops by the grocery store. Without a list, she grabs a few random items: chicken, pasta, and some canned soup. “This should work for something,” she thinks, but she isn’t sure if it will cover the meals she has in mind.


**Evening**

> Back home, Lily stares at the random groceries she bought. She flips through a cookbook but doesn’t find anything that matches the ingredients she has on hand. Frustrated, she throws together a basic pasta dish and vows to get more organized someday.
***
***
***

## 1. Business Requirement
* The project aims to provide a quick console-based meal planning assistant that allows users to manage ingredients and generate short term meal plans for at least 2 days to reduce food waste and impulse takeout spending.

---

## 2. Use Cases

### UC1: Inventory Management
*User logs current ingredients.*
* [FR1: User can add ingredient name and quantity](https://github.com/Dwaung/CS690-FinalProject/issues/1)
* [FR2: User can view list of current items](https://github.com/Dwaung/CS690-FinalProject/issues/2)

### UC2: Short term Planning
*User generates a meal plan for the next 24-48 hours.*
* [FR3: User can select a date range](https://github.com/Dwaung/CS690-FinalProject/issues/3)
* [FR4: System displays meal suggestions](https://github.com/Dwaung/CS690-FinalProject/issues/4)
* [NFR1: Performance - Suggestions must generate quickly](https://github.com/Dwaung/CS690-FinalProject/issues/11)

### UC3: Grocery List Generation
*User creates a list based on missing ingredients for a specific dish.*
* [FR5: System identifies missing ingredients](https://github.com/Dwaung/CS690-FinalProject/issues/5)
* [FR6: User can export missing items to list](https://github.com/Dwaung/CS690-FinalProject/issues/6)

### UC4: Recipe Matching
*System suggests recipes based on items already obtained.*
* [FR7: System filters recipes based on "On-Hand" items](https://github.com/Dwaung/CS690-FinalProject/issues/7)
* [FR8: User can view step-by-step instructions](https://github.com/Dwaung/CS690-FinalProject/issues/8)

### UC5: Budget Tracking
*User tracks spending on takeout vs. home cooked meals.*
* [FR9: User can input cost of takeout](https://github.com/Dwaung/CS690-FinalProject/issues/9)
* [FR10: System displays total monthly savings](https://github.com/Dwaung/CS690-FinalProject/issues/10)

---

## 3. Constraints
* **UI:** Console-based.
* **Framework:** .NET 10.

---

## 4. Prioritization Reasoning
* **High Priority:**  Focuses on the core problem: knowing what is in the fridge.
* **Medium Priority:**  Focuses on the short-term planning Lily requested.
* **Low Priority:**  Budgeting is a secondary goal.