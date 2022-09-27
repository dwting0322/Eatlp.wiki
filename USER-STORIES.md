# Users

Sign up - As a new visitor to the site, users can create an account using our sign-up form. Signed out users will only be able to view the welcome/splash page. 

Demo - A demo user will be available for those who do not wish to go through the registration process. Signing in with the Demo will allow visitors to use the full function of the site as if they were logged in. 

Login In - Users with an account will be able to log in.

Log Out - Users who are logged in can log out and be directed to the splash page. 

### Acceptance Criteria:
* Page should be attractive
* Page should clearly show buttons on the page for each
* Log in, Demo, and signup buttons should be easily accessible


# Business
Logged in users, including the Demo user, can clearly see a button that allows them to create an new business.
This button will show them a form to input all information needed. A create business button will successfully create the business once all fields are filled out properly; validations will ensure that data is legitimate, and an error warning will be displayed when it is not.

Logged in users can also view their business created, comment on businesses, and like businesses from other users. Users who are not logged in will be unable to engage with businesses in this way. 

Logged in users will be able to edit the details of only those businesses they have created.

Logged in users will be able to delete businesses that only they have created. 

### Acceptance Criteria:
* A gallery of businesses will display beautifully on a home page.
* Users can click on a business in order to see it’s information: a larger image, the description, likes, and comments.
* Logged in users can comment on and/or like businesses.
* Logged out users will be redirected to home page; they will not be allowed to create, comment or like.
* Edit and delete functions will only be enabled if the user is the owner/creator of the business.



# Comment 
Logged in users, including the Demo user, can clearly see a comment field that allows them to comment on a business.
A post review button will successfully allow users to post comments when they write a comment and rating.
Logged in users can read comments posted by themselves and other users. 

### Acceptance Criteria:
* All businesses will have an accompanying text field where comments can be made.
* A post review button will become active after users input comment and rating.
* The post review button will submit the text field and the user will see their comment.
* Comments can be deleted if the user is the owner of the comment.
* Comments can be read by anyone, logged in or out.
* An update button will be visible to only those who own the comment. When pressed, users will be allowed to change the text of their comment and resubmit it.



# Likes 
Logged in users, including the Demo user, can like businesses by clicking on a like icon. Users can click the same icon to effectively ‘unlike’ the business, removing the like. Users can only unlike business of their own likes. All businesses will show a tally of their likes. This tally will increment by one when a user likes a business; it will decrement by one when the same user decides to unlike a business. 
Users can only like a business one time.

### Acceptance Criteria:
* Likes will only be functional when a user is logged in.
* Business will maintain a dynamic tally of their likes.
* A user cannot like a business more than once.