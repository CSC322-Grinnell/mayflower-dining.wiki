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

The tests are set up with minitest. We may want to consider switching to RSpec or some other testing gem. Some have not changed since they were created and some lack fundamental tests. You can find a detailed analysis of each file and its tests below. All of these files need an update. 

### Controllers
* dish
    * 0 tests.
* dishes
    * The tests seem to have good coverage, but not correct. These tests don't check whether the correct item was deleted or created, they just check the count. Also, the dish update does not check to see whether the dish was actually updated. It just assumes it was redirected to the `dish_url` 🤦.
    * `destroy dish` fails to build. Apparently the redirection after this test fails.
* ingredients
    * Similar to above. Good coverage, wrong tests. 
    * `destroy ingredient` and `update ingredient` fail to build. Apparently the redirection after these test fail.
* menu
    * 0 tests.
* pages
    * Missing `add_item` test.
* permanent_edit
    * 0 tests.
* prep
    * There is one test here. It visits a url. This test fails because of an undefined local variable 😐.   
    * Need more rigorous testing.
### Fixtures
These are the sample data for the tests. Need to have one yml file per model. If we change the models, these need to be changed. Also, we may need to add more examples for more rigorous testing. [Read here for more info.](https://api.rubyonrails.org/classes/ActiveRecord/FixtureSet.html)
### Models
Since we may scrap the db, these test may get scrapped as well. 
* dish
* ingredients
* menu
* temporary_menu
* user
### System
System tests allow you to test user interactions with your application, running tests in either a real or a headless browser. System tests use Capybara under the hood. The project needs more of these tests.
* dishes
    * Has a number of tests, but they lack coverage (need to test against invalid input).
* ingredients
    * Has a number of tests, but they lack coverage (need to test against invalid input).


_____REVIEW SECTION_____

Pouya's Comments:

1. Could you categorize the issues you faced in the click through tests (the routes section)? That would make us know what issue we should target to fix a certain page. Also, maybe add these issues to the backlog?

2. Also, do you think we should refer to each other with our github user names rather than names in the wiki? Would make it more readable to outside readers who don't know our names. Just an idea.


Answers:

1. What do you mean categorize the issues? Yes, I will use this to create backlog tickets in future sprints.

PM: Categorize as in bundle them into tickets. For instance, all of the login stuff should become its own tickets. links and buttons not working would be related to bugs in views, etc. 

2. There is no automatic tagging feature in the Wiki so probably not helpful.

PM: I don't see how auto tagging is related. I'm just saying let's use usernames instead of first names. This way, if someone wants to see who we are talking about when we say xyz, they don't have to know the first name of the account holder.


Philip's Comments (Testing):

"The tests seem to have good coverage, but not correct." Wrong tests are more dangerous than no tests, good to know about this, and it seems like the database rework is going to require a rework of most of the tests as well.

PM: Is that all?