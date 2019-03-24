```javascript
{ 
  entities: 
           { users: {
                     id: 1,
                     email: tonyblair@uk.gov.com,
                     first_name: Tony,
                     last_name: Blair,
                     portfolio_value: 1000000, 
                     transactions: [5, 6, 10],
                     watchlist: [3, 8, 2]
                      },
             companies: {
                         id: 1,
                         name: "Goldman Sachs",
                         ceo: "David Michael Solomon",
                         employees: 36600,
                         headquarters: "New York, New York",
                         founded: 1869,
                         market_cap: 71.46,
                         pe_ratio: 7.71,
                         dividend_yield: 1.89 
                         },
             transactions: {
                            id: 1,
                            user_id: 1,
                            company_id: 1,
                            transaction_type: "buy",
                            price: 194.58,
                            shares: 350,
                            date: 01-01-2020,
                            },
             watchlist: {
                         id: 1,
                         user_id: 1,
                         company_id: 1,
                         },
              }
  errors: {
           login: ["Invalid username or password"],
           transaction: ["Insufficient funds"],
           search: ["Company not found"],
           watchlist: ["Company already in watchlist"]
           },
  ui: {
       loading: true
        },
  session: {
            id: 1
            } 
  }
}


```