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
  - user inputs blank field
  - inputted credentials are incorrect
- When users successfully enter valid credentials and click the "Log In" button, they will be redirected to the homepage.
- Once signed in, users will see:
  - nav bar with categories, search bar, and other user related buttons.
  - list of items on the home page.

## Sign Up
Unregistered users can sign up through a sign up form.
- Once the user navigates to the sign up form, there will be a link ("Already have an account?") that will lead them back to the sign in form
- Sign up acceptance criteria includes:
  - valid email address that includes '@' and '.' with no spaces
  - username
  - password that has at least 6 characters
  - confirm password field that must match the first password field
- If any sign up acceptance criteria is not met, errors will display, and the form is then re-rendered with the user's filled fields to edit.
- After fulfilling acceptance criteria and clicking the "Sign Up" button, an account is created and the user is signed in with created credentials.

## Demo User
If users do not have an account and do not want to create an account, they can log in as a demo user to explore the site's functionality.
- A demo user login button is available on the log in page.

## Reviews
Users are able to leave reviews on products.
- Once logged in, users can create comments under products.
  - When users are on a specific page, the user should to be able to write a review from a field at the bottom of the product page.
- Once logged in, users can view reviews for a specific product.
  - When users are on a specific page, the user should be able to view all reviews for that specific product.
- Once logged in, users can update their reviews.
  - When users are on a specific page, the user should be able to update their reviews.
- Once logged in, users can delete their reviews.
  - When users are on a specific page, the user should be able to delete their review.

## Cart
Users are able to interact with a cart system.
- Once logged in, users can create a shopping cart.
  - When users are on the product detail page, the user should to be able to enter a quantity and add those item(s) to the shopping cart.
- Once logged in, users can see their shopping cart.
  - When users click on the shopping cart in the nav bar, the user can view the details of the cart.
- Once logged in, users can update their shopping cart.
  - When users are in their cart, the user should be able to edit the quantity of items in my shopping cart
- Once logged in, users can delete their shopping cart.
  - When viewing the items in the shopping cart, the user should see a button that allows them to delete the item(s) in the shopping cart.

## Orders
- Once logged in, users can create an order from cart.
  - When the users are at the checkout page and confirming order, the user should be able to enter a shipping address and payment information to place their order.
- Once logged in, users can see the details of their order.
  - When the user is on the specific user's orders' page, the user should be able to view the details of the order.

## Ratings
- Once logged in, users can create a rating of a product.
- Once logged in, users can see their rating of a product.
  - When the user is on a specific product page, the user can view all product ratings for that specific product.
- Once logged in, users can update their rating of a product.
  - When the user is on a specific product page, there will be an edit button the user can click to edit their rating.