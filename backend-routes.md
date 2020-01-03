## HTML
* ```GET /``` ```StaticPagesController#root```

## API Endpoints

### ```users```
* ```POST /api/users``` - sign up

### ```session```
* ```POST /api/session``` - log in
* ```DELETE /api/session``` - log out

### ```questions```
* ```GET /api/questions``` - fetch questions
* ```GET /api/questions/:id``` - fetch question and its answers
* ```POST /api/questions``` - create a question
* ```PATCH /api/questions/:id``` - update a question
* ```DELETE /api/questions/:id``` - delete a question

### ```answers```
* ```GET /api/answers``` - fetch answers
* ```GET /api/answers/:id``` - fetch answer and its comments
* ```POST /api/answers``` - create a answer
* ```PATCH /api/answers/:id``` - update a answer
* ```DELETE /api/answers/:id``` - delete a answer

### ```comments```
* ```POST /api/answer``` - create a answer

### ```topics```
* ```GET /api/topics``` - fetch a list of topics
* ```GET /api/topics/:id``` - fetch questions of a topic
* ```POST /api/topics``` - create a topic
