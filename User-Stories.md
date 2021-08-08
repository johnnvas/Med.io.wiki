# User Stories

## Users

### Signup
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, full name, date of birth, medical conditions, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass
        * and repopulate the form with my valid entries (except my password).
        * and prompt me on which required fields I need to fill out.
    * So that I can try again without needing to refill forms I entered valid data into.

* As an unregistered and unauthorized doctor, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, full name, date of birth, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass
        * and repopulate the form with my valid entries (except my password).
        * and prompt me on which required fields I need to fill out.
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on the `/` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Demo Doctor
* As an unregistered and unauthorized doctor, I would like an easy-to-find and clear button on the `/` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

### Profile
* As a logged in user, I want to go to a page that shows all of my patient cards.
  * While on the '/patientcards' page:
    * I can see all the patient cards i have created
    * I can delete one of my patient cards
    * I can update my patient card

### Patient Cards
* As a user, I would like to create a patient card and delete a patient card.
  * While on the feed:
    * I can see all my patient cards 
  * While on my patient card:
    * I can edit the patient comment
    * I can delete the patient card

### Doctor Feed
* As a logged in doctor, I would like to view all the available patient cards
  * While on the feed:
    * I can see all the patient cards 
  * While on a patient card:
    * I can create a patient diagnosis
    * I can edit the patient diagnosis
    * I can delete the patient diagnosis

### Patient Comments
* As a user, I want to be able to comment on my patient card to give additional information to the doctor(s).
  * While on a patient card:
    * I can edit my comment
    * I can delete my comment

### Errors
* As a user, when there is an error, I want to be taken to a error page
  * While on the error page:
    * I can click on a button that takes me back to the feed
