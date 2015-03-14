## March 6, 2015 (Bi-Weekly Developer Meeting)

- [General Info](Meeting-2015-3-6#general)
- [Agenda](Meeting-2015-3-6#agenda)
- [Minutes](Meeting-2015-3-6#minutes)
- [Tasks](Meeting-2015-3-6#tasks)

### General
**Purpose:** Developer Meeting.

**Date and Time:** March 6, 2015, CSC 3-50 at 12:00.

**Meeting Time:** 60min

**Members present:** Brandon, Bronte, Jerry, Kim, Yu

**Main recorder:** Kim

### Agenda
- Fill in your sprint hours
- Where are we at?
    - Adding a Classifiable
    - Fixing up DB data
    - Modifying the controlled Vocabulary
    - Deployment
    - When creating a new classifier/user, are they added to the graph db/connected to a GLAM...? (Related to adding a classifiable - must be tied to a classifier/GLAM).
        - Sample users for items already classified? Both in the SQL and GraphDB end (might be more important for next sprint).
- Review "future tasks" and discuss/assign
- Do we need an extra work session meeting next week?

### Minutes
- number of nodes affected returned (deleting nodes for notification)
- admiring c#
- admiring google's dynamic charts
- a classifiable should be able to have same names outside of classifier
    - e.g. museum A has object named A, museum B has object named A
    - museum A cannot have two objects named A
    - make id a combination of [glam]_[name] to check unique name under a glam
- Add and move section done soon (Jerry)
    - make sure to let Yu know when its done
- make sure there is a plan for migration
    - need to make sure that it is set up for demo for client
- set up sample users (middle of next week deadline)
- sorting by relevance (try different things to see if it works better with slightly different results) --> Yu still wants to work on it...
- Assign spelling checker to someone (Kim)
- TA brought up minor issue with last submission
    - need to double check submission .pdfs in the future
- want the acceptance tests in sprint 4
- need to ask if we still need to post to wiki

### Tasks
- **Brandon:** Move should be done Sunday, work on deployment, users being added to Graphdb?
- **Bronte:** Fix up add query to look for uniqueness
- **Jerry:** Working on Adding and Moving pages/sections **tonight**. Let Yu know when done making those pages/sections Work on swapping during sprint afterwards
- **Kim:** Buttons or something on classifying page
- **Yu:** Deciding what tasks to give to Bronte to help with workload tonight 