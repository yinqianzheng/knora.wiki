Components are organized as follows:
* ```Root```
    * ```App```
        * ```NavBar```
            * ```SearchBar```
        * (main components)

The following routes, defined in App, will render main components:

* ```exact "/"``` - splash page
    * ```loggedIn? FeedContainer: SessionFormContainer``` - user's home page if logged in, otherwise login/signup page 

* ```exact "/questions/create"```
    * ```CreateQuestionFormContainer``` - form for creating new question

* ```exact "/questions/:id"```
    * ```QuestionShowContainer``` - show question details


* ```exact "/questions/:id/edit"```
    * ```QuestionFormContainer``` - update/delete current question
    

* ```exact "/profile"```
    * ```ProfileContainer``` - user profile page

None matching route will be redirected to "/"

