# Database Schema

## 

|column name | data type | details|
|---|---|---|
|id| integer| not null, primary key|
|username| string| not null, indexed, unique |
|email | string | not null, indexed, unique |
|password_digest | string | not null |
|session_token | string|  not null |
| image_url| string| optional |
|created_at | datetime | not null |
|updated_at | datetime | not null |


## Products

|column name | data type | details|
|---|---|---|
|id| integer| not null, primary key|
|product_name | string| not null, indexed |
|overview | text | not null |
|description | text |not null |
| cost | float | not null, indexed |
| size | string | not null |
|created_at | datetime | not null |
|updated_at | datetime | not null |

## Images

|column name | data type | details|
|---|---|---|
|id| integer| not null, primary key|
| product_id | integer | not null, foreign key, indexed|
| image_url | string | not null |
|created_at | datetime | not null |
|updated_at | datetime | not null |

## Shopping Cart Items

|column name | data type | details|
|---|---|---|
|id| integer| not null, primary key|
|user_id | integer |not null, foreign key |
|product_id | integer |not null, foreign key|
|quantity | integer | not null |
|created_at | datetime | not null |
|updated_at | datetime | not null |

## Review

|column name | data type | details|
|---|---|---|
|id| integer| not null, primary key|
|user_id | integer |not null, foreign key|
|product_id | integer |not null, foreign key|
|rating |  integer |not null, range(0-5) | 
|comment | string |not null |
|created_at | datetime | not null |
|updated_at | datetime | not null |
 
