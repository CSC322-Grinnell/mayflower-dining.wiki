Summary: While the previous group implemented a number of features and made significant progress on understanding the client needs, there are some pressing issues in the codebase that must be addressed before attempting to expand upon the current level of functionality.

## Database

The database comes with a seed file that inputs synthesized data. According to an investigation by Pouya and Bogdan, the database schema does not follow certain best practices around relational data. Specifically, there is a one-to-many relationship between dishes and ingredients that needs to be expanded to a many-to-many relationship. Furthermore, the notion of "temporary" menus should be updated to "instance" menus and integrated into the main tables rather than processed separately.

## Routes

Many exposed routes work as advertised, though posts and other CrUD actions do not always work. There is no consistent error handling.


* Homepage
    * loads (R)
* Menu
    * loads (R) and displays test data
    * Choose date does not work
    * links do not work
    * Staff login button works
* Staff Menu
    * loads (R) and displays test data
    * no/broken authentication
    * Modifying a dish modifies the menu
* Permanent Cycle Edit
    * Loads without data
    * no/broken authentication
    * Load button does not work
* Add a New Dish
    * Loads without data
    * no/broken authentication
    * submitting a dish gives "no date" error
* Prep Page
    * Loads (R) with test data
    * no/broken authentication
    * check boxes do not persist
* Production Page
    * Loads (R) with test data
    * no/broken authentication
    * New ingredient link (bottom of the page) works
    * Edit operations work
* Ingredient Create
    * Creates (C) with sample data
    * no/broken authentication
    * no/broken input validation
* Login
    * Does log in a user but the admin page doesn't have many capabilities

## Authentication/Role-based access

Accounts are able to edit temporary menus, ingredients, and other fields. There is admin and admins can also edit, but either logout doesn't work or all edit actions are open to all users. The edit system relies on a gem that gives general administrative access. A full system implementation would increase security by offering role-based access to staff.

## UI

The user interface of the menu page hides important calendar functionality. All pages have issues where various fields do not have unified alignment. Generally, the UI needs more spacing and better data hierarchy.

## Tests

### Controllers
### Fixtures
### Models
### System