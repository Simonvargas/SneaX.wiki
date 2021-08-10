# Users
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| email | string | not null, unique |
| first_name | string | not null, unique |
| last_name | string | not null, unique |
| user_name | string | not null, unique |
| hashed_password |  string  | not null |
| createdAt |  date  | not null |
| updatedAt |  date  | not null |

* User hasMany stock items

# Stockitems
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string(255) | not null|
| price | int | not null |
| image | varchar | not null |
| image | string |  not null |
| date | datetime | not null |
| address| string(255) | not null |
| city| string(255) | not null |
| state | string(255) | not null |
| capacity | int | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* Events belongsTo User
* Events hasMany Registration
* Events belongsTo Categories

# Watchlist 
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| userId | integer | not null |
| stockItemId | integer | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* Watchlist belongsTo User

# Categories
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| type/brand | varchar | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* Categories hasMany stock items