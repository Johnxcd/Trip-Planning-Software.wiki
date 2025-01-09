# Sprint 2
Product Goal: **An easy-to-use, mobile, trip-planning application that satisfies a global audience.**

Sprint Goal: **How far is it?**

Sprint Leader: **John Hess**

## Definition of Done
* The Increment release for `v2.x` was created as a GitHub Release and deployed on black-bottle under SPRINT.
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

* Planned: 4 epics, 38 tasks, 38 story points
* Completed: 2 epics, 56 tasks, 43 story points


## Planned Epics
[Distances Class Diagram](https://github.com/CSU-CS-314-Fall-2023/t25/wiki/Distances-Class-Diagram)
### Distances: Protocol
The Distances Protocol Epic creates the server-side implementation of the distances protocol. 

[Distances Protocol Design Elements](https://github.com/CSU-CS-314-Fall-2023/t25/wiki/Distances-Protocol-Design-Element)

### Distances: Itinerary
The Distances Itinerary Epic creates the client-side implementation of the distances protocol. The application client should be able to display the total trip distance with units, display distance for each leg of the trip, and display a cumulative distance throughout each leg of the trip each with appropriate headings.

[Distances Itinerary Design Elements](https://github.com/CSU-CS-314-Fall-2023/t25/wiki/Distances-Itinerary-Design-Elements)

### Distances: Standard Units
The Distances Standard Units Epic allows our users to select from standard units of measurment for the trip calculations. The standard measurements are miles, kilometers, and nautical miles. The units will be displayed on the client for trip calculation, and the appropriate numerical value for the earth's radius for the selected unit should be passed to the server for computing distances.

[Distances Standard Units Design Elements](https://github.com/CSU-CS-314-Fall-2023/t25/wiki/Distances-Standard-Units-Design-Elements)

### Distances: User Defined Units
The Distances User Defined Units Epic allows our users to create their own units for trip calculations. These units should be saved between sessions and displayed along with the standard units for selection.

[Distances User Defined Units Design Elements](https://github.com/CSU-CS-314-Fall-2023/t25/wiki/Distances-User-Defined-Units-Design-Elements)





## Review
### Epics completed
* Distances: Protocol
* Distances: Itinerary


###  Epics not completed
* Distances: User Defined Units
* Distances: Standard Units

## Retrospective
### Things that went well
During this sprint, our team made significant progress in bettering communication among team members. We also successfully familiarized ourselves with our Development Environments, Terminal Git commands, and the Client and Server code of our webapp. 

### Things that we need to improve
We encountered challenges related to useDistance.js and the API throughout the sprint. These issues persisted until the last minute, causing delays and frustrations. Another challenge we faced was that some team members found it challenging to create effective tests. We acknowledge that testing is a crucial aspect of our development process and should be prioritized to ensure the reliability of our code.
### One thing we will change next time
In our upcoming sprints, we see the importance of comprehensive test coverage. To address this, we want to allocate more time and resources to improve our testing practices. This will lead to more reliability and fewer unexpected issues

## Scrums
Add a new entry for each scrum. List the GitHub #99 task numbers.

### Monday 09/11/23
* Tasks completed: 
* Tasks in progress: 79, 78, 77, 76, 75, 74, 73, 80, 81, 82, 83, 86, 71, 70, 72, 69, 84, 68, 85, 67, 66, 65, 64, 87, 88, 89, 90, 91, 92, 93, 94, 96, 97, 95, 98, 99, 100, 101
* Impediments:

### Wednesday 09/13/23
* Tasks completed: 96
* Tasks in progress: 79, 78, 77, 76, 75, 74, 73, 80, 81, 82, 83, 86, 71, 70, 72, 69, 84, 68, 85, 67, 66, 65, 64, 87, 88, 89, 90, 91, 92, 93, 94, 97, 95, 98, 99, 100, 101
* Impediments:

### Friday 09/15/23
* Tasks completed: 64, 102, 103, 66, 104, 88 ,107, 106, 105
* Tasks in progress: 79, 78, 77, 76, 75, 74, 73, 80, 81, 82, 83, 86, 71, 70, 72, 69, 84, 68, 85, 67, 65, 87, 89, 90, 91, 92, 93, 94, 97, 95, 98, 99, 100, 101, 109, 108, 110
* Impediments: GreatCircleDistance, and its Test class, imported distance request schemas, imported JSON schema

### Monday 09/18/23
* Tasks completed: 67, 87, 94, 95, 108, 109, 122, 123
* Tasks in progress: 79, 78, 77, 76, 75, 74, 73, 80, 81, 82, 83, 86, 71, 70, 69, 84, 85, 89, 91, 97, 98, 100, 101, 110, 123, 122
* Impediments: DistanceRequest build response works for a place, place array completed, place object completed. Distance class with total completed. test cases created for earch test class

### Wednesday 09/20/23
* Tasks completed: 134, 111, 105, 91, 90, 84, 72, 69, 110
* Tasks in progress: 79, 78, 77, 76, 75, 74, 73, 80, 81, 82, 83, 86, 71, 70, 85, 89, 97, 98, 100, 101
* Impediments: GreatCircleDistanmce and its test class implemented with tests, fixes with postman and DistanceRequest- BuildResponbse

### Friday 09/22/23
* Tasks completed:  85, 89, 97, 98
* Tasks in progress: 79, 78, 77, 76, 75, 74, 73, 80, 81, 82, 83, 86, 71, 70, 100, 101
* Impediments: Make DistanceRequest-buildResponse work for separate locations, Fixed Value Test Case, set up and test MicroServer, and Create a private constructor for GreatCircleDistance class

### Monday 09/25/23
* Tasks completed: 153
* Tasks in progress: 79, 78, 77, 76, 75, 74, 73, 81, 71, 70, 86, 89, 98, 100, 101
* Impediments: Add Distances.js

### Wednesday 09/27/23
* Tasks completed: 82, 71, 70, 100, 173, 172, 171, 169, 167, 157, 83
* Tasks in progress: 79, 78, 77, 76, 75, 74, 73, 81, 101
* Impediments: Pass earth radius, Display the total distance and units, Client-side implementation of the protocol, Vary the geographic locations and earth radius, Update Leg.js Itinerary.js, and useDistances, add fixes and units, 

