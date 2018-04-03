# Database Schema

## ```User```

|column name | data type | details|
|---|---|---|
|```id```| integer| not null, primary key|
|```username```| string| not null, indexed, unique |
|```email``` | string | not null, indexed, unique |
|```password_digest ```| string | not null |
|```session_token ```| string|  not null, indexed |
| ```image_url```| string| not null |
|```created_at ```| datetime | not null |
|```updated_at ```| datetime | not null |

* Index on ```username```, unique: true
* Index on ```session_token```, unique: true

## ```Products```

|column name | data type | details|
|---|---|---|
|```id```| integer| not null, primary key|
|```user_id ```| integer |not null, indexed, foreign key |
|```product_name``` | string| not null, indexed |
|```overview``` | text | not null |
|```description``` | text |not null |
|``` cost``` | float | not null, indexed |
|``` size``` | string | not null |
|```created_at``` | datetime | not null |
|```updated_at``` | datetime | not null |

* Index on ```user_id```, unique: true
* Index on ```product_name```
* Index on ``` [user_id, product_name] ``` unique: true
* ```user_id``` references ```User```


## ```Images```

|column name | data type | details|
|---|---|---|
|```id```| integer| not null, primary key|
| ```product_id``` | integer | not null, foreign key, indexed|
| ```image_url``` | string | not null |
|```created_at``` | datetime | not null |
|```updated_at``` | datetime | not null |

* Index on ```product_id```, unique: true
* ```product_id``` references ```Products```

## ```Shopping Cart Items```

|column name | data type | details|
|---|---|---|
|```id```| integer| not null, primary key|
|```user_id ```| integer |not null, indexed, foreign key |
|```product_id ```| integer |not null, indexed, foreign key|
|```quantity``` | integer | not null |
|```created_at ```| datetime | not null |
|```updated_at ```| datetime | not null |

* Index on ```user_id```, unique: true
* Index on ```product_id```, unique: true
* Index on ```[user_id, product_id]``` unique: true
* ```product_id``` references ```Products```
* ```user_id``` references ```User```

## ```Review```

|column name | data type | details|
|---|---|---|
|```id```| integer| not null, primary key|
|```user_id``` | integer |not null, indexed, foreign key|
|```product_id``` | integer |not null, indexed, foreign key|
|```rating``` |  integer |not null, range(0-5) |
|```comment``` | string |not null |
|```created_at``` | datetime | not null |
|```updated_at``` | datetime | not null |

* Index on ```user_id```, unique: true
* Index on ```product_id```, unique: true
* Index on ```[user_id, product_id]``` unique: true
* ```product_id``` references ```Products```
* ```user_id``` references ```User```