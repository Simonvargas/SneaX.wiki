# `Users`
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| email | string | not null, unique |
| first_name | string | not null, unique |
| last_name | string | not null, unique |
| user_name | string | not null, unique |
| hashed_password |  string  | not null |
| created_at |  date  | not null |
| updated_at |  date  | not null |

* User hasMany stock items

# `Cash`
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| user_id | string | not null |
| cash | string | not null |
| created_at | date | not null |
| updated_at | date | not null |

# `Items`
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| name | string | not null|
| market_price | int | not null |
| image | string | not null |
| details | string | not null |
| brand_id | Integer |  not null |
| created_at | date | not null |
| updated_at | date | not null |

# `Portfolio`
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| user_id | string | not null, unique |
| token_id | string | not null, unique |
| number_of_tokens | Integer | not null, unique |
| created_at |  date  | not null |
| updated_at |  date  | not null |

Porfolio belongs to User

# `Watchlist` 
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| list_name| string | not null |
| user_id | integer | not null |
| stock_item_id | integer | not null |
| created_at | date | not null |
| updated_at | date | not null |

* Watchlist belongsTo User

# `Brands/Categories`
| column name | datatype | details |
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| type/brand | string | not null |
| created_at | date | not null |
| updated_at | date | not null |

* Categories hasMany stock items