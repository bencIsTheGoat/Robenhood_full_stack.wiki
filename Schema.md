## Users Table
|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|email|string|not null, indexed, unique|
|first_name|string|not null, indexed|
|last_name|string|not null, indexed
|password_digest|string|not null, unique|
|session_token|string|not null, indexed, unique|
|portfolio_value|float|default: 1000000, not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* id is primary key
* email, password_digest, password_digest are unique
* first_name, last_name, email and session_token are indexed
* user has_many transactions
* user has_one watchlist
* user has_many companies thru :transactions with source :company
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
* company has_many transactions
* company has_many watchlists
## Transactions Table
|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|user_id|integer|not null, foreign key, indexed|
|company_id|integer|not null, foreign key, indexed|
|transaction_type|string|not null|
|price|float|not null|
|shares|integer|not null|
|portfolio_value|float|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* transaction belongs_to user with foreign_key of user_id
* transaction belongs_to company with foreign_key of company_id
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
* watchlist belongs_to user
* watchlist belongs_to company
* user_id and company_id are both indexed