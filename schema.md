# Database Schema

## ```users```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer | not null, primary key |
| ```username```  | string  |   not null, indexed, unique |
| ```email``` | string  |   not null, indexed, unique |
| ```password_digest``` | string | not null |
| ```session_token``` | string | not null, indexed, unique |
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
| ```body``` | text | not null |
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

## ```topic_associations```

| column name   | data type  | details  |
| ------------- | ------------- | ----- |
| ```id``` | integer| not null, primary key |
| ```topic``` | string | not null, indexed, unique |
| ```question_id```| integer| not null, indexed |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

* index on ```[:topic, :question_id], unique: true```

