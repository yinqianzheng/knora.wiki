# HTML
* ```GET /``` ```StaticPagesController#root```

# API Endpoints

## RESTful APIs

### ```api_users```
* ```POST /api/users``` - sign up
* ```GET /api/users/:id```  - fetch a user

### ```api_user_follows```
* ```POST /api/users/:user_id/follows``` - follow a user

### ```api_follow```
* ```DELETE /api/follows/:id``` - unfollow a user

### ```api_session```
* ```POST /api/session``` - log in
* ```DELETE /api/session``` - log out

### ```api_questions```
* ```POST /api/questions``` - create a question

### ```api_question```
* ```GET /api/questions/:id``` - fetch a question
* ```PATCH /api/questions/:id``` - edit a question
* ```DELETE /api/questions/:id``` - delete a question

### ```api_question_question_follows```
* ```POST /api/questions/:question_id/question_follows``` - follow a question

### ```api_question_follow```
* ```DELETE /api/question_follows/:id``` - unfollow a question

### ```questions_answers```
* ```GET /api/questions/:question_id/answers``` - fetch answers for a question
* ```POST /api/questions/:question_id/answers``` - create a answer

### ```api_answer```
* ```GET /api/answers/:id``` - fetch a answer
* ```PATCH /api/answers/:id``` - update a answer
* ```DELETE /api/answers/:id``` - delete a answer

### ```api_answers_comments```
* ```GET /api/answers/:answer_id/comments``` fetch all comments of a answer
* ```POST /api/answers/:answer_id/comments``` - create a answer for a answer

### ```api_comment```
* ```GET /api/comments/:id``` - fetch a comment
* ```PATCH /api/comments/:id``` - update a comment
* ```DELETE /api/comments/:id``` - delete a comment

### ```api_topics```
* ```GET /api/topics``` - fetch all topics
* ```POST /api/topics``` - create a topic

### ```api_topic```
* ```GET /api/topics/:id``` - fetch details of a topic
* ```DELETE /api/topics/:id``` - delete a topics

### ```api_topic_questions```
* ```GET /api/topics/:topic_id/questions``` - fetch questions related to the topic

### ```api_topic_topic_follows```
* ```POST /api/topics/:topic_id/topic_follows``` - follow a topic

### ```api_topic_follow```
* ```DELETE /api/topics/:topic_id/follows/:id``` - unfollow a topics

## Custom APIs
### ```questions```
* ```GET /questions/:questions_id/getRelatedQuestions``` - fetch related questions
* ```GET /questions/:questions_id/getBestAnswer``` - fetch best answer for a questions
* ```GET /questions/:questions_id/getFollowers``` - fetch followers of the question

### ```users```
* ```GET /user/:user_id/getFollowers``` - fetch followers of the user

### ```topics```
* ```GET /topics/:topic_id/getFollowers``` - fetch followers of the topic


