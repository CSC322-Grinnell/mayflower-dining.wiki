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
* dish
    * 0 tests.
* dishes
    * The tests seem to have good coverage, but not correct. These tests don't check whether the correct item was deleted or created, they just check the count. Also, the dish update does not check to see whether the dish was actually updated. It just assumes it was redirected to the `dish_url` 🤦. Also, `destroy dish` fails to build. Apparently the redirection after this test fails.
* ingredients
    * Similar to above. Good coverage, wrong tests. `destroy ingredient` and `update ingredient` fail to build. Apparently the redirection after these test fail.
* menu
    * 0 tests.
* pages
    * Missing `add_item` test.
* permanent_edit
    * 0 tests.
* prep
    * There is one test here. It visits a url. This test fails because of an undefined local variable 😐. Besides the typo, this test needs to be more rigorous.
### Fixtures
These are the sample data for the tests. Need to have one yml file per model. If we change the models, these need to be changed. Also, we may need to add more examples for more rigorous testing. [Read here for more info.](https://api.rubyonrails.org/classes/ActiveRecord/FixtureSet.html)
### Models
### System