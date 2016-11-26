# Legend
## Terms
- Service Provider/Admin: the are we, the programmers of the HSKA ERP system. 
- Tenant: our customers, the users of our service
- User: the employees of the tenants
- Customer: the users/clients of the tenants
- Vendor: the vendors of the products for each tenant

## Services
- Account Service: handles the accounts of the tenants/clients of the HSKA ERP system
- Tenant Service: handles all the data of the tenants
- Customer Service: handles all the data of each customer of each tenant
- Product Service: handles all the product data of each tenant
- Vendor Service: handles all the vendors of all the products of each tenant
- User Service: handles all the users/employees of each tenant
- Task Service: handles all the task of each user
- Sales Service: handles and calculates the sales data of each tenant

***

# Must
## Admin Panel
* Account Service
  * Create a new account
  * Update account data
  * Upgrade account from prospect to customer
  * List all accounts
  * Add and removed services for a customer
  * Delete account

## User Panel
* Customer Service
  * Create a new customer
  * Edit customer data
  * Delete customer account
  * List all customers
  * List a single customer
* Product Service
  * Create a new product
  * Edit product data
  * Delete product
  * List all products
  * List a single product
* Vendor Service
  * Create a new vendor
  * Edit vendor data
  * Delete vendor
  * List all vendors
  * List a single vendor
* Sales Service
  * Create order
  * Edit order
  * Finish order
  * List orders for a customer
* User Service
  * Create a new user
  * Edit user data
  * Delete user
  * List all user
  * List a single user

# Should
* Client Service
  * Search for clients

* Product Service
  * Search for products
  * measurements
  * units

* Vendor Service
  * Search for vendors
  * discount
  * order history

# Could
* Account Service
  * Personal data of each tenant

* Task Service
  * Create a new task
  * Edit task data
  * Delete task
  * List all task
  * List a single task

* Sales Service
  * status update (open/finished)