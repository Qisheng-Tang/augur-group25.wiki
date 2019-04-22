Welcome to the augur-group25 wiki for Sprint #2!

Ryan Stephens, Matt Rockey, Qisheng Tang

Deployment Environment:
http://ec2-18-217-244-45.us-east-2.compute.amazonaws.com:3333

------------------------------------------------------------------------------------------------------------------

## Use Case #1: Lines Changed by Week (Facade)
### User Requirements for a Contributor
* Contributors should be able makes changes to a project and push them to the projects repository.
### Functional Requirements for a Contributor
* The system shall use the Augur API to update the graphs accordingly by pulling data from the Github database.
* The system shall be able to display the lines changed per week for a specific repository.
### User Requirements for a Community Manager
* Community manager shall be able to view number of lines changed as a weekly report format for a specific repository.
### Functional Requirements for a Community Manager
* The system shall be able to display statistic graphs in a weekly report format.
* The system shall be able to assist the user in viewing the lines of code changed week by week using JS tools.
* The system shall be able to support JavaScript as programming language.
* The system shall be able to store report's title, axis-titles, and content.
* The system shall be able to display a timeframe (what week they want to view) determined by the user.
* The community manager shall be able to set his/her passwords for the repository.
* The community manager shall be able to modify his/her user name for the repository.

## Use Case #2: Lines Changed by Month (Facade)
### User Requirements for a Contributor
* Contributors should be able makes changes to a project and push them to the projects repository.
### Functional Requirements for a Contributor
* The system shall use the Augur API to update the graphs accordingly by pulling data from the Github database.
* The system shall be able to display the lines changed per month for a specific repository.
### User Requirements for a Community Manager
* Community manager shall be able to view number of lines changed as a monthly report format.
### Functional Requirements for a Community Manager
* The system shall be able to display statistic graphs in a monthly report format.
* The system shall be able to assist the user in viewing the lines of code changed month by month using JS tools.
* The system shall be able to support JavaScript as programming language.
* The system shall be able to store report's title, axis-titles, and content.
* The system shall be able to display a timeframe (what month they want to view) determined by the user.
* The community manager shall be able to set his/her passwords for the repository.
* The community manager shall be able to modify his/her user name for the repository.

## Use Case #3: Commits per Week (Facade)
### User Requirements for a Contributor
* Contributors should be able makes changes to a project and push them to the projects repository.
### Functional Requirements for a Contributor
* The system shall use the Augur API to update the graphs accordingly by pulling data from the Github database.
* The system shall be able to display the number of commits made per week for a specific repository.
### User Requirements for a Community Manager
* Community manager shall be able to view commits per week changed as a report format.
### Functional Requirements for a Community Manager
* The system shall be able to display statistic graphs in a report format.
* The system shall be able to assist the user in viewing the commits per week using JS tools.
* The system shall be able to support JavaScript as programming language.
* The system shall be able to store report's title, axis-titles, and content.
* The community manager shall be able to set his/her passwords for the repository.
* The community manager shall be able to modify his/her user name for the repository.

------------------------------------------------------------------------------------------------------------------

## Database ER Diagram:

![ERD-Sprint#2](https://lh3.googleusercontent.com/Fj1W20OSTMVr_Alosh6alG2K9vFdB2JlYt4lL0nG2G0Tyxyjib_BWOOKq5vgIzkyLprmDzaawhVQ)

Database Description Language (SQL):

CREATE TABLE `Repo` (
	`Repo_ID` INT NOT NULL AUTO_INCREMENT,
	`Project_ID` INT NOT NULL,
	`Git` VARCHAR NOT NULL,
	`Added` DATE NOT NULL,
	`Path` VARCHAR NOT NULL,
	`Status` VARCHAR NOT NULL,
	PRIMARY KEY (`Repo_ID`)
);

CREATE TABLE `Repo_Info` (
	`RepoInfo_ID` INT NOT NULL AUTO_INCREMENT,
	`Name` VARCHAR NOT NULL,
	`URL` VARCHAR NOT NULL,
	`Goals` TEXT NOT NULL,
	`Repo_ Description` TEXT NOT NULL,
	PRIMARY KEY (`RepoInfo_ID`)
);

CREATE TABLE `Repo_Metadata` (
	`Commit_ID` INT NOT NULL AUTO_INCREMENT,
	`Contributor_Name` VARCHAR NOT NULL,
	PRIMARY KEY (`Commit_ID`)
);

CREATE TABLE `Commit_Metadata` (
	`Commit` INT NOT NULL AUTO_INCREMENT,
	`Additions` INT,
        `Whitespace` INT,
        `Deletions` INT,
	`Timestamp` DATE NOT NULL,
        `Patches` int NOT NULL,
	PRIMARY KEY (`Commit`)
);

------------------------------------------------------------------------------------------------------------------
## Connections in Software




------------------------------------------------------------------------------------------------------
## Source Code for Sprint #2:

### AugurAPI.js
* changed all three of our metrics from Timeseries to GitEndpoints, because that is the endpoints for the facade database.

![Endpoints for all 3 Use Cases](https://lh3.googleusercontent.com/BFa1u7DCC7CVKtgXkDgyCjzENH7lQKH_cXmL5nABfdD9cz-bO_sZN2Zl_HQat0VAo5icE4Z5k4je)

------------------------------------------------------------------------------------------------------------------

### ExperimentalCard.vue
* modified the graph stubs for all three of our use cases. We then created three new graph files (facadeLineChart.vue, MonthlyFacadeLineChart.vue, TotalLinesFacadeLineChart.vue)  for each of our metrics and linked them to this file by adding them by importing/adding them as components.

![All Three Use Case Graph Stubs](https://lh3.googleusercontent.com/v16n22B092hn_JwlS4DKEu6H1UwyglRlYv3sC9JRjt-9KEAt0SpvQzuKeE1UwOWwPmAP1AIpTTXK)
![Import the Graphs and Add Components](https://lh3.googleusercontent.com/LaRMMKhWSnyR3ZzYjLsMW6zwN3m-FfsOpWJ_FB-raKliqdnZSIizK_2MVPC0t7yf3pp_SQXVJclx)

------------------------------------------------------------------------------------------------------------------

### facadeLineChart.vue
* modified this chart file to accept the data retrieved from the repo using the API. We then modified the charts variables, such as height and width. The charts fields did not need to be changed.

![Retrieved the data from the repo using the API](https://lh3.googleusercontent.com/vVfyT1OQnnYuKbzTetO7gxhYK6P_HGmAY5PXtafIvjqgTRTEQMSJSWN0WE-wDwhKWzoeoMrrzW0G)
![Modified the graphs variables](https://lh3.googleusercontent.com/3FuE74xDaW21L6zUGggRls0QcX70oi_oydhIK5Z0SZ6e1ItI1RfKtCtTZldVQRjWJeRuQGYXAcqL)

------------------------------------------------------------------------------------------------------------------

### MonthlyFacadeLineChart.vue
* modified this chart file to accept the data retrieved from the repo using the API. We then modified the charts fields to have the x-axis display 'month', and the y-axis display 'addition'. We also modified the variable of the graphs to have the correct width and height.

![Retrieved data from the Repo using the API](https://lh3.googleusercontent.com/PaSBd-TWjoHH-GoJhVG7wQUP4J9y5lQtYqLT9ENIaOfUdnX_Z20EvYIS3jqCR1bC_2Ph9Yp0UNcB)

![Changed the graphs fields/variables to accept what the API passes the graph](https://lh3.googleusercontent.com/UsAHOvzupDffmZ5LTbZl9hISjAHmrQFV_duAmWeJJAnhW_k2MB_eugOl0FPpxRgcCn3QueL2rCxE)

------------------------------------------------------------------------------------------------------------------

### TotalLinesFacadeLineChart.vue  
*this file is named weird because we changed what metric we were using*
* Similar to the other use cases, we modified this chart file to accept the data retrieved from the repo using the API. We then modified the charts fields to have the x-axis display 'weeks', and the y-axis display 'patches'. We also modified the variable of the graphs to have the correct width and height.

![Retrieved data from the Repo using the API](https://lh3.googleusercontent.com/gyyb2_dFZAGBb5J_BtIgg4jdRXseU7pjzRMtCTQD-iZlubMyuXdGsvBxOgo2UvhWJ1geQ_k9kgy4)

![Changed the graphs fields/variables to accept what the API passes the graph](https://lh3.googleusercontent.com/I9juuyLFg07dHlnHdN-Y-p8z_Pj7rxFXZucka6kzmlaKSemYbiDEeoxjgGzDAoFjBpFt90Qw61Yr)

------------------------------------------------------------------------------------------------------------------
## Choices and Reasons

### Choosing Lines Changed and Commits as Our Use Cases

The reason for that is we think these two factors are the most important part for the health of a open source community.

Lines Changed reflects the talent of the open source project. In other words, it reflects how much the open source project can improve in the future.

Commits per week reflects the popularity of the open source project. It means that developers do something in the project showing the "Popuolarity" or "Attention" in a open source project.

### Choosing Facade

 We choose Facade as our decision. That is because repositories based on Facade have finished backend. So we only need to focuse on frontend design. 
 
----------
## Mock up Visual Design

Currently, We have linked the website to EC2 server

Below is the screenshot for the website

We need modify some problem such as the graph shows the date ended at 1969.

![Visual Deisgn 1](https://raw.githubusercontent.com/Qisheng-Tang/augur-group25/master/Visual%20Design.png)

![Visual Design 2](https://raw.githubusercontent.com/Qisheng-Tang/augur-group25/master/Visual%20Design%202.png)


----------

## Unit Tests:

* Unit tests for the following use cases: lines changed by week, lines changed by month, and commits by week. These are the unit tests for all three use cases that are implemented in test_facade.py

![Unit Test for all 3 Use Cases](https://lh3.googleusercontent.com/bhTRZDQjgUOnoqm3nB_onKyKqU7PGAFSFq8Hn6ncBDgKqsNl-niD4awebLu_EnuiAPZgs__UbQY2)

------------------------------------------------------------------------------------------------------------------


Needed Languages and Skill to Grasp:

      1. SQL:
         We will need SQL to write queries to retrieve data from the Augur database.  We can use this data to perform our functions and display the data we need.  There are some queries in the data source files we can refer to for help and we can we have a layout of the Augur database that we can use to help guide us in accessing its data.

      2. HTML:
          This will include javascript.  This is necessary for the front end piece of our project.  The data we grab using SQL needs to be displayed, which can be done using HTML and JS.  For the most part we will be using html to just display the data we grab in our functions and put it into charts.  

      3. Python:
          We will need this language to create our functions for the most part, this will be used to define function parameters, make SQL calls, and put the logic into functions.

------------------------------------------------------------------------------------------------------------------

Skill Gaps:

          None of us are familiar with python, but we can use the ghtorreny.py file as an aid because it is full of examples for us to refer to.  For our stubs we can just follow the format of other functions and get our project a good starting point.

------------------------------------------------------------------------------------------------------------------

Who is Doing What:

        Matt Rockey: created the SQL file and ERD for this doc.  Implemented the stubs for the use cases.

        Ryan Stephens: defined languages and skill gaps for project.  Will work on Python stubs and connecting them to HTML.

        Qisheng Tang: created the functional requirements document and assisted in defining languages and skill gaps for the project.
