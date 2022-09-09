### Restaurant platform for serving and ordering food


## Product goals

#### Consumer capabilities:
Find a restaurant, view its menu, and get info about it. Order food.

#### Owner capabilities:
Add your restaurant, manage restaurants.

#### Everyone capabilities:
Personal account, order history.


## Functionality

### Architecture
The product has a client-server architecture.

Backend is developed in Python using Pyramid framework.

Frontend is developed in React using Material UI framework.

Database engine is Postgres


### User roles

* Unauthorized
  * Sign up
  * Sign in
  * Choose a restaurant
  * Add items to cart

* Client
  * Submit order
  * Decline order
  * Add profile photo
  * Reorder
  * Create restaurant

* Owner
  * Archive restaurant
  * Edit restaurant
  * Edit menu
  * Delete dishes from menu
  * Sort menu list dishes
  * Add menu item
  * Change menu status
  * Create menu
  * Add/Delete waiter
  * Add/Delete administrator

* Moderator
  * Approve/Disapprove restaurant
  * Restore restaurant
  * Change user status
  * Change owner status

* Admin
  * Add moderator
  * Change moderator status
  

* Administrator
  * Accept order
  * Assign order


* Waiter
  * Start order
  * Close order

## Unavailable Functionality
*   Change languages
*   Upload images
*   Remove user
*   Add item in menu
*   Delete dish from menu
*   Sorting data

## Technical Capabilities
*   Register user
*   Create restaurant
*   Create menu
*   Add/modify info
*   Create moderator
*   Create administrator
*   Create waiter
*   Make an order

## Deployment
*   Deploy on: localhost / virtual machine / docker
*   Requirements: Python + PIP
*   Steps to local deploy: See [product repo](https://bitbucket.org/katemalash/easyrest/src/master/)
*   Steps to remote deploy: [Deployment on AWS]()


  If you deploy Easyrest on docker:
*   change local port 8880 to 3000 for frontend container in file "docker-compose.yml"
*   change "sqlalchemy.url" accordingly to the hint in "development.ini" file