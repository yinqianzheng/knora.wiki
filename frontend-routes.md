Components are organized as follows:
* ```Root```
    * ```App```
        * ```NavBar```
            * ```SearchBar```
        * (main components)

The following routes, defined in App, will render main components(none matching route will be redirected to "/"):

* ```exact "/"``` - splash page
    * ```loggedIn? FeedContainer: SessionFormContainer``` - user's home page if logged in, otherwise login/signup page 

* ```exact "/questions/:id"```
    * ```QuestionShowContainer``` - show question-bundle page

* ```exact "/questions/create"```
    * ```CreateQuestionFormContainer``` - form for creating new question

* ```exact "/questions/:id/edit"```
    * ```QuestionFormContainer``` - update/delete current question
    
* ```exact "/topics/:id"```
    * ```TopicContainer``` - show topic page

* ```exact "/profile"```
    * ```ProfileContainer``` - current user profile page

* ```exact "/profile/:id"```
    * ```ProfileContainer``` - user profile page
