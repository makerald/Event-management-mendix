# GCS Event Management (Mendix)

Event management app I built in Siemens Mendix for a case study company, Global Consulting Services (GCS). GCS was running events in several regions with spreadsheets and email, which led to scattered information, duplicate guest lists, manual reminders and time zone mix-ups. The app puts event creation, attendee registration, task assignment, reminders and the calendar in one place.

Final project for the Agile Methodologies course at Universidad Tecmilenio, built in Scrum sprints.

- **Demo video:** https://youtu.be/wM7LgG4Wiqc
- **Deployed app (Mendix Cloud sandbox):** https://gestioneventosgcs-sandbox.mxapps.io. Free sandboxes go to sleep, so it can take a minute to load or may be offline.

## What it does

The app has three roles:

- **Organizer:** creates, edits, publishes and cancels events; adds guests, checks in arrivals, assigns tasks, sends reminders and manages regions, attendees and users.
- **Team member:** opens straight into *My tasks*, updates the status of their tasks and sees events and the calendar in read-only mode.
- **Attendee:** without logging in, sees published events and registers through a public form.

Other details:

- Seven-entity domain model. `Usuario` inherits from `Administration.Account`, so Mendix handles name, password and role.
- Event, registration, task and notification statuses have default values, so users never type them.
- Delete rules protect data integrity: a region, organizer or event that already has registrations cannot be deleted (the event is cancelled instead), and deleting an event removes its tasks and notifications.
- A daily scheduled event reminds registered attendees of upcoming events, and attendees are notified when an event is cancelled.
- Calendar with filters by region, type and format.
- Twelve backlog items, each tested against its acceptance criteria before moving to the next one.

## Diagrams

| Architecture | Data model |
| --- | --- |
| ![Architecture](docs/architecture.png) | ![Data model](docs/data-model.png) |

User flows: [create an event](docs/flow-1-create-event.png), [register attendees](docs/flow-2-attendee-registration.png), [manage tasks](docs/flow-3-task-management.png). Sprint plan: [Gantt chart](docs/gantt-schedule.png).

## How to open it

1. Install Mendix Studio Pro 11.
2. Open `GestionEventosGCS.mpk` (File > Import App Package).
3. Run it locally. The package does not include a database, so you start with an empty app.

## Built with

Siemens Mendix 11, Atlas UI, microflows, scheduled events, role-based security, Mendix Cloud.
