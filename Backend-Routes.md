**User Routes**

|Request|Route|Info|
|-------|-----|----|
|GET|/api/users/:id|returns specific user info|
|POST|/api/users|returns new user info to be added to database|

**Session Routes**

|Request|Route|Info|
|-------|-----|----|
|POST|/api/session|login user|
|DELETE|/api/session|logout user|

**Transactions Routes**

|Request|Route|Info|
|-------|-----|----|
|GET|/api/transactions|returns transactions made by user|
|POST|/api/transactions|adds transaction to database|

**Companies Routes**

|Request|Route|Info|
|-------|-----|----|
|GET|/api/companies/:id|return specific company info|
|POST|/api/companies|adds company to database|
|PATCH|/api/companies/:id|updates specific company information|

**Watchlist Routes**

|Request|Route|Info|
|-------|-----|----|
|GET|/api/watchlists/:user_id|return user's watchlist|
|POST|/api/watchlists/:watchlist_id/company/:id|adds watchlist item to database|
|DELETE|/api/watchlists/:watchlist_id/company/:id|removes watchlist item from database|