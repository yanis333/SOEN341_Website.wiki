The code in our project is written following the MVC pattern (Model - View - Controller). 

We are using html, css and client-side javascript (View) in order to work with the frontend. After that, by sending an ajax call ( Controller) to the database (Model), we access the database and do the needed changes. We then come back to the controller and then back to the view.

This way, we can separate who manipulates the data, who displays it and who models it.

Html is used for the View and we use jquery to connect the frontend and the backend. We follow the format of this pattern taken from this website.
https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller

**Coding Convention:**

For our database, we are using all lower case name with an underscore between words for a single column such as number_of_questions for example. The database all contain an ID which is auto-incremented for every table.

The html components such as buttons/div are named with ID and sometimes class depending on what attributes we are giving to those components. 

For the backend which was in php, we followed this convention: https://www.php-fig.org/psr/psr-2/

For the jquery/javascript: https://contribute.jquery.org/style-guide/js/