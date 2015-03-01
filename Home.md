### Dispatch
Inspired by the Facebook Flux architecture this handles the wiring of command targets, and event listeners.

**NOTE:** Audit, and Notification are the only included projects that are complex enough to require a strategy for persistence. They are special in that they listen on all events and will likely have entire subsystems designed around them. (i.e - Notification could have queues, and fail over, and a variety of external hooks. Audit would likely need to fit into an over arching logging system or strategy). 

Attempts are made to follow the guidance: _"If you can get away with just using CRUD, then great. Otherwise use CQRS. In either case have the events sourced through a dispatcher."_ - Me, 2015

### Audit (Depends on Dispatch and requires a data strategy for persistence.)
Can be configured via Audit Levels. For example the 'All' level will register a callback for all available publications. When in this state all actions from the other modules will be logged. (The actual audit action will be ignored to prevent looping). This project takes the place of traditional logging. Going to take a leap here and say that no one reads logs and when it comes to trouble shooting there are only helpful in the total absence of any other approach [IMHO]. Please see the web project for an example of error handling, reporting, and troubleshooting.

### Notification (Depends on Dispatch and requires a data strategy for persistence.)
Much like auditing this will register itself with all known publishers. It will keep a queue of all actions which have occurred during a session. It will persist a backlog of messages to users who subscribed to various events.

### Data (Used in combination with Dipatch to define the behavior of Audit, Logging, and Notification)
Generic repository with two baked in strategies: File and EF.

### Email (Only requires Request wrappers to be placed in the mediator to be used as command targets)
A thin wrapper for the System.Net.Mail namespace. Functionality may expand in the future.

### Io (Only requires Request wrappers to be placed in the mediator to be used as command targets)
I thin wrapper for the File namespace.

### Localization (Can be sourced from a data strategy. Simply enough to controlled via simple commands and listeners)