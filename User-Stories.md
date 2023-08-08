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

## Posts

* As a user, I want to view all available posts.
  - When I'm on the `/`:
    - I expect to receive a list of all posts in the system.

* As a logged in user, I want to be able to create a new post to share my content.
  - I can write and submit a post, when I'm on the `/new-post` page :
    - I expect my post to be saved and viewable by others.

* As a logged in user, I want to update my posts when I need to make changes or corrections.
  - When I'm on the `/`, `/post/:postId`, or `/users/:userId/post` pages:
    -  I can click "Edit" to make permanent changes to post that I have posted.
      - So that I can fix any errors I make in my post.

* As a logged in user, I want the ability to delete my posts if I no longer want them to be available.
  - When I'm on the `/`, `/post/:postId`, or `/users/:userId/post` pages:
    - I can click "Delete" to permanently delete a post I have posted.
      - So that when I realize I shouldn't have publicly said something, I can easily remove it.

---