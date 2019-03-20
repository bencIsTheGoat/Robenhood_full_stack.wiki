## Users Table
|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|email|string|not null, indexed, unique|
|password_digest|string|not null, unique|
|session_token|string|not null, indexed, unique|
|portfolio_value|integer|default: 1000|
* id is primary key
* email, password_digest, password_digest are unique
* email and session_token are indexed
## Companies Table
|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|name|string|not null, indexed|
|ticker|string|not null, indexed|
|price|float|not null|
|description|text||
|ceo|string||
|employees|integer||
|headquarters|string||
|founded|integer||
|market_cap|float||
|pe_ratio|float||
|dividend_yield|float||
* id is primary key
* name and ticker are indexed
## Transactions Table
|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|company_id|integer|not null, foreign key|
|transaction_type|string|not null|
|price|float|not null|
|shares|integer|not null|
* company_id is foreign key association to companies table
## Watchlist Table
|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|user_id|integer|not null, foreign key|
|company_id|integer|not null, foreign key|
* user_id is foreign key association to users table
* company_id is foreign key association to companies table
