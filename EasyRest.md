## Restaurant platform for serving and ordering food

### Product goals ( for consumers / workers / owners )
*   Order food
*   Сustomer service
*   Add restaurants. Sell food. 
*   Hiring workers

### Functionality ( for simple user / architect / business )
*   Architecture (Frontend /  Backend / DB)
*   Roles (6 roles)
*   Components/Modules (Reg, restaurants, menues, categories...)

### Technical Capabilities
*   Register user
*   Add info
*   Make an order
*   Languages (NO)

### Deployment
*   Allocation
*   Requirements
*   Steps  to deploy

  Product Repo:
  [(https://bitbucket.org/katemalash/easyrest/src/master/)](https://bitbucket.org/katemalash/easyrest/src/master/)

  If you deploy Easyrest on docker:
*   change local port 8880 to 3000 for frontend container in file "docker-compose.yml"
*   change "sqlalchemy.url" accordingly to the hint in "development.ini" file