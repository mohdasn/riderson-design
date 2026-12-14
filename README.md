# Riderson: Motorcycle Marketplace App (Software Design)

Riderson is a marketplace and meet-up app for motorcycle riders in Saudi Arabia: riders buy and sell bikes, parts and gear, chat privately, and meet at agreed public places. This repository holds the requirements and design work from a team project for SE201 Software Engineering at Prince Sultan University (Fall 2026). The project was design only, with no code.

## The problem

- General classifieds have no bike filters such as engine size, type or mileage
- Parts and gear are scattered across social media groups
- Meeting strangers to close a deal feels unsafe, and fake ads are common

## What we did

| Phase | Work |
|---|---|
| I. Proposal | Problem, scope, goals and success measures |
| II. Requirements and analysis | 13 user stories in 4 epics planned over 3 Scrum sprints in **Jira** (41 story points), with acceptance criteria, detailed scenarios, 8 non-functional requirements, and UML use case, sequence, class and activity diagrams |
| III. Design | Layered architecture with a role for each component |

## Diagrams

**Use case diagram**: 5 actors and 12 use cases
![Use case diagram](diagrams/use-case-diagram.png)

**Class diagram**
![Class diagram](diagrams/class-diagram.png)

**System sequence diagrams**
![Post a listing](diagrams/ssd-post-listing.png)
![Arrange a meet-up](diagrams/ssd-arrange-meetup.png)
![Report a listing](diagrams/ssd-report-listing.png)

**Activity diagrams**
![Buyer gets a bike](diagrams/activity-buyer.png)
![Admin handles a report](diagrams/activity-admin-report.png)

**Layered architecture**: presentation, business services, persistence and data layers
![Architecture](diagrams/layered-architecture.png)

## Skills

Requirements engineering, user stories, Agile/Scrum with Jira, UML modeling, software architecture
