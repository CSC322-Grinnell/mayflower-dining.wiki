under construction
Mayflower Dining App – Fall 2019 In Review

## Project Overview

The Mayflower Dining group has partnered with Scott Gruhn from the Mayflower to design a prototype of a website. Mayflower Dining provides meals for Mayflower Community residents. The long-term goal of the project is to create an online service where residents of Mayflower can view upcoming meals and where staff can view a list of needed ingredients. Residents should be presented with a menu for the given day as well as a calendar which allows other days&#39; menus to be viewed as well.  The menu must be accessible for the residents to easily know what food will be served and when.

The website should also provide tools for staff to help with planning and preparation of the meals. This includes the ability to change menu items, both temporarily and permanently.

The project is being developed as a prototype to refine the specification and user interactions of the proposed system so that Mayflower can use the prototype to contract professional developers to create the full system.

### High Level Goals

Mayflower dining has two permanent 49-day cycle menus, although they do offer some temporary options on special occasions. The project at its current state includes data base models and pages to view, edit, or add dishes in the menu. It also includes a base menu page.

One main goal is to prepare a more intuitive menu view for Mayflower residents, allowing them to experiment with it, and to refine the view based on their input. Another intended goal is designing a front end compatible with Mayflower&#39;s main website.

Another goal is to clean up the code base as it currently contains much inconstant and redundant code. As the files get standardized and pruned, tests should stay up to date with the current state.

## Inherited State

While the previous group implemented a number of features and made significant progress on understanding the client needs, there are some pressing issues in the codebase that must be addressed before attempting to expand upon the current level of functionality.

Please see the Wiki page on GitHub for more information.

## State at the End of Semester

Over the course of the semester, we have been able to make much progress towards the project goals outlined by Scott in the beginning of the semester. Our final product includes a redesign of the

### Implementation Details

The codebase for the Mayflower Dining application is written using Ruby on Rails and the Model View Controller design pattern.

### The Code

**Database**

(information)

**Routes**

**Authentication/Role-Based Access**

Authentication and role-based access was not implemented this semester.

**Tests**

Due to significant changes in the code, the tests that we inherited have become obsolete. Testing has been reimplemented for…

Has Garrett been able to update the testing to be relevant to the current state of the code base?

**Controllers**

(information)

**Models**

(information)

### Difficulties Encountered

(not a necessary section, but one where people can share what they encountered that would be helpful knowledge for future students)

## Future Work

### Authentication/Role-Based Access

Future work should include authentication to create Admin accounts with the ability to perform CrUD operations and to give more detailed views to the cooks. One of the goals

### Integration into Mayflower&#39;s website

### Chef View

### Final Touches on the Front End



Comments:

I used the introduction from &quot;Inherited State&quot; from the Wiki because I thought is was succinct and very well put. I did not think that this was a very critical section for students next semester taking over our code since we changed much of last semesters code. Is there anything in particular about last semester&#39;s code that you think should be added in?