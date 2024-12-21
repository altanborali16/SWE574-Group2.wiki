* NB : name for the .md file in the reports folder: <GROUP_NO>Final-Project-Report.md (

# SWE 574.01 Autumn 2024,  Final Project Report, Group 2

**Submission date**: December 22, 2024  

**Course name**: Software Development as a Team, SWE 574.01  

**Project name**: Community Web Application

**Group 2 members**:     

ALİ ŞER GÖK    
ALTAN BORALI  
EFE GÖÇMEN  
FERİDUN BERK AKYOL  
İSMAİL ENES AKKAL  
YANA KRASOVSKA  

**Git repository**: https://github.com/altanborali16/SWE574-Group2  

**Git tag version**:  TO BE ADDED LATER  

**Deployment URL**: http://3.82.136.134:3000 

## Table of Contents
[Honor code](https://github.com/altanborali16/SWE574-Group2/wiki/Final-Project-Report#honor-code-declaration)  
[Overview](https://github.com/altanborali16/SWE574-Group2/wiki/Final-Project-Report#overview)  
[Deliverables](https://github.com/altanborali16/SWE574-Group2/wiki/Final-Project-Report#deliverables)  
[References](https://github.com/altanborali16/SWE574-Group2/wiki/Final-Project-Report#references)  
[Demo user information  ](https://github.com/altanborali16/SWE574-Group2/wiki/Final-Project-Report#demo-user-information)  
[Project Details  ](https://github.com/altanborali16/SWE574-Group2/wiki/Final-Project-Report#project-details)  
[Individual Contributions ](https://github.com/altanborali16/SWE574-Group2/wiki/Final-Project-Report#individual-contributions)  

## Honor code declaration:

Related to the submission of all the project deliverables for the Swe574 2025 Autumn semester project contained in this report, we the undersigned, declare that:
* Each of the undersigned is a student in the Software Engineering MS program at Bogazici University and registered for Swe574 course during the Autumn 2024 semester.
* All the material that each of the undersigned is submitting related to this project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by the undersigned.
* Each of the undersigned prepared this material individually, without the assistance of anyone else with the exception of permitted peer assistance which is to be explicitly disclosed in this report.

Signed by:  
ALİ ŞER GÖK    
ALTAN BORALI  
EFE GÖÇMEN  
FERİDUN BERK AKYOL  
İSMAİL ENES AKKAL  
YANA KRASOVSKA  

## Overview

> The Community web application was created with a purpose to help people with similar interests find each other and communicate in a uniquely structured way.  In this application, a community is defined as a user-created, thematic space centered around a specific topic or interest.
> The objective of this student project was to develop the web application in line with the requirements and following good development, team work, and management practices.   
> The Community Website is a progressive web application (PWA) that can be installed on a mobile client as a standalone application and provides the user an experience optimized for mobile devices.  
> The technology stack of the developed application:  
> * Backend: Java, Spring Boot framework, Docker
> * Database Engine: PostgreSQL
> * Frontend: ReactJS, CSS, HTML

## Deliverables

The deliverables of this project include:  
* Project Final Report  
* Team Evaluation Reports (6 reports)  
* GitHub repository and its contents  
* Released software  
* Deployed web application  

## References
* Java naming conventions used in the project: https://github.com/naming-convention/naming-convention-guides/tree/master/java  
* Git branches naming conventions: https://medium.com/@abhay.pixolo/naming-conventions-for-git-branches-a-cheatsheet-8549feca2534  

## Demo user information

Please only upload images up to 5 Mb.  A little patience is required while the pages load, please do not abuse the Refresh button.  

## Project Details

* **Status of deployment:** deployed at [AWS](http://3.82.136.134:3000 )
* **Dockerization status:** [ready](https://github.com/altanborali16/SWE574-Group2/blob/main/devcomReborn/docker-compose.yaml)
* **Project executive summary:**  

> This project provides a web-based and mobile-friendly community platform for creating and managing topic-focused communities in a uniquely structured way through customizable community post templates. Each community supports posts, comments, votes, and user interactions. The system supports a progressive web application model, ensuring seamless access via standard desktop and mobile browsers without additional installations.  
> User registration requires an email, name or nickname, and password. Users can create communities with special interest tags, set the appropriate level of privacy, and subscribe to communities. A recommendation system displays posts related to user interests and community tags. Owners and moderators can manage content, assign roles, and maintain standards. A reputation and badge system recognizes valuable contributions.  
> All posts must follow set templates, ensuring consistency. Users can perform both basic and advanced searches across public and private content. The platform supports text and multimedia content and allows archiving communities without deleting them. These features combine to create a space where users can find, join, and participate in communities aligned with their interests.
> The system encourages thoughtful use of its features by allowing users to create communities in desktop browser only.  
> The developed application meets the goals of the project the main goals of which were enabling structured communication of users; access from both desktop and mobile devices; gamified user experience; and a community/post recommendation system to break the information silos.  

* **Software Requirements Specification**: available [here](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification)
* **Status of Requirements**: completed (documented, tested, deployed), not completed

| Requirement Number | Status |
|--------------------|--------|
| [I.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#i-user-interface-in-the-system) | completed |
| [II.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#ii-front-and-home-page-of-the-system) | completed |
| [II.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#ii-front-and-home-page-of-the-system) | completed |
| [III.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#iii-registration-in-the-system) | completed |
| [III.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#iii-registration-in-the-system) | not completed |
| [III.3.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#iii-registration-in-the-system) | completed |
| [IV.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#iv-authentication-logging-in) | completed |
| [IV.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#iv-authentication-logging-in) | not completed |
| [V.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#v-types-of-users-in-the-system) | completed |
| [V.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#v-types-of-users-in-the-system) | completed |
| [V.3.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#v-types-of-users-in-the-system) | completed |
| [V.4.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#v-types-of-users-in-the-system) | completed |
| [V.5.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#v-types-of-users-in-the-system) | completed |
| [V.6.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#v-types-of-users-in-the-system) | completed |
| [V.7.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#v-types-of-users-in-the-system) | completed |
| [VI.A.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#via-user-communication-in-the-system) | completed |
| [VI.A.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#via-user-communication-in-the-system) | not completed |
| [VI.B.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#vib-system-content-recommendation-system-source) | completed |
| [VI.B.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#vib-system-content-recommendation-system-source) | completed |
| [VI.B.3.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#vib-system-content-recommendation-system-source) | completed |
| [VI.B.4.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#vib-system-content-recommendation-system-source) | completed |
| [VI.C.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#vic-reputation-mechanismgamification-source) | completed |
| [VI.C.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#vic-reputation-mechanismgamification-source) | completed |
| [VI.C.3.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#vic-reputation-mechanismgamification-source) | completed |
| [VI.C.4.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#vic-reputation-mechanismgamification-source) | completed |
| [VII.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#vii-community-administration) | completed |
| [VII.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#vii-community-administration) | not completed |
| [VII.A.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viia-creating-a-community) | completed  |
| [VII.A.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viia-creating-a-community) | completed  |
| [VII.A.3.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viia-creating-a-community) | completed  |
| [VII.A.4.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viia-creating-a-community) | completed  |
| [VII.A.5.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viia-creating-a-community) | completed  |
| [VII.A.6.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viia-creating-a-community) | completed  |
| [VII.A.7.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viia-creating-a-community) | completed  |
| [VII.A.8.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viia-creating-a-community) | completed  |
| [VII.B.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viib-editing-a-community) | not completed  |
| [VII.C.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viic-community-visibility) | completed  |
| [VII.C.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viic-community-visibility) | completed  |
| [VII.C.3.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viic-community-visibility) | completed  |
| [VII.C.4.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viic-community-visibility) | completed  |
| [VII.C.5.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viic-community-visibility) | completed  |
| [VII.C.6.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viic-community-visibility) | completed  |
| [VII.D.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viid-deleting-a-community) | completed |
| [VII.E.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viie-archiving-a-community) | not completed |
| [VII.E.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viie-archiving-a-community) | not completed |
| [VII.E.3.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viie-archiving-a-community) | not completed |
| [VII.E.4.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viie-archiving-a-community) | not completed |
| [VII.E.5.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viie-archiving-a-community) | not completed |
| [VII.E.6.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viie-archiving-a-community) | not completed |
| [VII.F.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viif-moderation-within-communities) | completed |
| [VII.F.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viif-moderation-within-communities) | not completed |
| [VII.F.3.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viif-moderation-within-communities) | completed |
| [VII.F.4.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viif-moderation-within-communities) | completed |
| [VIII.A.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viiia-subscribing-to-communities) | completed |
| [VIII.A.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viiia-subscribing-to-communities) | completed |
| [VIII.A.3.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viiia-subscribing-to-communities) | not completed |
| [VIII.A.4.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viiia-subscribing-to-communities) | not completed |
| [VIII.B.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viiib-contributing-to-communities) | completed |
| [VIII.B.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viiib-contributing-to-communities) | completed |
| [VIII.B.3.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viiib-contributing-to-communities) | not completed |
| [VIII.C.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viiic-interaction-within-communities) | completed |
| [VIII.C.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viiic-interaction-within-communities) | not completed |
| [VIII.C.3.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viiic-interaction-within-communities) | not completed |
| [VIII.C.4.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viiic-interaction-within-communities) | completed |
| [VIII.C.5.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viiic-interaction-within-communities) | not completed |
| [VIII.C.6.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#viiic-interaction-within-communities) | not completed |
| [IX.A.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#ixa-tagging-content) | not completed |
| [IX.A.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#ixa-tagging-content) | not completed |
| [IX.B.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#ixb-searching-and-filtering-content) | completed |
| [IX.B.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#ixb-searching-and-filtering-content) | completed |
| [IX.B.3.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#ixb-searching-and-filtering-content) | completed |
| [IX.B.4.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#ixb-searching-and-filtering-content) | completed |
| [IX.B.5.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#ixb-searching-and-filtering-content) | completed |
| [IX.B.6.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#ixb-searching-and-filtering-content) | completed |
| [X.1.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#x-types-of-data-in-the-system) | completed |
| [X.2.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#x-types-of-data-in-the-system) | completed |
| [X.3.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#x-types-of-data-in-the-system) | completed |
| [X.4.](https://github.com/altanborali16/SWE574-Group2/wiki/Requirements-Specification#x-types-of-data-in-the-system) | completed |

* **Design**:  
[use-case diagrams](https://github.com/altanborali16/SWE574-Group2/wiki/Designs,-diagrams,-and-use-case-scenarios#high-level-system-design)  
[activity diagrams and use case scenarios](https://github.com/altanborali16/SWE574-Group2/wiki/Designs,-diagrams,-and-use-case-scenarios#use-case-scenarios-and-activity-diagrams)  
[event flow diagrams](https://github.com/altanborali16/SWE574-Group2/wiki/Designs,-diagrams,-and-use-case-scenarios#event-flow-diagrams)  
[recommendation service backend design](https://github.com/altanborali16/SWE574-Group2/wiki/Designs,-diagrams,-and-use-case-scenarios#recommendation-service-backend-design)  
[badge system backend design](https://github.com/altanborali16/SWE574-Group2/wiki/Designs,-diagrams,-and-use-case-scenarios#badge-system-backend-design)  
[UI mockup designs](https://github.com/altanborali16/SWE574-Group2/wiki/Designs,-diagrams,-and-use-case-scenarios#ui-mockup-designs)  

* **System manual**:  

**In-browser access**: the system can be accessed at http://3.82.136.134:3000/ in most modern desktop and mobile browsers.  

**Mobile client access**:  On both Android (using Chrome) and iOS (using Safari), users can add this PWA to their home screen. Once added, the PWA can be launched from an icon just like a native app, opening in a standalone window without the standard browser UI.  

**Running the system locally in Docker**:  

1. Install Docker Desktop  
Firstly, if you are on Windows install/update WSL 2 by typing the following command in a terminal  
C:\Users\YOURMACHINE> wsl --update  

2. Download the appropriate installation binary from https://docs.docker.com/desktop/ After the download is completed go on to install Docker Desktop. At the end of the installation, you will need to restart your system.  
Make sure to check that Docker Engine is running by opening the Docker Desktop application.  

3. Open a terminal in the source folder root, where docker-compose.yaml file resides. Run the following command in the terminal to start the database and the application:  
C:\Users\YOURMACHINE> docker-compose up
Wait for container images to be pulled from internet and the application to be built and started. This may take some time.  

4. Open http://localhost:3000/ in your browser to view the application.  

5. To stop the application use Ctrl+C to stop containers in the terminal.  

* **User manual:** 

Register in the system  
To start using the application, a user must first register and then log in, as most functions are available to registered users only. After providing name, username, and password the system checks that they are unique.

Logging in  
To log in, the user must enter the email and password they used to register. If the combination is wrong, the system will prompt the user to try to log in again.  

Create a community  
After logging in, the user can create a community. To do so, the user clicks Create new community on the home page. After entering community name, description, and choosing visibility, it is possible to create a custom post template which will be used by all members of this community. Currently it is not possible to modify or delete the post template once it is created. To set post field types, the user should use the available values - the system currently offers Text, Signed and Unsigned Numbers, Geolocation, Image, Time, Date. Automatically, the user who creates the community becomes its member and admin.  
Once a community with its respective template is created, the user is redirected to the community page.  

Manage the created Community  
Once the user created a community, he/she becomes the owner and gets administration rights. This means, the user can remove community members and assign administration rights to other community members. Administration rights allow users who become administrators to remove users, too. The owner of the community can assign multiple administrators but he/she cannot leave the community he/she created.  

View communities in the system  
By visiting Communities link in the upper section of the screen, the user can view communities in the system.  

Join a community
To be able to write to a community, the user must first subscribe to it by clicking the Subscribe button. Immediately after that a post form will become available based on the template(s) set for this community. The user can also see their username appear in the list of this community members by clicking the Subscribers link next to the community picture.   

Interact with content inside a community  
After subscribing to the community, the user can use the post form to contribute to the community, upvote other users' posts, and leave comments.  

Search inside a community   
Logged users can utilize the Search box at the top to search inside communities by keywords, numerical values or range of numerical values.  

* Test results: unit test coverage, manual user tests  

* Short video of web and mobile interface:  

## Individual Contributions

### Individual Contribution: Group member name, surname 1

1. Summary of work performed: (in terms of requirements, design, management, just list the above requirements)
1. Requirement(s) worked on and brief description: 
1. Related issue/pull request/documentation URL:
1. Explanation of code written: (with relevant URLs)
1. Documentation: describe the documentation you personally wrote
1. Screenshots: (demonstrating the most complex functionality you personally implemented)
1. Challenges: (in detail, explain the challenges you had when coding)
1. Code review:  
Group member name whose code you reviewed:  
Code reviewed (pull request, GitHub conversation):  
Code review nature: (problems, status, how problems were addressed)  
Code review results: describe review interaction and resulting code  
1. Pull requests: 
1. Issues: URLs and titles of major issues you created or assigned to you, in tabular form


### Individual Contribution: Group member name, surname 2

1. Summary of work performed: (in terms of requirements, design, management, just list the above requirements)
1. Requirement(s) worked on and brief description: 
1. Related issue/pull request/documentation URL:
1. Explanation of code written: (with relevant URLs)
1. Documentation: describe the documentation you personally wrote
1. Screenshots: (demonstrating the most complex functionality you personally implemented)
1. Challenges: (in detail, explain the challenges you had when coding)
1. Code review:  
Group member name whose code you reviewed:  
Code reviewed (pull request, GitHub conversation):  
Code review nature: (problems, status, how problems were addressed)  
Code review results: describe review interaction and resulting code  
1. Pull requests: URLs to pull requests you created
1. Issues: URLs and titles of major issues you created or assigned to you, in tabular form

### Individual Contribution: Group member name, surname 3

1. Summary of work performed: (in terms of requirements, design, management, just list the above requirements)
1. Requirement(s) worked on and brief description: 
1. Related issue/pull request/documentation URL:
1. Explanation of code written: (with relevant URLs)
1. Documentation: describe the documentation you personally wrote
1. Screenshots: (demonstrating the most complex functionality you personally implemented)
1. Challenges: (in detail, explain the challenges you had when coding)
1. Code review:  
Group member name whose code you reviewed:  
Code reviewed (pull request, GitHub conversation):  
Code review nature: (problems, status, how problems were addressed)  
Code review results: describe review interaction and resulting code  
1. Pull requests: 
1. Issues: URLs and titles of major issues you created or assigned to you, in tabular form


### Individual Contribution: Group member name, surname 4

1. Summary of work performed: (in terms of requirements, design, management, just list the above requirements)
1. Requirement(s) worked on and brief description: 
1. Related issue/pull request/documentation URL:
1. Explanation of code written: (with relevant URLs)
1. Documentation: describe the documentation you personally wrote
1. Screenshots: (demonstrating the most complex functionality you personally implemented)
1. Challenges: (in detail, explain the challenges you had when coding)
1. Code review:  
Group member name whose code you reviewed:  
Code reviewed (pull request, GitHub conversation):  
Code review nature: (problems, status, how problems were addressed)  
Code review results: describe review interaction and resulting code  
1. Pull requests: 
1. Issues: URLs and titles of major issues you created or assigned to you, in tabular form


### Individual Contribution: Group member name, surname 5

1. Summary of work performed: (in terms of requirements, design, management, just list the above requirements)
1. Requirement(s) worked on and brief description: 
1. Related issue/pull request/documentation URL:
1. Explanation of code written: (with relevant URLs)
1. Documentation: describe the documentation you personally wrote
1. Screenshots: (demonstrating the most complex functionality you personally implemented)
1. Challenges: (in detail, explain the challenges you had when coding)
1. Code review:  
Group member name whose code you reviewed:  
Code reviewed (pull request, GitHub conversation):  
Code review nature: (problems, status, how problems were addressed)  
Code review results: describe review interaction and resulting code  
1. Pull requests: 
1. Issues: URLs and titles of major issues you created or assigned to you, in tabular form


### Individual Contribution: Group member name, surname 6

1. Summary of work performed: (in terms of requirements, design, management, just list the above requirements)
1. Requirement(s) worked on and brief description: 
1. Related issue/pull request/documentation URL:
1. Explanation of code written: (with relevant URLs)
1. Documentation: describe the documentation you personally wrote
1. Screenshots: (demonstrating the most complex functionality you personally implemented)
1. Challenges: (in detail, explain the challenges you had when coding)
1. Code review:  
Group member name whose code you reviewed:  
Code reviewed (pull request, GitHub conversation):  
Code review nature: (problems, status, how problems were addressed)  
Code review results: describe review interaction and resulting code  
1. Pull requests: 
1. Issues: URLs and titles of major issues you created or assigned to you, in tabular form
