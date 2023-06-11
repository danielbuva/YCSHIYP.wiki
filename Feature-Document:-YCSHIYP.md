This feature document outlines the key features of the Airbnb clone project. The project aims to replicate some of the functionalities of the popular online accommodation marketplace, Airbnb. It focuses on providing two Minimum Viable Product (MVP) features for managing listings and reviews, along with additional features for an enhanced user experience.

## MVP Features

1. **User Authentication and Authorization**

- Description: Implement a secure user authentication and authorization system.
- Feature: Log in
  - Description: Implement a secure user authentication and authorization system.
  - User Stories:
    - As a site visitor (when not signed in). I want to be able to sign in from any page.
    - As an AppAcademy instructor, I want to be able to press a single button to successfully log in to a "demo" account.
    - As an authenticated user, I want to refresh any page I'm on and stay signed in.
  - Acceptance Criteria:
    - On every page of the site, a "Log in" button (or drop down menu containing "Log in") must be at the top-right of the page.
    - If using a drop down menu, the menu must contain a "Log in" menu option.
    - If using a drop down menu, the menu must contain a "Sign up" menu option.
    - Upon clicking the "Log in" button or menu option, it opens a modal pop-up that prompts the Username and Password input boxes and a "Log in" button.
    - Within the modal, the "Log in" button must be disabled anytime the username is less than 4 characters or the password is less than 6 characters.
    - Attempting to log in with an invalid username or password must prompt the error message "The provided credentials were invalid".
    - Upon logging in with a valid username and password, it must successfully log-in the user and sets their session cookie.
    - Upon logging in with a valid username and password, the "Log in" and "Sign up" buttons at the top of the page are hidden.
    - Upon logging in with a valid username and password, it shows the User Menu Button (see next feature).
    - In the log-in modal, an extra link or button is available with the label "Log in as Demo User". Upon clicking this "Log in as Demo User" button, it will log the user into the "demo" account.
    - Upon closing the log-in modal, it resets errors and clears all data entered. When it reopens it will be in the default state (empty inputs and disabled button).

- Feature: User Menu and Log Out
  - User Stories:
    - As an authenticated user (signed in), I want to be able to sign out from any page.
    - As an authenticated user, I want to be able to view my account information from any page.
  - Acceptance Criteria:
    - On every page of the site, I should be able to see a User Menu Button in the upper-right corner that opens a user drop down menu when clicked.
    - After a user successfully logs in, The user drop down menu contains the logged in user's first name as a greeting: "Hello, "<first name>".
    - After a user successfully logs in, The user drop down menu contains the logged in user's email: <email>.
    - After a user successfully logs in, The user drop down menu contains: a "Log out" Button as a menu option.
    - After a user successfully logs in, the user menu does NOT contain the "Log in" or "Sign up" menu options.
    - Upon clicking anywhere outside the User Menu (including on the User Menu Button), the menu drop down hides.
    - Upon clicking anywhere on the greeting or email inside the user drop down menu, the User Menu remains open.
    - Upon clicking the "Log out" menu option, it performs a log out where it will clear the session/cookie.
    - Upon clicking the "Log out" button, it performs a log out where it will close the user drop down menu.
    - Upon clicking the "Log Out" button, it performs a log out where it will navigate the user to the home page (/).

- Feature: Sign Up
  - User Stories:
    - As a site visitor, I want to quickly create an account from any page.
    - As a new user, I want to be able to automatically sign in when I create a new account.
    - As a site visitor, if I make a mistake while creating my account, I want to be able to see messages notifying me of what is wrong (could be one or more errors).
  - Acceptance Criteria
    - When logged out, I should see a "Sign up" button next to the "Log in" button (or drop down menu containing a "Sign up" menu option below a "Log in" menu option) in the top-right corner of the header on every page of the site.
    - Upon clicking "Sign up" to open the sign-up modal pop-up window, a new user account form.
    - The new user account form should show placeholders or labels and input boxes for: "First Name", "Last Name", "Email", "Username", "Password", and "Confirm Password".
    - The new user account form should show a "Sign up" button after all the input boxes.
    - The "Sign up" button should be disabled when any field is empty.
    - The "Sign up" button should be disabled when the "Username" field is less than 4 characters.
    - The "Sign up" button should be disabled when the "Password" field is less than 6 characters.
    - The "Sign up" button should be disabled when the field for "Confirm Password" does not match the field for "Password".
    - When clicking "Sign up" button on the new user account form with errors in the form, it must show all error messages returned from the backend (similar to the following): "The provided email is invalid" or "Username must be unique".
    - Upon closing and reopening sign-up modal, the errors are reset (all errors displayed before closing the modal are gone).
    - Upon closing and reopening sign-up modal, all fields are empty (all data entered before has been cleared).
    - Upon closing and reopening sign-up modal, the "Sign up" button on the new user account form is disabled.
    - After a successful sign-up is completed, the new user should automatically be logged in and see the User Menu with their information entered during sign-up with a "Log out" menu option, but not "Log in" or "Sign up" menu options.
    - After a successful sign-up is completed, if the new user refreshes the browser, they should still see the User Menu Button with the new user's information in the user drop down menu.

- Feature: MVP Styling Requirements for Auth
  - User Stories:
    - The layout and element positioning is the primary focus for the MVP. NOTE: During the portfolio phase, there will be time to revisit each project to make it prettier.
    - Follow the concepts outlined in the wireframes. Your project will NOT look the same, since the elements in the wireframe are purposefully a sketch.
    - A style guide is available as a starting point with suggestions for font sizes, colors, and other styles.

    - Acceptance Criteria:
      - The layout and element positioning is equivalent to the wireframes.
      - Buttons look like actual buttons. Form elements should look like form elements.
      - The text must be readable and colors be non-offensive.

2. **Listings CRUD**

- Description: Allow users to create, read, update, and delete property listings (spots).
- Feature: Create a New Spot
  - User Stories:
    - As an authenticated user, I want to create a spot to include in the listings.
    - As an authenticated user, if I make a mistake while creating a spot, I want useful error messages (a.k.a. validation).
    - As an authenticated user, when I successfully create a spot, I want to see its details immediately.

  - Acceptance Criteria:
    - There should be a "Create a New Spot" button in the navigation bar to the left of the User Menu button for logged-in users.
    - Upon clicking the "Create a New Spot" button, the user should be navigated to a blank form to gather the data for a new spot (see wireframe).
    - On the new spot form, there should be: a title at the top with the text "Create a New Spot".
    - The first section should include: a heading of "Where's your place located?", a caption of "Guests will only get your exact address once they booked a reservation.", and text inputs with labels and placeholders for "Country", "Street Address", "City", and "State" ("Latitude" and "Longitude" inputs are optional for MVP)
    - The second section should include: a heading of "Describe your place to guests", a caption of "Mention the best features of your space, any special amentities like fast wifi or parking, and what you love about the neighborhood.", and a text area with a placeholder of "Please write at least 30 characters".
    - The third section should include: a heading of "Create a title for your spot", a caption of "Catch guests' attention with a spot title that highlights what makes your place special.", and a text input with a placeholder of "Name of your spot".
    - The fourth section should include: a heading of "Set a base price for your spot", a caption of "Competitive pricing can help your listing stand out and rank higher in search results.", and a number input with a placeholder of "Price per night (USD)".
    - The fifth section should include: a heading of "Liven up your spot with photos", a caption of "Submit a link to at least one photo to publish your spot.", and five text inputs where the first input has a placeholder of "Preview Image URL" and the rest of the inputs have a placeholder of "Image URL".
    - The submit button should have the text of "Create Spot".
    - Validation messages must show at the top of the form or under each field with an error if the user tries to submit an incomplete form. Examples: a Required Field: " is required" (e.g. "Price per night is required", etc.), a Description Min Length: "Description needs 30 or more characters". Out of the five image URL inputs, only the first Image URL input (the Preview Image URL) is required.
    - When a spot is successfully created, the user should automatically be navigated to the new spot's detail page.
    - Navigating away and back to the create spot form form resets any errors and clears all data entered, so it displays in the default state (no errors, empty inputs, button disabled).

- Feature: Landing Page - List of All Spots
  - User Stories:
    - As a site visitor or authenticated user, I want to see a list of spots offered for rent with a thumbnail image, location, and price.
  - Acceptance Criteria:
    - On the landing page of the site, I should see a tile list of all the spots.
    - Each spot tile in the tile list should have a thumbnail image, the city, and the state of the spot.
    - Each spot tile in the tile list should have a tooltip with the the name of the spot as the tooltip's text.
    - Each spot tile in the tile list should have a star rating of "New" (if there are no review for that spot) or the average star rating of the spot as a decimal.
    - Each spot tile in the tile list should have the price for the spot followed by the label "night".
    - Clicking any part of the spot tile should navigate to that spot's detail page.

- Feature: View Spot Details
  - User Stories:
    - As a site visitor or authenticated user, I want to see a minimum of 1 image (preview image) on the spot's details page with:
      - The location, with the country
      - 1-5 spot images
      - The host's name
      - A description
      - The price
    - NOTE: Ratings and reviews will be covered in a separate feature.
  - Acceptance Criteria:
    - On the spot's detail page, the following information should be present: a Heading <spot name>, Location: <city>, <state>, <country>, Images (1 large image and 4 small images), Text:             Hosted by <first name>, <last name>, Paragraph: <description>, and the callout information box on the right, below the images.
    - The callout information box on the right of the spot's detail page should state the price for the spot followed by the label "night", and have a "Reserve" button.
    - When the "Reserve" button on the spot's detail page is clicked, it should open an alert with the text "Feature coming soon".

- Feature: Manage Spots
  - User Stories:
    - As an authenticated user, I want to be able to view the spots I have posted in one place.
    - As an authenticated user, I want to be able to update a spot I posted.
    - As an authenticated user, I want to be able to delete a spot I posted.
    - As an authenticated user, if I have not posted any spots, I want to see a friendly message.
  
  - Acceptance Criteria:
    - When opening the user drop down menu and selecting "Manage Spots", it should navigate the user to the spot management page which shows the the list of all the spots created by the user.
    - The spot management page should contain a heading with the text "Manage Spots".
    - If no spots have been posted yet by the user, show a "Create a New Spot" link, which links to the new spot form page, instead of the spot list.
    - The spot management page should contain a spot tile list similar to the one in the landing page (thumbnail image, location, rating, price).
    - Each spot in the spot tile list on the spot management page should contain an additional two buttons, "Update" and "Delete" buttons, below the city and state.
    - Clicking any part of the spot tile should navigate to that spot's detail page.

- Feature: Update a Spot
  - User Stores:
    - As an authenticated user, I want to update a spot I created.
    - NOTE: The image update on a spot is not required for MVP.

  - Acceptance Criteria:
    - Clicking "Update" on one of the spot tiles on the spot management page navigates the user to the update spot form which looks like the same as the create a new spot form, but pre-populated with the values stored in the database for the spot that was clicked, the title changed to "Update your Spot", and with a submit button text of "Update your Spot". Image URL inputs on the update spot form are optional for MVP.
    - When the update form submission is successful, the user is navigated to the updated spot's details page.
    - The updated spot's detail page should display the updated information. No refresh should be necessary.

- Feature: Delete a Spot
  - User Stories:
    - As an authenticated user, I want to delete a spot I created.
    - As an authenticated user, I want to be prompted to confirm deleting a spot before it happens.

  - Acceptance Criteria:
    - Clicking "Delete" on one of the spot tiles on the spot management page opens a confirmation modal popup that should contain: a Title: "Confirm Delete", a Message: "Are you sure you want to remove this spot?", a Red button: "Yes (Delete Spot)", and a Dark grey button: "No (Keep Spot)".
    - After a spot is deleted, it should be removed from the spot list in the spot management page and in the landing page. No refresh should be necessary.

3. **Reviews CRUD**

- Description: Provide users the ability to read, create, update, and delete reviews for listings.

- Feature: Post a Review
  - User Stories:
    - As an authenticated user, when viewing a spot's details, I want to leave a review about that spot.
    - As an authenticated user, when posting a review, I want to set a star rating from 1 to 5.
    - As an authenticated user, when posting a review, if I forgot to enter text or a rating for the message, I want to see a friendly error.

  - Acceptance Criteria:
    - If the current user is logged-in and they are viewing a spot's detail page for a spot that they HAVE NOT posted a review yet, a "Post Your Review" button shows between the rating/reviews heading and the list of reviews.
    - If the current user is logged-in and they are viewing a spot's detail page for a spot that they are an owner of, the "Post Your Review" button should be hidden.
    - If the current user is logged-in and they are viewing a spot's detail page for a spot that they HAVE posted a review for, the "Post Your Review" button should be hidden.
    - If the current user is NOT logged-in and they are viewing a spot's detail page for a spot, the "Post Your Review" button should be hidden.
    - Clicking "Post Your Review", opens a modal popup window containing the new review form.
On the new review form, there should be a title at the top with the text "How was your stay?".
    - There should be a comment text area with a placeholder of "Leave your review here...".
    - There should be a star rating input ranging from 1 to 5 stars followed by a label of "Stars".
    - The submit button should have the text of "Submit Your Review".
    - The "Submit Your Review" button is disabled when there are fewer than 10 characters in the comment text area and when the star rating input has no stars selected.
    - If a server error occurs, show it below the title. (But that shouldn't happen under normal circumstances).
    - When the review is successfully created, the newly created review should show up at the top of the reviews list.
    - When the review is successfully created, the average star rating and review summary info should be updated in both places.
    - Closing the model resets any errors and clears all data entered. Once it reopens, it must be in the default state (no errors, empty inputs, button disabled).

- Feature: View Rating and Reviews
  - User Stories:
    - As a site visitor or authenticated user, when viewing the home page, I want to see the rating of each spot (average rounded to 1 decimal place).
    - As a site visitor or authenticated user, when viewing a spot's details, I want to see the reviews posted for that spot. Starting with the most recent.
    - As an authenticated user, if there are no reviews yet, I should see a prompt encouraging me to leave the first review.
    - As a site visitor or authenticated user, I want to see the average rating for the spot rounded to the nearest single decimal place, followed by the number of reviews posted for that spot.

  - Acceptance Criteria:
    - When viewing the home page, each spot tile in the tile list must show the average star rating for that spot immediately below the thumbnail of the tile and to the right of the spot's name. The average star rating should have a star icon followed by the average star rating of all the reviews for that spot as a decimal (e.g. 3.0 or 4.89, NOT 3 or 5).
    - When viewing a spot's detail page, the review summary info should be in two different places, the callout information box and the heading before the list of reviews. The review summary info should show the average star rating of all the reviews for that spot and the review count for that spot.
    - The average star rating in the spot's detail page should have a star icon followed by the average star rating of all the reviews for that spot as a decimal (e.g. 3.0 or 4.89, NOT 3 or 5).
    - If there are no reviews for the spot, the text, "New", should be next to the star icon instead.
    - The review count on the spot's detail page should be an integer representing the total number of reviews for that spot followed by the text "Reviews" (e.g. "4 Reviews").
    - If the review count is 1, it should show "1 Review" (not "1 Reviews").
There should be a centered dot (·) between the star rating and the review count
    - If the review count is zero (there are no reviews yet for this spot), it should not show the centered dot or the review count (only the average star rating should be displayed)
    - When viewing the spot's detail page, show a list of the reviews for the spot below the spot's information with the newest reviews at the top, and the oldest reviews at the bottom.
    - Each review in the review list must include: The reviewer's first name, the month and the year that the review was posted (e.g. December 2022), and the review comment text.
    - If no reviews have been posted yet and the current user is logged-in and is NOT the owner of the spot, replace the reviews list with the text "Be the first to post a review!"

- Feature: Update a Review
  - User Stores:
    - As an authenticated user, I want to be able to edit a review text and stars I posted.
  
  - Acceptance Criteria:
    - On a review that the logged-in user has posted, there is an edit button.
    - Clicking the edit button will open a modal that has the user's review data.
    - The user can change the text and stars
    - after editing the new review, number of reviews, and average rating is displayed

- Feature: Delete a Review
  - User Stories:
    - As an authenticated user, I want to be able to delete a review I posted.

  - Acceptance Criteria:
    - On a review that the logged-in user has posted, there should be a "Delete" button below the review's comment.
    - On a review that the logged-in user did NOT post, the "Delete" button should be hidden.
    - Clicking the "Delete" button on a review will open a confirmation modal popup window that should contain: a Title: "Confirm Delete", a Message: "Are you sure you want to delete this review?", a Red button: "Yes (Delete Review)", and a Dark grey button: "No (Keep Review)".
    - Clicking the "Delete" button on a review should not delete the review. Clicking the "Yes (Delete Review)" button in the confirmation modal should delete the review.
    - After a review is deleted, it should be removed from the review list in the review management page and in the spot's detail page. No refresh should be necessary.

