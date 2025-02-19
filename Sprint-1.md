# Introduction

This page gathers all the work done during Sprint 1 into a written report.

Many of the items lead to the respective pages where the work was originally done. This page is meant to be an accessible summary of all the deliverables expected for Sprint 1.

# Table of Contents

* [1. SportHub](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#1-sporthub)
  * [1.1. Selected Problem](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#11-selected-problem)
  * [1.2. Proposed Solution](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#12-proposed-solution)
  * [1.3. Revenue Model](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#13-revenue-model)
  * [1.4. Value Proposal](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#14-value-proposal)
* [2. Problems-Alternative-Solutions (PAS)](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#2-problems-alternative-solutions-pas)
* [3. Context Canvas](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#3-context-canvas)
* [4. Personas](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#4-personas)
* [5. Empathy Maps](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#5-empathy-maps)
* [6. Business Questions](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#6-business-questions)
* [7. VD Map](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#7-vd-map)
* [8. Functional Scenarios (FS)](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#8-functional-scenarios--fs)
* [9. Quality Scenarios (QS)](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#9--quality-scenarios-qs)
* [10. Ethics Video](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/Sprint-1#10-ethics-video)

# 1. SportHub

## 1.1. Selected Problem.

The selected problem is Sport Hub. Our own description of the issue can be found in the [Problem description section of MS4.](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/MS4#problem)

The team agreed to tackling this issue after an extensive thought process. The though process and brainstorming behind it was documented in the [Brainstorming Process section of MS2](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/MS2#6-brainstorming-process) and [Brainstorming Process section of MS3](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/MS3#1-brainstorming-process). The decision process is explained thoroughly in the [Decision Process section of MS3](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/MS3#2-the-decision-process-divergence--convergence-method).

## 1.2. Proposed Solution.

The solution is described in detail in the [Solution Description section of MS3](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/MS3#5-solution) and more clearly in the [Solution section of MS4](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/MS4#solution).

## 1.3. Revenue Model.

TODO

## 1.4. Value Proposal.

TODO

# 2. Problems-Alternative-Solutions (PAS)

The issue is described through 12 Problem-Alternative-Solution (PAS) in the [Problem Alternative Solutions section of MS4.](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/MS4#3-problems-alternative-solutions-pas)

# 3. Context Canvas.

A context canvas is provided for the solution in the [Context Canvas section of MS4.](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/MS4#4-context-canvas)

# 4. Personas

Three prospective personas and an analytics persona were described for the problem. They can be found in the [Personas section of MS3](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/MS3#4-personas) and [Analytics Persona section of MS4.](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/MS4#2-analytics-persona)

# 5. Empathy Maps.

Four empathy maps, each one corresponding to a prospective user of the app, were described for the issue. They can be found in the [Empathy Maps section of MS3.](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/MS3#3-empathy-maps)

# 6. Business Questions.

Originally, 10 business questions were formulated: one type 1 question, four type 2 questions, three type 3 questions, one type 4 question, and one type * question. They can be found in the [Business Questions section of MS4](https://github.com/Sofiav014/ISIS3510-Team32-Wiki/wiki/MS4#5-business-questions).

## Additional Business Questions:

### Type 1

TODO

### Type 3

TODO

### Type 4

TODO

### Type *

TODO

# 7. VD Map.

# 8. Functional Scenarios  (FS)

| # | User Action | System Response | Execution Context |
| --- | -------- | -----------------| -------------- |
| 1   | The user does downloads the app, opens it and clicks the sign-up botton and enters and email and a password. He selects the "player" option. | The system registers the user and its password in the database. | The user wants to start using the app to search for court to play his favorite sports |
| 2   | The user clicks the search button. then moves the map to find a location close to them and chooses a spot clicking on the purple location icon and confirming the selection by clicking the place card on the screen.| The system displays the create booking view with the information of the court. The user is also shown a date selection form and a list of times which the user can choose the preffered one. | The user wants to book a court of his favorite sport that is near him so that he can play with his friends. |
| 3   | The user is in the home page and clicks on a match that is under: "Matches you may want to join". | The system displays a match the user can join cannot be full and asks for confirmation. | The user wants to meet new people, so he decides to join the match of someone else.|
| 4   | The owner user is in the venues view and clicks on the button to create a venue. | The system displays a form which the user has to fill with the information of the venue like address and availability. |The user wants to publish a venue so people can book it and more people can get to know his venues. |
| 5   | The user clicks on the create booking and chooses a court for 6 people. | The system undates the database with the new booking and makes it available for other users to join. It also notifies the owner of the venue. |The user wants to make new friends and practice his favorite sport so he creates a booking for other people who like this sport can join. |
| 6   | The user clicks on the profile icon to check on their statistics for the past week. | The system displays the avarage of hours played in the week, the amount of different venues visited, the most played sports and the new sports played in the week. |The user wants to review his performance of the week and know fun information about his activity. |
| 7   | The user does something. | The system |The user  |
| 8   | The user does something. | The system |The user  |
| 9   | The user does something (rating). | The system |The user  |
| 10   | The user does something. | The system |The user  |
| 11   | The user does something. | The system |The user  |
| 12   | The user does something. | The system |The user  |

# 9. Quality Scenarios (QS)

| # | Scenario name | Quality attributes involved in the scenario | App status and context | Changes in the context | System reaction to the changes in the context |
| --- | ----------- | ------------------------------------------- | ---------------------- | ---------------------- | -------------------- |
| 1 |
| 2 |
| 3 |
| 4 |
| 5 |
| 6 |
| 7 |
| 8 |
| 9 |
| 10 |
| 11 |
| 12 |

# 10. Ethics Video.
