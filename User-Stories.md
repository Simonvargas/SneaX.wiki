# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, first name, last name, date of birth, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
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

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

## Dashboard + Profile

### Asset/stock Search

* As a logged in user, a user can search for items by brand through a search bar. 
   * Users can access item's detail page by clicking on results

### Item Panel

* As a logged in user, you can view the shares that you purchased or added to your watchlist.
  * When I'm on the `/dashboard` page:
    * I can view my purchased Sneax and my watchlist. 
      * A user is able to click on each and take you to the item's page.

### Watchlist

* As a logged in user, I want to be able to post, edit or delete my watchlist.
  * When I'm on the `/dashboard` page:
   * I can view items on my watchlist.
    * I can post a new watchlist.
     * I can click "Edit" to make permanent changes to my watchlist name.
      * I can delete my watchlist.

## sneax/:id

### Buying shares of SneaX

* As a logged in user, I want to be able to specified the number of shares I want to purchase and view the price.

### Selling shares of SneaX

* As a logged in user, I want to be able to sell my shares of SneaX by clicking the sell button.
  * When I'm on the `/item/:id` page:
    * I can click "Sell" to permanently sell the shares I have bought.

### Adding to watchlist

* As a logged in user, I want to be able to add SneaX to my watchlist by clicking on the add to list button.

### deleting from watchlist

* As a logged in user, I want to be able to remove a SneaX from my watchlist by clicking on the remove from watchlist button.