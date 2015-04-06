## April 6, 2015 (Extra  Developer Meeting)

- [General Info](Meeting-2015-4-6#general)
- [Agenda](Meeting-2015-4-6#agenda)
- [Minutes](Meeting-2015-4-6#minutes)
- [Tasks](Meeting-2015-4-6#tasks)

### General
**Purpose:** Extra Developer Meeting.

**Date and Time:** April 6, 2015, Google Hangouts!

**Meeting Time:** 50 min.

**Members present:** Brandon, Bronte, Jerry, Yu.

**Main recorder:** Bronte

### Agenda
- Review what's been done by everyone
    - how does the AdminPage Tree work? Tried adding to it but it shows a fail message? And the added term doesn't show up unless the page is refreshed. Does moving a term get saved?
        - If some of the controls are wonky, maybe we could have the old controls....? Just in case?
        - Will delete be able to show all the classifiables affected before it deletes? (Can it show up in the dialog box?) 
        - can the tree be dynamically loaded? (See other pages for examples)
- Outstanding issues?:
    - Remove term and affecting classifiables??? Needs to be done **soon**.
    - Still want to drag and drop or leave with what we have
    - Test clean ups
- client items:
    - edit should be fixed now
    - Modify content: Home and Contact pages. "Any page would be useful".
    - add the eight examples of GLAM Objects to DB and put on Classification Page
        - if we can take the site down for syncing, then maybe Bronte should get around to adding those datasets
            - default users for the 3 GLAMs on SQL side
            - Ach-w/e GLAM
            - GLAM Objects the client wanted for examples
            - fix those GLAM Objects that didn't have their terms deleted properly
    - term deletion affects the Classifiable's concept string?
- misc:
    - email password should be changed and kept hidden
- Hours!
- Presentation work!
    - slides
    - video progress and script (also any updates acceptance tests...?)
    - can it be done for Wednesday?

### Minutes
- Discussed the above. Made tasks below.
- worked on lessons learned slides

### Tasks
- Brandon: Modifying content try home and contact us, maybe other pages.
- Brandon: Look at delTerm or whatever, making sure that stuff is working on the frontend.
- Bronte: Add new data to DB as client requested.
- Jerry: Load entire tree on AdminPage. Also, fix errors with add, and make sure the tree is updated "automatically" rather than on refresh.
- Jerry: Terms to search bar tomorrow
- Yu: Work with Brandon on delTerm?
- ???: Admin email stuff should be more secure!
- Everyone: Add your lessons learned! (If you haven't already)