## Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/signup



## Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/login

## Get all Business

Returns all Business by all users.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/businesses
 

## Get all Business owned by the Current User

Returns all Business owned by Current User.

* Request
  * Method: GET
  * URL: /api/businesses/current


## Get details of a Business from an id

Returns detail of the Business by business ID.

* Request
  * Method: GET
  * URL: /api/businesses/:business_id


## Create a Business

Create a new Business.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/businesses/new-business
 

## Edit a business

User can edit owned Business.

* Require Authentication: True
* Request
  * Method: PUT
  * URL: /api/businesses/:business_id


## Delete a business

User can delete owned Business.

* Require Authentication: True
* Request
  * Method: DELETE
  * URL: /api/businesses/:business_id
  

## Get all review by a Business's id

User can view the business's reviews

* Require Authentication: False
* Request
  * Method: GET
  * URL: /api/businesses/:business_id/reviews


## Create a review for a Business based on the Business's id

Logged in user can review on a Business

* Require Authentication: True
* Request
  * Method: POST
  * URL: /api/businesses/:business_id/reviews
  

## Edit a Review

User can edit the owned Review on a Business.

* Require Authentication: True
* Request
  * Method: PUT
  * URL: /api/businesses/:business_id/reviews/:review_id
  

## Delete a Review

Logged in user can delete the owned Review on a Business.

* Require Authentication: True
* Request
  * Method: DELETE
  * URL: /api/businesses/:business_id/reviews/:review_id
  





