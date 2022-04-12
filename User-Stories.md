## Landing Page
This is the page that users see before signing in.
- Users that aren't signed in will see the landing page, which contains a log in form, a link to a sign up form, and a demo user button.
- Users that aren't signed in will not be able to access any other features on the site until they sign in.
- Users that are signed in will have access to all functionalities of the site.

## Sign In
Signed in users will have access to all app functionalities.
- The landing page will show a sign in form that will have have a link ("Don't have an account?") that will lead to the sign up form.
- The sign in form will ask for a valid username and password.
- Error messages will render if:
-- user inputs blank field
-- inputted credentials are incorrect
- When users successfully enter valid credentials and click the "Log In" button, they will be redirected to the homepage.
- Once signed in, users will see:
-- A nav bar with categories, search bar, and other user related buttons.
-- A list of items on the home page.

##Sign Up
Unregistered users can sign up through a sign up form.

- Once the user navigates to the sign up form, there will be a link ("Already have an account?") that will lead them back to the sign in form
- Sign up acceptance criteria includes:
-- A valid email address that includes '@' and '.' with no spaces
-- A username
-- A password that has at least 6 characters
-- The confirm password field must match the first password field
- If any sign up acceptance criteria is not met, errors will display, and the form is then re-rendered with the user's filled fields to edit.
- After fulfilling acceptance criteria and clicking the "Sign Up" button, an account is created and the user is signed in with created credentials.

## Demo User
If users do not have an account and do not want to create an account, they can log in as a demo user to explore the site's functionality.

- A demo user login button is available on the log in page.