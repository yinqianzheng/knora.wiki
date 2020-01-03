Components are organized as follows:
* ```Root```
    * ```App```
        * ```NavBar```
            * ```SearchBar```
        * (main components)

The following routes, defined in App, will render main components:

* ```/``` - splash page
    * ```SessionForm``` - login/signup page

* ```/questions/:id``` - question detail page
    * ```QuestionForm``` - update/delete current question
    * ```AnswersList``` - answers of the displayed question

* ```/profile``` - user profile page
    * ```QuestionsList``` - questions current user asked
    * ```AnswersList``` - answers current user posted


