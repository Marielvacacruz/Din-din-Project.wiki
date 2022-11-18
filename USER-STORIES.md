# Authentication / Session
### Sign up
As a _**website user**_ I want to be able to create an account on Din-din so that I can make dinner reservations

**Acceptance Criteria**

When I visit the website I want to easily find a _sign-up button_ that when clicked, causes a modal to appear.
In this modal I should be able to quickly fill out my information (first name, last name, phone number, email and password + password verification), upon completion of all input fields and no validation errors I should be able to click submit and automatically get logged in.

  ### Log in
As an _**existing user**_ I want to use my login credentials to quickly log into the site in order to access the sites functionality 

**Acceptance Criteria**

When I visit the website I want to easily find a _login-up button_ that when clicked, causes a modal to appear.
In this modal I should be able to quickly fill out my information (a combination of phone number or email and password), upon completion of all input fields and no validation errors I should be able to click login and be logged in as an authenticate user.

  ### Log Out
As an _**existing and logged-in user**_ I want to be able to easily log out of the site when not using in order to protect my profile information

**Acceptance Criteria**

I want to easily locate the _sign-out button_ that when clicked, logs me out of my profile  

  ### Demo User
As a _**website user & tester**_ I want to be able to easily explore the site and have access to its functionalities without creating an account

**Acceptance Criteria**

When I visit the website I want to easily find a _demo user_ _button_ that when clicked, causes the login modal to appear with the demo user credentials filled out. I should be able to click submit and get logged in as the demo user.

***



# Reservations

  ### Create Reservation
As a _**logged-in user**_ I want to be able to make dinner reservations in order to secure a spot at a local restaurant on a busy night

**Acceptance Criteria**

When I am on the _homepage_ I want to easily look through and choose a restaurant through the listings. When I click on the restaurant card I am redirected to the _restaurants information page _where I can choose number of guests in my party, date of reservation and time-slot. Once time-slot is selected it causes a modal to appear with the details of my reservation and a _confirmation button._ 

Upon clicking confirmation button, modal changes to a confirmation modal that shows the details of my reservation with an _edit button_ and a _cancel button_ as well as a _done_ button to close modal. 

### See My Reservations 
As a _**logged-in user**_ I want to easily access all of my reservations via the navigation bar

**Acceptance Criteria**

When I use the nav bar there should be a _link to my reservations_ where upon clicking the link it navigates me to my reservation listings where I can see all of my upcoming reservations. 

### Edit Reservations 
As a _**logged-in user**_ I want to be able to edit a reservation if anything should change such as number of guests or time constraint

**Acceptance Criteria**

When I initially create the reservation, the confirmation modal should have the option to edit the reservation. I should also be able to edit from my _reservations page_ . Upon editing, changes should be reflected in my reservations page.


### Cancel Reservations 
As a _**logged-in user**_ I want to be able to cancel a reservation if anything is preventing me from attending 

**Acceptance Criteria**

When I initially create the reservation, the confirmation modal should have the option to cancel the reservation. I should also be able to cancel from my _reservations page_ . Upon canceling, the reservation should be cleared from my reservations page

***

# Reviews/Ratings

### Create a Review and Rate a Restaurant  
As a _**logged-in user**_ I want to be able to write a review and rate a restaurant to help inform the restaurant of guest experience and inform other users who may want to know more details of the dining experience.  

**Acceptance Criteria**

When I navigate to my _reservations page_ I should see an option to review/rate the restaurants that I have previously been to (past reservations). Upon clicking the **_'leave a review' button_** a _modal with the rating scale and a text review area_ should show up. I'd like to be able to be able to give the restaurant an overall _star-rating_. A submit review button should be available on this modal and when clicked I'd like confirmation that my review has been submitted/posted and modal should close.


### View/Edit and Delete a Review 
As a _**logged-in user**_ I want to have easy access to reviews I have posted via my user profile in order to edit or delete them.  

**Acceptance Criteria**

When I navigate to my user profile I should see a nav link to my _reviews page_. Every review I have posted should be listed with options to edit or delete my review. The edit option will open up the same modal as before but prefilled with my current review and will allow me to make edits. The delete button should confirm that my review has been deleted and should no longer be listed under my reviews. 


### See Reviews and Ratings on Restaurant details page
As a _**website user**_ I want to be able to read reviews and see the ratings of a restaurant to help inform my choice when deciding if I want to dine there.

**Acceptance Criteria**

When I visit the site I would like to see an overall star rating of each restaurant. When I click on a restaurant and am navigated to the restaurants information page I would to be able to read reviews other users have left. 
***


# Favorites

### Favorite/Like a Restaurant  
As a _**logged-in user**_ I want to be able to save a restaurant to my favorites list as a way to organize places I enjoy visiting and to have easy access to their information. 

**Acceptance Criteria**

When I am on the restaurants detail page I would like to see a 'save' type button with a symbol to indicate that I can add this to my favorites list. Upon clicking the button the color of the symbol should change to indicate the restaurant has been saved.

if I am NOT logged-in I should be redirected to a login page or a login modal

### View my Favorites 
As a _**logged-in user**_ I want to be able to view all of my favorites in one place
**Acceptance Criteria**

When I navigate to my user profile I want to see a link to my  _favorites page_ and upon clicking I should see a list of all the restaurants I have saved. 

### Remove Restaurant from Favorites
As a _**logged-in user**_ I want to be able to remove a restaurant from my favorites in case I change my mind. 

**Acceptance Criteria**

When I navigate to my _favorites page_  or am on the restaurant details page I should be able to click the 'save' button again and once again the color will change to indicate the restaurant is no longer in my favorites. It should no longer show up under my favorites tab. 
***

# Restaurants

### See a listing of restaurants by city 
As a **_website user_** I want to be able to easily explore restaurants by city

**Acceptance Criteria**

When I navigate to the splash page I should see a list of cities I can choose from, upon clicking a city I should be navigated to that cities restaurant listings. 

### View Restaurant Details 
As a _**website user**_ I want to easily view the details of a restaurant both on a restaurant card and a details page. 

**Acceptance Criteria**

When I am on the restaurant listings page each restaurant card should have minimum information about the restaurant (name, type of food, avg cost and avg star rating)  I want to be able to click on a restaurant card and be navigated to the details page of that restaurant where I can read more about the restaurant, see opening and closing times, website link, address, phone number etc.

### Add and Delete a Restaurant
As a _**logged_in user**_ I am able to add and delete a restaurant. 

**Acceptance Criteria**
As part of my navigation bar I should see a link or button to 'add' a restaurant, this pulls up the form for adding a new restaurant. 
When I am in my user profile I should see a tab for 'my restaurants' where I can view the restaurants I created with a button option to delete them. 

# Future Features:

# Payment Methods

### Add a Payment Method to User Profile 
As a **_logged_in user_** I want to be able to store a credit card on file that can be used by the restaurant to pay for my dining experience or for any 'no show' fees that the reservation may have. 

**Acceptance Criteria**

When I navigate to my user profile I should see a '_Payment Method tab'_ that will have an _'add credit card' button_. When clicked, a modal should pop up with form fields for my credit card information (card number, expiration date, cvv), a 'I am not a robot' verification and a 'save credit card' button. Upon clicking the save button my credit card details should be saved and hashed to keep my information secure.

### View and Delete Payment Method 
As a _**logged-in user**_ I want to be able to easily view all of my payment methods in order to delete if I choose to no longer use a particular credit card.

**Acceptance Criteria**

When I navigate to my user profile and click the payment method tab, all of my payments should be listed with only the last 4 digits of the credit card visible, and a _'remove payment'_ button. Upon clicking 'remove' the credit card should no longer appear on my payment methods tab. 
