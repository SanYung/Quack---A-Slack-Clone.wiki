# Postgres Database Schema

## ```users```
| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| ```id```              | integer   | not null, primary key     |
| ```username```        | string    | not null, indexed, unique |
| ```email```           | string    | not null, indexed, unique |
| ```password_digest``` | string    | not null                  |
| ```session_token```   | string    | not null, indexed, unique |
| ```created_at```      | datetime  | not null                  |
| ```updated_at```      | datetime  | not null                  |

* index on ```username, unique: true```
* index on ```email, unique: true```
* index on ```session_token, unique: true```

## ```channels```
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| ```id```          | integer   | not null, primary key |
| ```title```       | text      | not null              |
| ```user_id```     | integer   | not null, foreign key |
| ```created_at```  | datetime  | not null              |
| ```updated_at```  | datetime  | not null              |

* ```user_id``` references ```users```
* index on ```user_id```
* index on ```title, unique: true```

## ```posts```
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| ```id```          | integer   | not null, primary key |
| ```body```        | text      | not null              |
| ```user_id```     | integer   | not null, foreign key |
| ```channel_id```  | integer   | not null, foreign key |
| ```created_at```  | datetime  | not null              |
| ```updated_at```  | datetime  | not null              |

* ```user_id``` references ```users```
* index on ```user_id```
* ```channel_id``` references ```channels```
* index on ```channel_id```
