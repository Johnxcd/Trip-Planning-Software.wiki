# Sprint 3
Product Goal: **An easy-to-use, mobile, trip-planning application that satisfies a global audience.**

Sprint Goal: Find a place with string values that searches through a database.

Sprint Leader: Tyler Moore

## Definition of Done
* The Increment release for `v3.1` was created as a GitHub Release and deployed on black-bottle under SPRINT.
* The sprint wiki document is updated with planned epics, scrums, metrics, review, retrospective, and design.

## Policies

### Mobile First Design
* Design for mobile, tablet, laptop, and desktop in that order.
* Use ReactStrap for a consistent user experience (no HTML, CSS, style, etc.).
### Clean Code
* Minimize Code Climate technical debt ratio.
* Minimize code smells and duplication.
### Test-Driven Development
* Write the tests before writing the code.
* Maximize coverage.
* Tests are fully automated.
### Processes
* Main is never broken.
* All pull request builds and tests for Main are successful.
* All dependencies are managed using Maven, npm, and WebPack.
* GitHub etiquette is always followed.

## Metrics
These metrics from the burndown chart reflect what was planned at the start and what we completed by the end of the sprint.
* Planned: 5 epics, 56 tasks, 54 story points
* Completed: 3 epics, 30 tasks, 29 story points


## Planned Epics
### Find: protocol
* This is used to obtain a list of geographic locations based on some criteria given to it.
* The client sends an HTTP POST request to the  /api/find restful API endpoint on the server with a find request object in the request body
* This endpoint should only be available if the fins feature is listed in the config response.
* The server responds with a find response object in the response body with a list pf places matching this criteria.
* This find request has 3 separate features associated with it: The find feature is the basic request. The optional type feature adds the ability to narrow the search to one or more types of airport. The optional where feature adds the ability to narrow the search to one or more countries.  
### Find: basic
* Basic interaction with client side UI. Will implement a filter place feature that will be an icon on the row, and add place that searches a database with a minimum of 3 characters and returns found results in rows.
The user would like to find places to visit that match a simple string to add to their trip. This will involve checking user input against a database.And Server side functionality to allow user to query a database.
### Find: random
* The Find Random epic creates client side UI and implementation of a 'Random' feature that will give the user a random list of places. It will return a new random list every time it is selected.

[Find Random Design Elements](https://github.com/CSU-CS-314-Fall-2023/t25/wiki/Find-Random-Design-Elements)
### Find: where
* A feature in the larger Find request. This one adds the ability to narrow a search to one or more countries.
### Find: type
* The Find Type epic will allow the user to narrow the location down by the type of place based on the conveyance they are using which may be an airplane, helicopter, seaplane, or balloon.


## Review
### Epics completed
* Find: protocol
* Find: random
* Find: basic

###  Epics not completed
* Find: there
* Find: type

## Retrospective
### Things that went well
During this sprint, we were able to fix the problems that we were having with the API. This was something we struggled with during the last sprint. Also, we did extensive test coverage to make sure that the code would run smoothly. This is something we said we would do last time, so it's good that we were able to implement that this time. We also were able to refactor our code, to make it smoother and easier to understand.

### Things that we need to improve
We need to improve how we space out the work with the epics. We end up leaving a lot of work for the final week, which causes us to rush the code out, instead of thinking carefully. It also caused us to miss certain epics. Also, while we learnt how to refactor code, we weren't able to refactor all the areas that needed it. This caused some of the code to be repetitive and confusing. Especially the FIND 'where' and 'type', we haven't made any positive progress.

### One thing we will change next time
Next sprint, we will be sure to work on spacing out the work in a way that won't leave most of it to the last minute. Also, we will be sure to implement more tests than this sprint, as well as refactor more of the code. 

## Scrums
Add a new entry for each scrum. List the GitHub #99 task numbers.

### Monday 10/2/23
* Tasks completed: 
* Tasks in progress: 
* Impediments:

### Wednesday 10/4/23
* Tasks completed: #186
* Tasks in progress: #183, #184 #190, #191, #185, #192, #193, #182, #187, #188, #181, #194, #195, #196, #197, #198, #199, #200, #201, #202, #203, #204, #205, #206, #207, #209, #211, #212, #213, #208, #210, #214, #215, #216, #217, #218, #219, #220, #221, #222, #223, #234, #241, #237, #258, #227, #228
* Impediments: Create testing constructor for FindRequest

### Friday 10/6/23
* Tasks completed: #184 
* Tasks in progress: #183, #190, #191, #185, #192, #193, #182, #187, #188, #181, #194, #195, #196, #197, #198, #199, #200, #201, #202, #203, #204, #205, #206, #207, #209, #211, #212, 213, #208, #210, #214, #215, #216, #217, #218, #219, #220, #221, #222, #223, #234, #241, #237, #258, #227, #228
* Impediments: Add FindRequest class and testclass

### Monday 10/9/23
* Tasks completed: #185, #234 
* Tasks in progress: #183, #190, #191, #192, #193, #182, #187, #188, #181, #194, #195, #196, #197, #198, #199, #200, #201, #202, #203, #204, #205, #206, #207, #209, #211, #212, 213, #208, #210, #214, #215, #216, #217, #218, #219, #220, #221, #222, #223, #227, #228, #241, #237, #258
* Impediments: Define FindRequest buildResponse and add Log tracing, added test constructor and getters to FindRequest\

### Wednesday 10/11/23
* Tasks completed: #182, #183, #241, #250, #237
* Tasks in progress: #190, #191, #192,  #193, #187, #188, #181, #194, #195, #196, #197, #198, #199, #200, #201, #202, #203, #204, #205, #206, #207, #209, #211, #212, 213, #208, #210, #214, #215, #216, #217, #218, #219, #220, #221, #222, #223, #227, #228, #258
* Impediments: Add find request schema, added Database.java

### Friday 10/13/23
* Tasks completed: #181, #212, #222, #258
* Tasks in progress: #190, #191, #192, #187, #188, #193, #194, #195, #196, #197, #198, #199, #200, #201, #202, #203, #204, #205, #206, #207, #209, #211, #213, #208, #210, #214, #215, #216, #217, #218, #219, #220, #221, #223, #227, #228
* Impediments: Register find api endpoint in server, Add find there feature, Add "Add Place" to the section bar

### Monday 10/16/23
* Tasks completed: #208
* Tasks in progress: #190, #191, #193, #187, #188, #192, #194, #195, #196, #197, #198, #199, #200, #201, #202, #203, #204, #205, #206, #207, #209, #211, #213, #210, #214, #215, #216, #217, #218, #219, #220, #221, #223, #227, #228
* Impediments: created a search bar

### Wednesday 10/18/23
* Tasks completed: #187, #188
* Tasks in progress: #190, #191, #192, #193, #194, #195, #196, #197, #198, #199, #200, #201, #202, #203, #204, #205, #206, #207, #209, #211, 213, #210, #214, #215, #216, #217, #218, #219, #220, #221, #223, #227, #228
* Impediments: Make FindRequest buildRespose work for empty match parameter, Set a server limit for Find responses

### Friday 10/20/23
* Tasks completed: #192, #193, #210, #213, #218, #227, #228
* Tasks in progress: #190, #191, #194, #195, #196, #197, #198, #199, #200, #201, #202, #203, #204, #205, #206, #207, #209, #211, #214, #215, #216, #217, #219, #220, #221, #223
* Impediments: Add find to supported features in config, Allow client to send an HTTP POST Request to the restfulAPI endpoint, client request search

