## Login
As an unauthorized user, I want to be able to log in to the website via a form so that I can access my bookings and private information.

#### Questions
* Will the user enter a username or an e-mail address to log in?
  * Users will log in via e-mail OR username and password
* Which route(s) is/are used for login?
  * Users will log in via the `/login` route
* Where should the user be redirected to after login?
  * Users will be redirect to the homepage located at the `/` route
* What happens if the user doesn't exist yet or provides an incorrect password?
  * Users will receive an error that states `The provided credentials were invalid.`
* Does login utilize token- or session-based authentication?
  * User login will utilize session-based authentication

#### Acceptance Criteria
1. Given that I'm a logged-out user and
    * When I'm on the `/login` route
    * Then I will see a login form with an e-mail/username password field and a "Log in" button to submit the form.
2. Given that I'm a logged-out user and
    * When I try to fill out the form with invalid e-mail/username - password combination
    * Then I will see an error message that displays `The provided credentials were invalid.`
3. Given that I'm a logged-out user and
    * When I try to fill out the form with an e-mail/username that does not exist in the database
    * Then I will see an error message that displays `The provided credentials were invalid.`
4. Given that I'm a logged-out user and
    * When I try to fill out the form and submit with a valid e-mail/username - password combination
    * Then I will be redirected to the homepage located at the `/` route
5. Given that I'm a logged-in user and
    * When I refresh the homepage located at the `/` route
    * Then I will remain logged in
6. Given that I'm a logged-in user and
    * When I navigate to the `/login` route
    * Then I will be redirected to the homepage located at the `/` route

## Sign-up
As an unauthorized user, I want to be able to create an account for the website via a sign-up form so that I can create bookings at certain gyms for my desired dates

#### Questions
 * Will the user enter a username and an e-mail address to sign up?
   * Users will sign up with both a username and an e-mail address
 * Will we confirm their password during sign up?
   * Users will have to confirm their own password
 * What routes will we use during sign up?
   * Users will be directed to sign-up form located at the `/register` route
 * Where should they be redirected to after sign up?
   * Users will be directed to the homepage located at the `/` route
 * What happens if the user with the username or e-mail already exists?
   * Display the message `[Username] / [E-mail] already exists.`
 * What happens if the user enters the wrong password confirmation?
   *Display the message `Passwords do not match.`

#### Acceptance Criteria
1. Given that I'm a user who has not signed up yet and
   * When I'm on the /signup route
   * Then there will be a signup form with an email, username, password field, confirm password field and a "Sign Up" button to submit the form
2. When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
   * Then at the top of the form, I will see a red message `[Username] / [E-mail] already exists.`
3. When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
   * Then at the top of the form, I will see a red message Password must be at least 6 characters long.
4. When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
   * Then I will be redirected to the homepage at the `/` route
5. Given that I am a user that just signed up
   * When I refresh the homepage at the `/` route
   * Then I will still be logged in
