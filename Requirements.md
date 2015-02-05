TO view the most current version, 
[click here.](https://docs.google.com/a/ualberta.ca/document/d/1ukf7C3I1fp7YN2mwvbXvLp4cglpzJWSX1PBGZFMcEGI/edit?usp=sharing)
Otherwise, this page will be updated at the very least at the end of each sprint, ideally once a week at the end of a week or more often.

## Requirements for The Basic Concept Classification

### Project Overview
Galleries, Libraries, Archives and Museums (GLAMs) around the world have databases that are ineffective to search through due to isolated systems and a non-uniform vocabulary. **_Basic Concepts Classification_** hopes to address both these problems with an accessible, web-based platform for classification and search of the collections of GLAMs around the world. With this system, curators from different institutions will be able to add items efficiently to a shared database, and general users will be able to search through the database with an easy-to-use interface. The controlled vocabulary used in classifying GLAM objects will be easily navigated and learned, and the system will have the ability to expand as more institutions adopt it. 


### Product Backlog  
Each user story is labeled as either High, Medium, or Low priority as H, M, L. These priority labels are then followed by the User Stories' Effort Estimate (1 point = 1 working day).  

1. **H**: _3_: As a general user, I want to use my web browser to search for items that can be found in art galleries, libraries, archives and museums on one website.
2. **H**: _1_: As a general user, I want to be able to search without needing to be logged in.
3. **H**: _2_: As a general user, I want to be able to search for items by provided terms.
4. **L**: _2_: As a general user, I want to use a thesaurus when searching so that I can find the correct term to make my search more accurate.
5. **M**: _1_: As a general user, when searching, I want a list of possible results sorted by relevance.
6. **M**: _1_: As a general user when viewing the search results, I would like to follow a link to find more information about the item.
7. **H**: _1_: As a classifier, I want to be able to log in.
8. **H**: _1_: As a classifier, I want to be able to search like a general user even while logged in.
9. **H**: _3_: As a classifier, I want to classify items found in art galleries, libraries, archives and museums using one website.
10. **H**: _2_: As a classifier, I want to be able to classify items using one classification scheme.
11. **M**: _1_: As a classifier, I want to be able to classify items using terms from a collection of allowed terms.
12. **H**: _1_: As a classifier, I want to add new items from art galleries, libraries, archives and museums to the website so they can be classified.
13. **L**: _1_: As a classifier, I want to suggest new terms to be used when classifying.
14. **L**: _1_: As a classifier, when adding a new item it does not have to be classified.
15. **M**: _2_: As an administrator of the website, I want to use my web browser to manage the terms used when classifying items.
16. **L**: _1_: As an administrator, I want to approve new terms that a classifier may suggest to use when classifying an item.
17. **L**: _1_: As an administrator, I want to reject new terms that a classifier may suggest.
18. **L**: _2_: An an administrator, I want to update the thesaurus by a click of a button on the website which will go to our sources and add/update to our thesaurus..
19. **M**: _1_: As an administer, I want to be able to remove an item from the website.
20. **H**: _1_: As an administer, I want to create new accounts for classifiers to log in to.
21. **L**: _1_: As a want to be classifier, I want to be able to contact the administer easily to get access to classify items.
22. **L**: _1_: As a classifier, I want to chose to add new items to classify or classify items that need to be classified.
23. **H**: _2_: As a general user, I want to swap the search terms around to get different search results.
24. **L**: _1_: As a classifer when I am suggesting a new term, I want to include a reason as to why the suggested term should be added to the Classification.


### Planning
For each sprint we've given a brief summary of the functionality we plan to release along with the corresponding user stories.
- Sprint 0 (Jan 30)
   - Website mockups for our client.
   - User Stories: None
- Sprint 1 (Feb 13)
   - Functionality: Able to login and search for dummy items from our database.
   - User Stories: 5, 6, 7, 8
- Sprint 2 (Feb 27)
   - Functionality: Be able to search by terms only in the classification. Administrator can create and delete accounts of classifiers.
   - User Stories: 1, 2, 3, 20, 23
- Sprint 3 (Mar 13)
   - Functionality: Classifiers are able to add and classify by controlled vocabulary to the database. Administrator is able to browse the controlled vocabulary.
   - User Stories: 9, 10, 11, 12, 15 (partial)
- Sprint 4 (Mar 27)
   - Functionality: Classifiers can add new items to the database that are not yet classified. Normal users can send a request to have an account to classify items as well.
   - User Stories: 14, 15 (finish), 19, 21
- Sprint 5 (Apr 10)
   - Functionality: Searching using the thesaurus to use correct terms. Classifiers can view items not classified so they can classify them. Classifiers can suggest new classification terms. Administrator can update the thesaurus.
   - User Stories: 4, 13, 16, 17, 18, 22, 24

![](https://github.com/BasicConceptClassification/ClassificationDeveloper/blob/master/wiki/story_map.png)

### Storyboarding
Below we have mockups of most of the pages created through lumzy (see References). Order of pages will go from a general user, to a classifier and finally to an administrator. If a link or menu item is in brackets, that means it will only appear if the current User has permission (classifier, administrator). 

**Splash/Home page**. Any user can learn more about BCC and how it's used or they can view the current terms in the BCC. They can also search straight from the main page. Any curators or other types of users who have permission to log into the website can access the login page as well.  
[[images/mockups/splash_page.jpg]]

**Searching Aid (Name undecided)**. Any user can search from the search bar, or they can go to a special page that will help them search through the BCC. Users will be able to add any term they want from BCC below or remove a term from the search bar. The order of terms will generate different results, so Users can also Swap the order of the terms. By using a combination of terms, they can search for GLAM objects.  
[[images/mockups/search_aid.jpg]]

**Search Results**. Sorted by relevance - of most terms that match the search. Each search result has a name, its concept string and the link to the website of the GLAM that currently holds that search result item.  
[[images/mockups/search_res.jpg]]

**The Classification**. Any User can access this page and see the current terms in the Classification. If the User is a Classifier then they can suggest a term from this page.  
[[images/mockups/bcc.jpg]]

**Contact Us**. Contact information. 
[[images/mockups/contact_us.jpg]]

**Log in/Out**. The login screen is below, and if you hit the log out button, you go back to the splash page. Once a Classifier logs in, they go to their own splash page.  
[[images/mockups/login.jpg]]

**Classifier Splash Page**. Classifiers can search straight from this page just like the General User's splash Home page. In addition, they can classify GLAM objects from the list below that have not been classified yet, or they can add their own GLAM object and classify that.   
[[images/mockups/classification_splash.jpg]]

**Adding/Classifying a GLAM object**. Each GLAM object needs a name. It can be classified by the terms shown in the list below. If a term that the classifier wishes to use is not in the list, they can suggest a new one.  
[[images/mockups/adding.jpg]]

[Click here to view the high level user interaction diagram](https://github.com/BasicConceptClassification/ClassificationDeveloper/wiki/images/requirements/h-l-u-d.jpg)

### Project Glossary
**BCC** - Basic Concepts Classification - Also known as the Classification.

**Classify**: An action in which a Classifier can do to attach/label terms to a GLAM object. 

**Classifiers**: Curators, librarians, archivers and others who have permission to classify GLAM objects by preset terms.

**Concept strings/Subject Chains**: Is composed of terms that takes the form of (noun)(verb)(noun object). Concept strings are used to classify GLAM objects. For example, a Beaker would have a concept sting of (wide)(glass)(with)(pouring)(lip).

**Controlled Vocabulary**: The collection or set of terms that are allowed to be used when classifying a GLAM object.

**GLAM** - galleries, libraries, archives and museums

**GLAM Objects/Classifiables**: Are items found in GLAM that can be classified using the BCC. This mainly includes archival documents, museum artifacts, and works of art. Eventually, journal articles and books will be included as well.

**Terms** - Are used to classify GLAM objects.


### Resources
Any useful informational resources or links to other similar products that we reference in the scope of this project. 

[Basic Concepts Classification](https://sites.google.com/a/ualberta.ca/rick-szostak/research/basic-concepts-classification-web-version-2013): documentation on the Classification scheme used for GLAM objects.  
[Sample BCC](https://sites.google.com/a/ualberta.ca/rick-szostak/publications/appendix-to-employing-a-synthetic-approach-to-subject-classification-across-glam/archaeology-object-name-list-used-by-the-us-national-parks-service): sample items classified using the Classification.  
[Dia](http://dia-installer.de/): used for high-level user-interaction diagram.  
[Lumzy](http://lumzy.com/): used for mockups.