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


