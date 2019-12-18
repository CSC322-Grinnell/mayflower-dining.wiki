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

Over the course of the semester, we have been able to make much progress towards the project goals outlined by Scott in the beginning of the semester.
Below, please find the outline of the structure of the overall project. 

# Backend 

The backend is divided into 3 main pieces: dishes, menu, and ingredients. 
Each piece has corresponding routes (see, config/routes.rb), controller, and model.

* Ingredients is responsible for keeping track of ingredients in the database. One can invoke model's functions 
on them through calling exposed endpoints in routes. 
* Dishes is responsible for keeping track of the dishes. It has several sub-domains. Dishes model simply keeps track of the dishes in the database. Each Dish contains multiple Recipes, which contain an Ingredient and info about what to do with it. Dish_Menu model records what dishes are in which day's menu, which allows to create temporary records of dishes, or temporarily remove them from the schedule.
* Menu is responsible for storing the Menu info, fetching it, and simply send that info to the frontend. 

# Frontend 
The front-end is one file menu.html. It is the page with menu that users can navigate. Logged in users can also add/remove dishes from that page, which is better user experience. We suggest expand on that functionality by hooking up already existing API endpoints to allow users to manage recipies and ignredients from that page as well.

### Implementation Details

The codebase for the Mayflower Dining application is written using Ruby on Rails and the Model View Controller design pattern. For more information on the implementation, please refer to the READEME in the root directory.

## Project Workflow

We have weekly Tuesday team meetings throughout the semester where we do stand-up meeting reflecting on what we have done the previous week / sprint and planning for the next week / sprint. Occasionally during our team meetings, we also do team building through various fun activities, which really help us bound as a team. Food is also used as an incentive so that people will come to meeting on time, which works like a charm.

Individually, we heavily rely on the standard branching and merging methodology through Github. On top of that, we also find project dashboard, code review and wiki pages on Github to be very useful as well.

## Future Work

* Special Menus (Christmas, Thanksgiving, 4th of July, etc.)

* Recipe ToDo List

* Connecting ToDo List to Ingredient Inventory

* Improve Front end

* UI for Interacting w/:

    * Ingredients Table

    * Dishes Table