# Database Schema

## ```users```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer | not null, primary key |
| ```username```  | string  |   not null, indexed, unique |
| ```email``` | string  |   not null, indexed, unique |
| ```password_digest``` | string | not null |
| ```session_token``` | string | not null, indexed, unique |
| ```num_of_followers``` | integer | not null |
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
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

* ```author_id``` references ```users```
* index on ```author_id```

## ```answers```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer| not null, primary key |
| ```body``` | text | not null |
| ```author_id```| integer | not null, indexed, foreign key |
| ```question_id```| integer | not null, indexed, foreign key |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

* ```author_id``` references ```users```
* index on ```author_id```
* ```question_id```references ```questions```
* index on ```question_id```

## ```comments```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer| not null, primary key |
| ```body``` | text | not null |
| ```author_id```| integer | not null, indexed, foreign key |
| ```answer_id```| integer | not null, indexed, foreign key |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

* ```author_id``` references ```users```
* index on ```author_id```
* ```answer_id``` references ```answers```
* index on ```answer_id```

## ```followers```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer| not null, primary key |
| ```user_id``` | integer | not null, indexed |
| ```follower_id```| integer| not null, indexed |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

* index on ```[:user_id, :follower_id], unique: true```

## ```topics```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer| not null, primary key |
| ```topic``` | string | not null, indexed, unique |
| ```num_of_follower```| integer| not null |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

## ```topic_question_associations```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer| not null, primary key |
| ```topic_id``` | string | not null, indexed |
| ```question_id```| integer| not null, indexed |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

* index on ```[:topic_id, :question_id], unique: true```


## ```topic_follower_associations```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer| not null, primary key |
| ```topic_id``` | integer | not null, indexed |
| ```user_id```| integer| not null, indexed |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

* index on ```[:topic_id, :user_id], unique: true```
