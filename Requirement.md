Based on the information found here: 
https://eclass.srv.ualberta.ca/mod/page/view.php?id=1117658

May want to put in our repository as wiki pages. This way it’s grouped together with our code. Keep here for now?

Italics means added to documentation below. 

# Requirements
-	being able to search for a particular object (Classifiable) using string speak
-	how to break up strings into searchables
-	searches through tags?
-	nested maps? a.k.a objects nested in a tree under Subject Chains
-	make sure to extract words such as the, of, ect.
-	searching available for everyone, editing pages limited to login
-	adding/removing/editing limited
-	ask Rick about removability (was it discussed?) if only limited to admin or can a classifier do that?
-	available on the internet (working website)
-	ease of use for everyone
-	searches fast (code efficiently, try to test different search algorithms)
-	extendable (make sure good comments in code and clean code)
-	include pictures? currently just text, does it link to website of museum ect.
-	for the time being, have links to other sites. Will see if there is a particular GLAM that we can get other data from for further testing
-	predefined list of terms
-	allow new terms to be added (limited to Rick/admin ect.)

# User Story 

1.	Search for a Glam Object
2.	Set searchable terms (Predefine a list of terms)
3.	Add/Edit a Glam Object (as Curator)
4.	Create and Login to a Curator account
 

Requirements for The Basic Concept Classification
(Better title?)
Project Overview
The overall problem we plan to address from the project proposal...
The main functionality we aim to provide...
The main type of users that will use our software will be…
The operational context in which the system is to be embedded….(does this mean on the web/using a web browser to view it?)

# Product Backlog  
(User Stories - decide on a format. 
Must also have effort estimation - amount of effort - required to complete each one.
Order doesn’t matter here - but maybe try to organize by roles for now. Generally first, then more specific. Numbered list - that way we can refer to them easily in other parts.)

1.	"As a <role>, I want <goal/desire> so that<benefit>" [Effort Estimation here?]
2.	"As a <role>, I want <goal/desire>” [Effort Estimation here?]
3.	As a general user, I want to use my web browser to search for items that can be found in art galleries, libraries, archives and museums on one website.
4.	As a general user, I want to be able to search without needing to be logged in.
5.	As a general user, I want to be able to search for items using normal sentences or by provided terms.
a.	how to break up a string into search terms - natural language parsing?
b.	search by “terms” or “tags”
c.	nested maps? a.k.a objects nested in a tree under Subject Chains
i.	make sure to extract words such as the, of, etc.
6.	As a general user, I want to use a thesaurus when searching so that I can find the correct item with the correct term.
7.	As a general user, when viewing item information, I want to find related items through common terms that described the item.
a.	better way of phrasing; the concept string used to classify it should link to something? There was a mention of item interconnectability, but nothing concrete I don’t recall.
8.	As a general user when viewing item information, I would like to follow a link to find more information about the item.
9.	As a classifier, I want to be able to log in so that I can classify items.
10.	As a classifier, I want to be able to search like a general user even while logged in.
11.	As a classifier, I want to classify items found in art galleries, libraries, archives and museums using one website.
12.	As a classifier, I want to be able to classify items using one classification scheme.
13.	As a classifier, I want to be able to classify items using terms from a collection of allowed terms.
14.	As a classifier, I want to add new items from art galleries, libraries, archives and museums to the website so they can be classified.
15.	As an administrator of the website, I want to use my web browser to manage the terms used when classifying items.
16.	As an administrator, I want to approve new terms that a classifier may suggust to use when classifying an item.
17.	As an administrator, I want to reject new terms that a classifier may suggest.
18.	An an administrator, I want to update the thesaurus periodically.
a.	how? frequency? automated?
19.	As SOME ROLE, I want to be able to remove an item from the website.
a.	even a requirement?
20.	As SOME ROLE (admin?), I want to create new accounts for classifiers to log in to.
a.	if the classifier requests for an account, could become hectic - random people could ask. Might be better to leave it as an email to the admin?

# Planning
(Release plan - using bullets or using paragraphs?)

●	Sprint 0 (Jan 30)

○	Be able to access basic data from our server on a web browser.

○	User Stories:

●	Sprint 1 (Feb 13)

○	User Stories:

●	Sprint 2 (Feb 27)

●	Sprint 3 (Mar 13)

●	Sprint 4 (Mar 27)

●	Sprint 5 (Apr 10)

(Also require a story map; graphical if a product backlog.)

(At the end of each each sprint, need to do an iteration planning. Must show progress in tackling the backlog somehow?)

# Storyboarding
(Sketches/wireframes of a few key screens to give the overall look and feel of the application. Should also include a high-level user-interaction design.)

# Project Glossary
(**from client**, any terms not relating to programming and such things. Format not set)
**BCC** - Basic Concepts Classification - also known as the Classification.
**Classify** - an action in which a Classifier can do to attach/label terms to a GLAM object. 
**Classifiers** - Curators, librarians, archivers and others who have permission to classify GLAM objects by preset terms.
**Concept strings/Subject Chains**: Is composed of terms that takes the form of (noun)(verb)(noun object). Concept strings are used to classify GLAM objects. For example, a Beaker would have a concept sting of (wide)(glass)(with)(pouring)(lip).
**GLAM** - galleries, libraries, archives and museums
**GLAM Objects/Classifiables**: Are items found in GLAM that can be classified using the BCC. This mainly includes archival documents, museum artifacts, and works of art.
Terms - Are used to classify GLAM objects.




Resources
(useful informational resources or links to other similar products that we reference.
Put a link and brief description?)
Basic Concepts Classification - 
Sample BCC
