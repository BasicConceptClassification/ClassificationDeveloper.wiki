## April 2, 2015 (Extra  Developer Meeting)

- [General Info](Meeting-2015-4-2#general)
- [Agenda](Meeting-2015-4-2#agenda)
- [Minutes](Meeting-2015-4-2#minutes)
- [Tasks](Meeting-2015-4-2#tasks)

### General
**Purpose:** Extra Developer Meeting.

**Date and Time:** April 2, 2015 , CSC 3-50 at 11:00.

**Meeting Time:**

**Members present:** 

**Main recorder:**

### Agenda
- Fixes: editClassifiable.aspx
    - Unclassifiables need to print the name not the ID
    - needs input checking
    - needs feedback about what was done (notify user - edit successful or not?)
    - lists should not duplicate upon button click
    - footer should be in the footer...?
- Fixes: adminpage (modify controlled vocabulary)
    - adminpage: need to refresh page to see updated terms/tree/Controlled Vocab
    - delete term??? And affecting classifiables? When is this happening?
- Status: tree/terms/Controlled Vocab 
    - main features? (add, delete, etc)
    - dynamic loading?
- Status: suggest term
    - admin BCC account?
    - work plan?
- Status: Modifying content on pages
    - work plan?
- Fixes: Sometimes concept strings are displayed in reverse order. [Bronte]
- A to be classifier can leave their email to want to become a classifier by registering...but then what?
    - edit all users page? Be able to make them classifiers? (and vice versa?)
- Do we want admin to get notifications? (if yes, then needs to be added to graph DB).
- Create default uses for the GLAMs we already have?
- remove mockups, modify dummydata to have starting data.
- Refactor: terms have id, lower
    - Brandon, do you use any of these in your term modification queries? If not, they are not needed anymore, I don't think. rawTerm can acta as an id, and lower was just for merging the test set originally.
- Refactor: Classifier so that it needs email and username as well, not just GLAM?
- deployment plan (friday/sat???)
- meet up over weekend(?) to work on presentation (sun/mon?)
- cleanup backend tests
    - should create some initial data because...yeah.
    - all tests should pass, based on the initial data.
- explore front end tests

### Minutes

### Tasks