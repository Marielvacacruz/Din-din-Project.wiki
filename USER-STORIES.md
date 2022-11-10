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
