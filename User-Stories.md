## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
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

## **Products**

* As a user, I want to view all available products.
  - When I'm on the `/products`:
    - I expect to see a grid or list of products available on the platform.
  
* As a logged-in user, I want to view detailed information about a specific product.
  - When I'm on the `/products/:productId` page:
    - I expect to see detailed information about the product, including images, price, and reviews.

* As a logged-in user who has the privilege to sell, I want to add a new product to the platform.
  - When I'm on the `/products/add` page:
    - I can fill out a form to submit details about the product, including uploading images.
    - I expect the product to be available for other users to view and purchase once I submit it.

* As a logged-in user, I want to edit the details of the products I have added.
  - When I'm on the `/products/:productId/edit` page:
    - I can modify product details and save the changes.
      - So I can update the price, description, or other attributes if needed.

* As a logged-in user, I want to delete products I've added if they're no longer available or for any other reason.
  - When I'm on the `/products/:productId` or `/my-products` pages:
    - I can click "Delete" next to a product I've added.
      - Ensuring the product is no longer listed on the platform.

* As a user, I want to search for products by their name or description.
  - When I'm on the `/products` or any page with a search bar:
    - I can enter a query and receive relevant product results on the `/search` page.
  
* As a logged-in user, I want to review a product.
  - When I'm on the `/products/:productId` page:
    - I can write and submit a review about the product.
      - So that other users can benefit from my experience with the product.
## **Shopping Cart and Transactions**

* As a logged-in user, I want to add products to my shopping cart.
  - When I'm on the `/products/:productId` page:
    - I can click "Add to Cart" to place the product in my shopping cart.

* As a logged-in user, I want to view all products I've added to my cart.
  - When I'm on the `/my-cart` page:
    - I expect to see a list or grid of all products I've added, with the option to adjust quantities or remove products.

* As a logged-in user, I want to remove products from my shopping cart.
  - When I'm on the `/my-cart` page:
    - I can click "Remove" next to a product to take it out of my cart.

* As a logged-in user, I want to complete a transaction and purchase items in my cart.
  - When I'm on the `/checkout` page:
    - I can provide payment details and confirm my order, turning my cart into a completed transaction.

* As a logged-in user, I want to view my past orders.
  - When I'm on the `/my-orders` page:
    - I can see a list of all my completed transactions and their details.

## **Reviews**

* As a logged-in user, I want to post reviews on products.
  - When I'm on the `/products/:productId` page:
    - I can write and submit my review for the product.

* As the author of a review, I want to edit or delete my reviews.
  - When I'm viewing a product on the `/products/:productId` page:
    - I can modify or remove reviews I've previously submitted.

* As a user, I want to view reviews of products.
  - When I'm on the `/products/:productId` page:
    - I expect to see all reviews submitted for the product.

## **Favorites**

* As a logged-in user, I want to mark products as my favorites.
  - When I'm on the `/products/:productId` page:
    - I can click "Add to Favorites" to save the product to my favorites list.

* As a logged-in user, I want to view and manage my favorite products.
  - When I'm on the `/my-favorites` page:
    - I see all products I've marked as favorites, and I can remove them if I choose.

## **Images**

* As a product owner, I want to add multiple images to my product listings.
  - When I'm adding or editing a product on the `/products/add` or `/products/:productId/edit` pages:
    - I can upload multiple images to showcase the product.

* As a logged-in user (if allowed), I want to include images in my product reviews.
  - When I'm writing a review on the `/products/:productId` page:
    - I can attach images relevant to my review.

## **Past Orders & Reorder**

* As a logged-in user, I want to view my past orders.
  - When I'm on the `/my-orders` page:
    - I see a list of all my completed transactions with their details.

* As a logged-in user, I want the ability to reorder from my past transactions.
  - When I'm on the `/my-orders` page:
    - I can click "Reorder" next to a past order to quickly add those products back to my shopping cart.

