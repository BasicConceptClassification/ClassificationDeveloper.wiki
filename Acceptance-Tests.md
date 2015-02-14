[View most up-to-date version.](https://docs.google.com/a/ualberta.ca/document/d/1cv7ElIwbUjv3Y5witqcd0vr7Wjk2WdewEtjlQ-PKnkE/edit?usp=sharing)
This page will be updated at the very least at the end of a sprint, otherwise as each user story gets completed.

## Table of Contents
- [Installation](Acceptance-Tests#installation)
- [Tests](Acceptance-Tests#tests)
- [Unfinished User Stories](Acceptance-Tests#unfinished-user-stories)

## Installation
#### Pre-deployment
Predeployment, (Sprint 0, 1,) if you wish to run our project you will need to follow the steps below to run our project locally on your computer. Once we have deployment we will provide steps for how you can access our site then. Until then, please follow the steps below to run our project locally on your own computer.

1. Download and install _Visual Studio 2013 Ultimate Edition_. This will allow you to build our project and run it.

1. Download and install _Neo4j Community Edition_. (The free edition essentially.) This is the database that our project will use.

1. Optional: Get some data into your database. At the moment it’s semi-manual for adding data. At the end of Sprint 1 (Feb 13th) it is not necessary to have actual data in your Neo4j database.
    1. Follow the instructions here:  
    https://github.com/BasicConceptClassification/ClassificationDeveloper/tree/master/DummyData

1. Leave Neo4j Community running with the database with data. Anytime the website needs anything from the database, it will require Neo4j to be running.

1. On our project’s github main page:  
https://github.com/BasicConceptClassification/ClassificationDeveloper
You can download our project as a .zip file (the easy way) or you can clone it (if you are familiar with git). Remember where you download our project to.

1. To run our website from Visual Studio 2013:
Open up Visual Studio 2013 Ultimate Edition and select _FILE > Open > Open From Source Control_ and then navigate to where you downloaded our project.

    1. On the right-hand-side (by default) in the _Team Explorer_ there should be two expandable sections: _Project_ and _Solutions_. Open up _Solutions_ and double click on the bolded _BasicConceptsClassification.sln_. This should have Visual Studio start opening the _Solution_, which is basically our project.

    1. Once it has finished loading the _Solution_ (project) click the _Solution Explorer_. The file structure of our project and there should be a list of directories including _BCCApplication_, _BCCLib_, etc. 
Click on _BCCApplication_ so that it is hilighted. Click _FILE > View in Browser (Google Chrome)_ and the project should build and then open a new tab in Google Chrome with our website!

        1. If you wish to use a different browser than Google Chrome, in the top bar there should be a Green Arrow with _Google Chrome_ to the right of it. Click on the tiny drop down arrow to the right of _Google Chrome_ and you should see other browser types listed such as _Internet Explorer_. Selecting a different browser should change the browser name next to the Green Arrow.

## Tests
As we develop how our database is structured, we will have more detailed test cases.

There are automated tests that will be in our Solution (project) in Neo4jTest project (directory). Those can be run by _TEST > Run > All Tests_. The rest of the tests are more manual and can be found below. 

**It is important that Neo4j community is running. Until we can get deployment working it IS ASSUMED that Neo4j Community is running for each of these tests.**

| TestId | T06_01 |
| --- | --- |
| Description | When viewing search results, the user that is searching can click on a search result’s link to go to another page. |
| Setup | Make sure there is some GLAM object/Classifiable in the database with a proper Url. |
| Instructions |<ol><li>Navigate to a search page.</li><li>Enter any acceptable combination of Terms into the search bar.</li><li>Click the button ‘Search’.</li><li>Click on any of the search result urls.</li></ol> |
| Expected Results | A new page should open up where the URL indicated it would go. |

<table>
  <tbody>
    <tr>
      <th align="left">TestId</th>
      <th align="right">T07_01</th> 
    </tr>
    <tr>
      <td align="left">Description</td>
      <td align="left">A Classifier can log into the website.</td>
    </tr>
    <tr>
      <td align="left">Setup</td>
      <td align="left">Ensure the Neo4j database has a known username and password combination.</td>
    </tr>
    <tr>
      <td align="left">Steps</td>
      <td align="left">
        <ol>
          <li>Ensure the current user is logged out.</li>
          <li>Navigate to the Login page.</li>
          <li>Enter in the known username into the Username field.</li>
          <li>Enter the known password into the Password field.</li>
          <li>Click the ‘Login’ button.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td align="left">Expected Results</td>
      <td align="left">Classifier should now be logged in which is indicated at the top of the page, which should say “Hello Username”.</td>
    </tr>
  </tbody>
</table>

## Unfinished User Stories
#### Sprint 1:
R5 will be fully completed in Sprint 2. R5 is untested at the moment since sorting by relevance was not implemented. Once we have a better understanding of relevance, which we have spoken to the client about and has given us some direction and freedom to experiment, then proper test cases will be added.

## Blank table
<table>
  <tbody>
    <tr>
      <th align="left">TestId</th>
      <th align="right">TXX_YY</th> 
    </tr>
    <tr>
      <td aligh="left">Description</td>
      <td aligh="left"></td>
    </tr>
    <tr>
      <td aligh="left">Setup</td>
      <td aligh="left"></td>
    </tr>
    <tr>
      <td aligh="left">Steps</td>
      <td aligh="left"></td>
    </tr>
    <tr>
      <td aligh="left">Expected Results</td>
      <td aligh="left"></td>
    </tr>
  </tbody>
</table>