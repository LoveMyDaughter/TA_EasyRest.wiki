## Restaurant platform for serving and ordering food


### Product goals
#### Consumer capabilities:
Find a restaurant, view its menu, and get info about it. Order food.
#### Owners capabilities:
Add your restaurant, manage restaurants
#### Everyone capabilities:
Personal account, order history, 


### Functionality
#### Architecture
The product has a client-server architecture

Backend is developed in Python using Pyramid framework

Frontend is developed in React using Material UI framework

Database engine is Postgres

#### User roles
* Unauthorized
* * Registration
* * Log in
* * Choose restaurant
* * Add item to cart

* Client
* * Log in
* * Choose restaurant
* * Add item to cart
* * Submit order
* * Delete order (submitted)
* * Decline order (unsubmitted)
* * Add profile photo
* * Reorder
* * Create restaurant

* Owner
* * Log in
* * Choose restaurant
* * Add item to cart
* * Submit order
* * Delete order (submitted)
* * Decline order (unsubmitted)
* * Add profile photo
* * Reorder
* * Create restaurant
* * Archive restaurant
* * Manage restaurant

* Moderator
* * Log in
* * Choose restaurant
* * Add item to cart
* * ~~Submit order~~
* * ~~Delete order (submitted)~~
* * ~~Decline order (unsubmitted)~~
* * ~~Reorder~~
* * Restore (archived) restaurant
* * Change rest. status (Approve/Disapprove)
* * Change client status (ban/unban)
* * Change owner status (ban/unban)

* Admin
* * Log in
* * Choose restaurant
* * Add item to cart
* * ~~Submit order~~
* * ~~Delete order (submitted)~~
* * ~~Decline order (unsubmitted)~~
* * ~~Reorder~~
* * Change client status (ban/unban)
* * Change owner status (ban/unban)
* * Change moderator status (ban/unban)
* * Add moderator

* Administrator
* * Log in
* * Choose restaurant
* * Add item to cart
* * Accept order
* * Assign order

* Waiter
* * Log in
* * Choose restaurant
* * Add item to cart
* * Start order
* * Close order

### Technical Capabilities
*   Register user
*   Create restaurant
*   Add/modify info
*   Make an order
*   Languages (NO)

### Deployment
*   Deploy on: localhost / virtual machine / docker
*   Requirements: Python + PIP
*   Steps to deploy: See product repo

  Product Repo:
  [(https://bitbucket.org/katemalash/easyrest/src/master/)](https://bitbucket.org/katemalash/easyrest/src/master/)

  If you deploy Easyrest on docker:
*   change local port 8880 to 3000 for frontend container in file "docker-compose.yml"
*   change "sqlalchemy.url" accordingly to the hint in "development.ini" file