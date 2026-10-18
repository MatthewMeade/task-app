<!-- A _very_ rough scratchpad to write down goals / ideas to sort through later
    and document as ADRs, milestones, requirements etc-->

A collaborative task planning app

The core idea is a productivity software where you have a task, and the task has a due date or frequency it has to be completed by (daily, every n days)


# Data Model / Product Features

## Tasks - the core data type

Overall the tasks will use an event sourcing / temporal state data model.

Then when you complete the task, that completion gets logged. 

Eg: The current state of the task, due, overdue, good comes from if last complete + interval < now. 

You can edit the required interval, say from weekly to daily. That won't impact any historical view looking back, since those tasks were originally completed on time not days overdue 

Anything that impacts the schedule is event sourced, static state isn't
- Not event sourced: Title, description
- Event sourced: Schedule / due dates
    - Anything that would impact the state over time, EG I need to know on last tuesday the task was due and not it's good since I changed it to only be required monthly. Changing it to monthly doesn't mean it was retroactively made not overdue last week (unless I decide that by specifying when the edit applies)

Of course one off tasks too

So when building a historical view of performance completing tasks, you can 'walk' the calendar to rebuild the original state

I'd like the data model to be flexible for tasks
- Custom fields? Eg let users create a jira-like setup where you can have a status field or something
    - Free text, select, etc
- Define color, styling, customization of a task
- Parent/child relationship for tasks and subtasks
- Other organization methods?
   - Tags, types
   - Eg some tasks are chores, some are habits, some are todo lists

- When multiple people are on a workspace, assign owners. They can be assigned permanently, or for repeating tasks the owner can be reset after completing. 

- Time tracking? Maybe a todo -> in progress -> done tracking system, it'll default to the time in progress and they can manually edit the time worked. Maybe this can be generalized to a `time in x state` calculation

History is re-writable. users can log completing tasks now, or pick a date/time. Also edit or delete entries after


### Performance
- We can pre-compute the rollups and historical view for tasks
- Fetch the pre-computed data, event based architecture causes re-compute on whatever action invalidates the cache
- Only need to re-calculate data _after_ the related event


## Scopes

We will have workspaces that scope the app. 

Organizations manage workspaces (eg this is where billing would happen). For simplicity the "Organization" pov is only enabled when requested eg for a company. At a personal level the organization concept will still be applied on the backend, but it'll be framed as "My workspaces" vs "Organization"

Users can belong to many workspaces, including workspaces across multiple organizations. Users can be assigned as admins on an org and inherit all ownership roles for the org. For personal accounts, it stays on a workspace level but billing can only be managed by the owner user. 

## Storage

- No offline client support with data syncing or anything like that, the app will require internet to use
- For now, very complex and not an area I'm interested in

## Automations and Integrations
- Extending the event based architecture to external event sources and destination
- API / webhooks for triggering actions, eg let a user programatically create tasks
    - Incoming and outgoing webhooks
- IFTT integration? n8n? 
- Let users create custom automations in-app? Not sure on the use case here yet but it seems cook

## Views
- Custom dashboards that can show tasks. Rollups of what's good/due/overdue filtered by tag, scope, etc. 
- Charts, list view, etc
- Sensible default dashboards with filter options, or fully custom dashboards
- Assigned to me, #chores, #matthew-habits, etc


## Other notes
- Deep links, navigate directly to a given page / state
- Should be flexiable to the users needs, as complex or as simple as needed
- Timezones and DST, timezone setting on the workspace level settings? 
- Users own their data. Export, import, or scrub (GDPR) their data


## Notification
- In-app and email notification system
- Digests, summaries in emails
- Tasks overdue, etc
- Transactional emails
- Good notification settings
- pingram.io? 



# Tech Stack

This will be a fullstack typescript app, with postgresql as the DB

## Frontend

The frontend will a react/vite SPA app
- Fully client side, no SSR or server components etc
    - Needs decision: Leaning away from nextjs, complexity not worth it since we're not doing backend-for-frontned?
- Components and Styling
    - Shadcn ui components
    - tailwind styling
    - Tanstack UI/UX libraries
        - Table, charts, form, Virtual, Pacer, Hotkeys
- TanStack Data and State
    - Tanstack router for navigation
    - Tanstack Query / Tanstack DB for data fetching and state management
    - Tanstack Store for state management, local and central state (that isn't DB data)
    - Real time updates across users/browsers would be really nice to have. Some kind of event driven updates
- Overall the UX is a big thing here, I'd like it to be fast and snappy. Hotkeys, caching / pre-fetching, etc

## Backend

NestJS typescript backend
- Follow NestJS best Practices
   - IoC, modular monolith, validation, etc
- Event based architecture. Events, queues, listeners
   - Very nice to have: Scalability where event listeners and queue workers are on different nodes
- Passport for authentication, magic links
- Drizzle ORM
    - On the fence about this, I prefer closer to SQL but I do want to be more familiar with the more popular JS ORMS. Not married to drizzle
- Authorization using nestjs authorization
    - I'd like a complex permissions model here. Of course the user needs to be on the workspace, but could we incorporate permissions on narrower scopes too? What would be the use case here? Custom user defined roles for orgs? 


## Observability and Analytics

Full modern observability stack
- Distributed tracing, wide event logs (loggingsucks.com). E2E tracing from frontend to the backend and DB, downstream services, etc
- PostHog
   - Product Analyitics
   - Feature Flags
   - Errors and session replay
   - Initial otel tracing destination? Before moving to something better
- OpenTelemetry based tracing
    - Custom aggregator for tail sampling, etc
    - Easily swap out destination for expiramenting (HoneyComb, DataDog, etc) no vendor lock in
- Including infra metrics, queue time, job monitoring, etc



## CI/CD Deployment + Devops

- Eventually, deployed to a K8s cluster.
- IAC as much as possible
    - How to handle external services eg posthog
- Deployment pipelines for pushing changes
- Staging and prod environments
- Run test suite automatically

- Deployable to a local server as the staging env?
- Cloud provider agnostic? 

- Backups, etc

### Testing
- E2E, unit, and integration tests
- TDD where viable? 


### Scaling
- Load testing to verify how many users it can scale to would be extremely cool
- Chaos testing?
    - Redundant AZs expecially for DBs, etc
    - Maybe too expensive for hobby project? Need to keep cost down







# Non functional requirements
- It should be really easy to quickly add and configure tasks
- Simple interaction, "feels as easy as a markdown file" is something I've been thinking about
    - I like how some apps have a free text field with syntax for fields like `Laundry #todo daily`
    - I think parsing libraries exist for this? 
- Hotkeys
- Live updates, fast loading


# AI

How can we incorporate AI? 

## Helper Agent
An AI assistant using the architecture I developed here: https://github.com/MatthewMeade/SocialMediaAIAssistant
- Specific tech to be worked out later, but I do like the zero trust app-integration approach I did here

The AI could help you plan or create tasks. "Help me break down this task into chunks", "I have 10 minutes what tasks can I check off quickly "

A really nice thing would be how to make the agent proactive, suggest actions insights etc without being asked. 

Need to keep cost under control. 


## Jev
The Hot new thing now is decision models, like jev. Classifying, decision making, etc. Would be cool to include this somehow


# Use cases
- Household chores. Bathroom needs to be cleaned three times a week, subtasks like cleaning toilet or shower. Assign partner to toilet duty this week
- Habit tracking. Go to the gym three times a week, emphasis on "X DAYS OVERDUE" to 'shame' me into going. 
    - Could we add a 'don't do' into the model somehow? Eg days since last smoked or ate junk food
- Project management. Jira with repeating events, eg create a task to update docs monthly, weekly check to scan for vunerabilities, etc. With normal single task jira type work like milestone / sprint / story tracking. 


# Pricing model
- Real world means billing, again even if the hobby project has no real users
- Org level features an addon? Advanced permissions, etc
- No per-user billing. Per workspace? 
- Limited to one free workspace per user?
    - Can people be added to free workspaces? Would like to make collaboration a core feature even for free users though, hmm
- AI Features an addon? 


# Product POV / moat
- How to be not just another TODO app