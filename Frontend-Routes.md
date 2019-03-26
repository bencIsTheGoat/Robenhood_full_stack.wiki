**Splash Page**
*     /
    * Displays login and signup options with graphics (if logged out)
    * Components:
    *     home_component

**Login Page**
*     /login
    * Displays login form
    * Components:
    *     login_form, login_form_container

**Sign Up Page**
*     /signup
    * Displays signup form
    * Components:
    *     signup_form, signup_form_container

**Home Page**
*     /home
    * Displays users portfolio performance information on chart
    * Displays list of stocks owned to the right of chart with all stocks on watchlist directly under
    * Displays list of news updates directly under the chart
    * Components:
    *     graph, graph_container, top_graph, graph_buttons
    *     stock_index, stock_index_container, stock_index_item
    *     watchlist, watchlist_container, watchlist_item
    *     news, news_container, news_item

**Stock Show Page**
*     /:ticker
    * Displays individual stock performance on chart
    * Displays buy/sell form to the right of the chart
    * Displays stock information directly under the chart
    * Displays ownership statistics information under chart if stock is owned
    * Components:
    *     graph, graph_container, top_graph, graph_buttons
    *     transaction_form, transaction_form_container
    *     company_info, company_info_container
    *     news, news_container, news_item

**Account**
*     /account
    * Displays portfolio information
    * Displays list of stocks owned with purchase data
    * Components
    *     account_info, account_info_container, port_val, stock_list