## Users
  ### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the `/signup` page:
    - I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.
### Log in
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
When I'm on the `/login` page:
  - I would like to be able to enter my email and password on a clearly laid out form.
  - I would like the website to log me in upon successful completion of the log-in form.
    - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.
### Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the `/signup` or `/login` pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
  - As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
While on any page of the site:
    - I can log out of my account and be redirected to a '/' page.
      - So that I can easily log out to keep my information secure.

## Spots
### New Spot
  - As a logged in user, i would like to be able to view Spots
     - When i'm on the `/spots` page:
        - I would like to view a feed of the spots 
          - Where i can click on a spot to view and have an option to book the spot or create an new review , ** rate the spot
### Viewing Spots
  - As a logged in or logged out user, i would like to be able to view a selection of spots
    - When i'm on the `/` (home) page
        - I can click on an spot and i will be able to view a description and reviews
    - When i'm on the `/spots` page
      - I can view a feed of spots
        - So that i can click on a spot and read the reviews on that spot or (**rating)
    - I can search for an spot by **review
      - I can view the ten most popular spots that match that **search
        - So that i can click on an spot and read the reviews on that spot or **rating
  - As a logged in or logged out user, i would like to be able to view a specific spot
    - When i'm on the `/spots/:id` page
      - As a logged in user i would like to be able to book the spot or read the reviews of that spot	
        - Enter a review into for a spot  in a textbox in a modal      
      - As a logged in user i would like to be able to leave a review if I’ve visited the spot
        - Enter a review in a form and when submitted it can be viewed at the bottom of the page
### Update Spot
  - As a logged in user, i would like to be able to update a spot if the user is the one hosting that spot
    - When i'm on on the `/spots/:id` page
      - I can click on "Edit" to make permanent change to the spot that I have posted
        - So that I can fix any errors that I made in the original spot.
### Delete Spot
  - As a logged in user, i would like to be able to delete a spot that i have posted
    - Submit a delete request to the `/spots/:id` where the spot was posted by the same user that is currently logged in


## Booking
### Create Booking 
  - As a logged in user, i would like to be able to create tags for categories of images
    - When i'm on the `/spots/spotsId/bookings` page
      - I can click “Reserve” to make a new booking and provide info such as how many guests, and what dates
       
### View Bookings
  - As a logged in , i would like to be able to view all bookings I have reserved
    - When i'm on the `/bookings` page
      - I can click on a booking and see which spot that pertain to that booking
      
### Update Booking
  - As a logged in user, i would like to be able to update bookings that I have created
    - When i'm on the `/bookings/:id` page
      - I can click on a booking  and edit it's properties
        - So that I can make it more descriptive towards what I had originally intended.
### Delete Bookings
  - As a logged in user, i would like to be able to delete/cancel bookings that I have created
    - When i'm on the `/bookings/:id` page
      - I can click on a booking and delete/cancel it

## Reviews
### Create Reviews
  - As a logged in user, i would like to be able to create reviews that are associated to spots that I have booked
    - When I am on the `/spots/:id` page
      - I can scroll to the bottom of the page where the reviews are and click a button to be directed to a form to leave a new review
        - So that I can ask for clarification or give my opinion on a spot
  
### View Reviews
  - As a logged in or demo user, i would like to be able to view reviews that are associate to spots
    - When I am on the `/spots/:id` page
      - I can view all the reviews that are on a specific spot
        - So that I can see what everybody else is saying about a particular spot
  - As a logged in or demo user, i would like to be able to view reviews that are associated to spots
    - When I am on the `/spots/:id` page
      - I can view all the reviews that are on an spots
        - So that I can see what everybody else is saying about a particular spot
### Update Reviews
  - As a logged in user, i would like to be able to update reviews that I have made to an spot
    - When I am on the `/spots/:id` page
      - I can edit reviews that I have made
        - So that I can clarify or modify reviews that I have made on a spot
  - As a logged in user, i would like to be able to update reviews that I have made to spots
    - When I am on the `/spots/:id` page
      - I can edit reviews that I have made
        - So that I can clarify or modify review that I have made on a spot
### Delete Reviews
  - As a logged in user, i would like to be able to delete a spot review that I have posted
    - When I am on the `/spots/:id` page
      - Delete a review that i have made at `/spots/:id/reviews`
        - So that I can remove reviews on spots that I feel are no longer applicable
  - As a logged in user, i would like to be able to delete an  spot review that I have posted
    - When I am on the `/spots/:id` page
      - Delete a review that i have made at `/spots/:id/reviews`
        - So that I can remove reviews on a spot that I feel are no longer applicable

* refers to bonus features
