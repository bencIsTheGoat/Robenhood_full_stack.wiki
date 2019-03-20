## Users Table
|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|email|string|not null, indexed, unique|
|password_digest|string|not null, unique|
|session_token|string|not null, indexed, unique|
|portfolio_value|float|default: 1000000|
|created_at|datetime|not null|
|updated_at|datetime|not null|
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
|created_at|datetime|not null|
|updated_at|datetime|not null|
* id is primary key
* name and ticker are indexed
## Transactions Table
|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|user_id|integer|not null, foreign key, indexed|
|company_id|integer|not null, foreign key, indexed|
|transaction_type|string|not null|
|price|float|not null|
|shares|integer|not null|
|date|datetime|not null|
|portfolio_value|float|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* user_id is foreign key association to users table
* company_id is foreign key association to companies table
* user_id and company_id are both indexed
## Watchlist Table
|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|user_id|integer|not null, foreign key, indexed|
|company_id|integer|not null, foreign key, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* user_id is foreign key association to users table
* company_id is foreign key association to companies table
* user_id and company_id are both indexed