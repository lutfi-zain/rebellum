# Product brief: work-tracking capacity (first job)

This brief uses only the decisions recorded for this job. Anything not decided is marked **Assumption**.

## First users and the problem

The first users of this job are project managers Kevin and Agustinus.

They cannot see mandays spent versus mandays left. They ask the scrum master, who uses scattered Google Sheets and Notion. The scrum master counts only in-progress and todo work, and leaves out backlog and blockers. The total is often wrong. Developers then work overtime.

**Assumption:** The PIC for the current count is the scrum master, because the project managers ask the scrum master for the numbers.

**Assumption:** Other people named in the original request (product manager, scrum master, developer, and AI agents) are not first users of this job.

## Done when (first version)

The first version is done when Kevin and Agustinus can see remaining team capacity and still add more estimated work, with a warning if a new estimate would exceed capacity. They are warned, not blocked.

The same screen shows hours already burned and remaining capacity.

Team capacity across every project is the number that decides whether to stop adding work. Project mandays stay visible beside it.

## Capacity and burn

- Planning uses fixed manday capacity. Burning uses actual logged hours.
- Capacity is Monday to Friday, excluding public holidays (libur), cuti bersama, and employee leave.
- The person taking leave submits it. The project manager approves it. Pending leave still counts as available capacity. Capacity drops only after approval.
- An estimate reduces planned capacity as soon as it is filled in, including backlog. Unestimated backlog stays out until someone enters mandays.
- A blocker changes remaining capacity only when someone raises that task's manday estimate.
- Logged hours burn both the task estimate and the person's remaining capacity.
- Once a day has passed with no logged hours, capacity burns at the planned amount. When real hours are logged later, the burn corrects to the actual hours.

**Assumption:** How many hours make one manday is not decided.

**Assumption:** Who maintains the calendar of libur and cuti bersama is not decided.

**Assumption:** How leave is recorded beyond submit-then-approve is not decided.

**Assumption:** The planned amount used for a day with no logged hours is not defined beyond "the planned amount."

**Assumption:** How a person's remaining capacity is calculated, including across projects, is not decided beyond the rules above.

## Estimates, hours, and access

- Anyone can change a manday estimate. Every change keeps a history like Jira. The new estimate counts immediately.
- Anyone can log hours, and hours can be filled in later with no deadline.
- Anyone can manage the timeline. Role-based access is out of this phase.

**Assumption:** "Anyone" means anyone using this first version; named roles and permissions are not decided for this phase.

**Assumption:** What "manage the timeline" includes, beyond the capacity and estimate rules above, is not decided.

**Assumption:** Estimate units other than mandays, and hour-logging fields beyond hours, are not decided.

## Later scope (not this first job)

The original request also named:

- product manager, scrum master, developer, and AI agents
- a configurable hierarchy defaulting to Workspace, Project, Epic, Story, Subtask
- configurable workflow status and custom fields with inheritance

Those are later scope, not this first job.

**Assumption:** The first version still needs some way to attach estimates, hours, and projects, but the shape of that structure is not decided for this job.

## Open items

The user asked to stop further interview questions. Open items stay assumptions, as marked above.
