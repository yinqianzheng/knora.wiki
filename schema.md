# Database Schema

## ```users```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer | not null, primary key |
| ```username```  | string  |   not null, indexed, unique |
| ```email``` | string  |   not null, indexed, unique |
| ```password_digest``` | string | not null |
| ```session_token``` | string | not null, indexed, unique |
| ```num_of_followers``` | integer | default: 0 |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

* index on ```username, unique: true```
* index on ```email, unique: true```
* index on ```session_token, unique: true```

## ```questions```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer| not null, primary key |
| ```title```| string | not null |
| ```author_id```| integer | not null, indexed, foreign key |
| ```num_of_followers``` | integer | default: 0 |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

* ```author_id``` references ```users(id)```
* index on ```:author_id```

## ```answers```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer| not null, primary key |
| ```body``` | text | not null |
| ```author_id```| integer | not null, indexed, foreign key |
| ```question_id```| integer | not null, indexed, foreign key |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

* ```author_id``` references ```users(id)```
* index on ```:author_id```
* ```question_id```references ```questions(id)```
* index on ```:question_id```

## ```votes```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer| not null, primary key |
| ```answer_id```| integer | not null, indexed, foreign key |
| ```user_id```| integer | not null, indexed, foreign key |
| ```upvote```| boolean | not null |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

* ```answer_id```references ```answers(id)```
* index on ```:answer_id```
* ```user_id```references ```user(id)```
* index on ```:user_id```

## ```comments```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer| not null, primary key |
| ```body``` | text | not null |
| ```author_id```| integer | not null, indexed, foreign key |
| ```answer_id```| integer | not null, indexed, foreign key |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

* ```author_id``` references ```users(id)```
* index on ```:author_id```
* ```answer_id``` references ```answers(id)```
* index on ```:answer_id```

## ```followers```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer| not null, primary key |
| ```user_id``` | integer | not null, indexed, foreign key |
| ```follower_id```| integer| not null, indexed, foreign key |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

* ```user_id``` references ```user(id)```
* ```follower_id``` references ```user(id)```
* index on ```[:user_id, :follower_id], unique: true```
* index on ```:follower_id

## ```topics```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer| not null, primary key |
| ```topic``` | string | not null, indexed, unique |
| ```num_of_follower```| integer| default: 0 |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

## ```topic_question_associations```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer| not null, primary key |
| ```topic_id``` | string | not null, indexed, foreign key |
| ```question_id```| integer| not null, indexed, foreign key |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

* ```topic_id``` references ```topics(id)```
* ```question_id``` references ```questions(id)```
* index on ```[:topic_id, :question_id], unique: true```
* index on ```:question_id

## ```topic_follower_associations```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer| not null, primary key |
| ```topic_id``` | integer | not null, indexed, foreign key |
| ```user_id```| integer| not null, indexed, foreign key |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

* ```topic_id``` references ```topics(id)```
* ```user_id``` references ```users(id)```
* index on ```[:topic_id, :user_id], unique: true```
* index on ```:user_id

## ```question_follower_associations```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer| not null, primary key |
| ```question_id``` | integer | not null, indexed, foreign key |
| ```user_id```| integer| not null, indexed, foreign key |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

* ```user_id``` references ```users(id)```
* ```question_id``` references ```questions(id)```
* index on ```[:question_id, :user_id], unique: true```
