**User Routes**

|Request|Route|Info|
|-------|-----|----|
|GET|/api/users/:id|returns specific user info|
|POST|/api/users|returns new user info to be added to database|

**Session Routes**

|Request|Route|Info|
|-------|-----|----|
|POST|/api/session|login user|
|DELETE|/api/session/|logout user|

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
|DELETE|/api/companies|removes company from database|
|PATCH|/api/companies/:id|updates specific company information|

**Watchlist Routes**

|Request|Route|Info|
|-------|-----|----|
|GET|/api/users/:id/watchlist/:id|return company on watchlist|
|POST|/api/users/:id/watchlist|adds watchlist item to database|
|DELETE|/api/users/:id/watchlist/:id|removes watchlist item from database|
|PATCH|/api/users/:id/watchlist/:id|updates watchlist info in database|