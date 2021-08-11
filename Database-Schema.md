# `Users`
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| email | string | not null, unique |
| first_name | string | not null, unique |
| last_name | string | not null, unique |
| user_name | string | not null, unique |
| hashed_password |  string  | not null |
| date_of_birth | date | not null|
| wallet | integer |             |
| created_at |  date  | not null |
| updated_at |  date  | not null |

* User hasMany SneaX
* User hasMany watchlist
* User hasMany Tokens

# `SneaX`
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string | not null|
| market_price | int | not null |
| image | string | not null |
| details | string | not null |
| brand_name| string | not null |
| created_at | date | not null |
| updated_at | date | not null |

* SneaX belongsTo User

# `Shares`
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| user_id | integer | not null |
| sneax_id | integer | not null |
| price_per_share | Integer | not null |
| number_of_shares | Integer | not null |
| created_at |  date  | not null |
| updated_at |  date  | not null |

* Shares belongs to User

# `Watchlist` 
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| list_name| string | not null |
| user_id | integer | not null |
| created_at | date | not null |
| updated_at | date | not null |

* Watchlist belongsTo User
* Watchlist hasMany watch

# `Watch` 
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| list_id| integer | not null |
| sneax_id | integer | not null |
| created_at | date | not null |
| updated_at | date | not null |

* Watch belongsTo Watchlist

<img width="548" alt="Screen Shot 2021-08-10 at 7 02 18 PM" src="https://user-images.githubusercontent.com/42120659/128945729-5c2a5730-6218-411c-95af-accb450b5aae.png">