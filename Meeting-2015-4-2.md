## April 2, 2015 (Extra  Developer Meeting)

- [General Info](Meeting-2015-4-2#general)
- [Agenda](Meeting-2015-4-2#agenda)
- [Minutes](Meeting-2015-4-2#minutes)
- [Tasks](Meeting-2015-4-2#tasks)

### General
**Purpose:** Extra Developer Meeting.

**Date and Time:** April 2, 2015 , CSC 3-50 at 11:00.

**Meeting Time:** 50 minutes.

**Members present:** Brandon, Bronte, Jerry, Kim, Yu.

**Main recorder:** Kim.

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
- Stuff we got working/worked on
    - Classifiable home page has been edited
    - Got password stuffs working
    - Finished the term stuffs
    - Changed coding in the search results
    - Edit classifiable should be fine
    - Site doesn't crash, has error message instead
- Do we still need mockups directory? No.
- Fill in hours 
- Need to get another deployment up soon
- May need to switch up some of the presentations
    - Wed to Fri... does not effect us
    - Should have presentation done for Wed just to be on the safe side
    - Tuesday (have another meeting?), have presentation outline done for sure
    - Go over presentation together (weekend)
- Sunday latest to start video (practice earlier?), have most recent deployment up
    - Show more what the classifier does than the Admin
- Some of our architecture wrong?
    - Add "all" dependencies. Maybe just the main ones.
- Make sure that acceptance tests are up to date (Kim)
- Bronte going to add more data
- Another meeting Monday @ Noon, via Skype/Google Hangouts, if problem email Bronte

### Tasks
- **Brandon:** refactor delTerm or add a new function to remove the term and edit all the classifiables who are affected (conceptstring, status = adminModified), written content, sat night/sun morning, new deployment (email us), reviewing architecture - making sure “all” dependencies are included.
- **Bronte:** adding more data, refactoring unit tests, suggest term thing(?), front end unit testing, adding default users for the basic GLAMs
- **Jerry:** term modifications w/ tree thing, adding terms to a search bar
- **Kim:** suggest term thing, presentation slides (outline, etc), making video, looking over acceptance tests
- **Yu:** delete terms when there are classifiables with those terms in the concept string (use delTerm(?))