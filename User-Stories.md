# User Stories 📚 
**User Stories** demonstrate the functionality of a feature from the perspective of a user, while the **Acceptance Criteria** defines our boundaries for each one.

| User Stories |
| ----- |
| 1. [Sign Up](https://github.com/nicopierson/hotpotato/wiki/User-Stories#sign-up-%EF%B8%8F) | 
| 2. [Demo User](https://github.com/nicopierson/hotpotato/wiki/User-Stories#demo-user-) |
| 3. [Login](https://github.com/nicopierson/hotpotato/wiki/User-Stories#login-) |
| 4. [Logout](https://github.com/nicopierson/hotpotato/wiki/User-Stories#logout) |
| 5. [Profile](https://github.com/nicopierson/hotpotato/wiki/User-Stories#profile-) |
| 6. [Following](https://github.com/nicopierson/hotpotato/wiki/User-Stories#following) |
| 7. [Recipes](https://github.com/nicopierson/hotpotato/wiki/User-Stories#recipes-) |
| 8. [Feed](https://github.com/nicopierson/hotpotato/wiki/User-Stories#feed) |
| 9. [Likes](https://github.com/nicopierson/hotpotato/wiki/User-Stories#likes-%EF%B8%8F) |
| 10. [Comments](https://github.com/nicopierson/hotpotato/wiki/User-Stories#comments) |
| 11. [Search](https://github.com/nicopierson/hotpotato/wiki/User-Stories#search-) |

## Sign Up 🖌️ 

As an **unauthorized user**, I want to be able to create an account via a signup form to have full access to all the features of **hotpotato**.

### Acceptance Criteria ✅ 
#### Given I am at a sign up form
* with all these mandatory fields: _First Name_, _Last Name_, _Email Address_, _Password_, and _Confirm Password_
##### Success
| Scenario: | User enters valid data |
| --- | :--- |
| **When** | I enter valid inputs for all of the required fields |
| **And** | I submit the form |
| **Then** | the new user account will be created |
| **And** | the user will be redirected to the user's feed |
##### Failure 1
| Scenario | User enters existing email/username |
| --- | :--- |
| **When** | I fill out all form fields |
| **And** | I enter an existing email or username |
| **And** | I submit the form |
| **Then** | an error message should appear _"email or username field is already in use"_ |
##### Failure 2
| Scenario | User enters non-matching passwords |
| --- | :--- |
| **When** | I fill out all form fields |
| **And** | I enter a password doesn't match the confirm password |
| **And** | I submit the form |
| **Then** | an error message should appear _"password field is not matching"_ |
##### Failure 3
| Scenario | User enters a weak password |
| --- | :--- |
| **When** | I fill out all form fields |
| **And** | I enter a password that doesn't meet the criteria, at least: </br><ul><li>8 characters long</li><li>one lowercase and uppercase alpha character</li><li>one number</li><li>one symbol</li> |
| **And** | I submit the form |
| **Then** | an error message should appear _"password is not strong because of certain criteria"_ |

## Demo User 👤 

As a **Demo User**, I would like to have full access in order to see if **hairbnb** fits my needs and to quickly test all of the features.

### Acceptance Criteria ✅ 
#### Given that I am at the home page
##### Success
| Scenario: | User signs in as Demo |
| --- | :--- |
| **When** | I press the `Demo Login` button |
| **Then** | I will log in to a pre-seeded account |
| **And** | I will be redirected to the home page |
| **So That** | I will have full access to all features |

## Login 🔑 
As **user**, I want to be able to login and access my account.

### Acceptance Criteria ✅ 
#### Given that I'm at the login page:
* with the mandatory fields: _Email Address_ and _Password_
##### Success
| Scenario: | User enters a valid username and password |
| --- | :--- |
| **When** | I enter valid inputs |
| **And** | I submit the form |
| **Then** | I will be redirected to the home page |
##### Failure 1
| Scenario | User enters invalid email/username combination |
| --- | :--- |
| **When** | I fill out the form fields |
| **And** | I enter an invalid username and/or password |
| **And** | I submit the form |
| **Then** | an error message should appear _"Invalid Login. Please Try Again."_ |
##### Failure 2
| Scenario | User enters a non-existent username/email |
| --- | :--- |
| **When** | I fill out the form fields |
| **And** | I enter an invalid username and/or password |
| **And** | I submit the form |
| **Then** | an error message should appear _"Invalid Login. Please Try Again."_ |

## Logout 
As a **logged-in user**, I want to be able to end my session and log out of my account to protect my privacy and information when I am not using the application. 

### Acceptance Criteria ✅ 
#### Given that I'm logged in:
##### Success 1
| Scenario: | User is able to log out on any page |
| --- | :--- |
| **When** | I navigate to any page |
| **And** | I press the `Logout` button |
| **Then** | I will be logged out |
| **And** | I will be redirected to the home page |

## Profile 👤 
As a **logged-in user**, I want to be able to access my bookings view them, and edit them according to my needs or delete them if I no longer need them. 

### Acceptance Criteria ✅ 
#### Given that I'm logged in:
##### Success 1
| Scenario: | Logged in User will have full CRUD access to bookings. |
| --- | :--- |
| **When** | I navigate to any page | 
| **Then** | I will be able to see a link list your spot |
| **So That** | I can list my location and make it visible to potential clients  |

##### Success 2
| Scenario: | Logged in User will have full CRUD access to bookings and reviews. |
| --- | :--- |
| **When** | I navigate to a booking that I created | 
| **Then** | I will be able to see an edit and delete `Spot` or `Review` button |
| **So That** | I can edit and delete my own `Spot` or `Comment` |

##### Failure
| Scenario: | User can't edit, or delete `Spot`  that are not owned |
| --- | :--- |
| **When** | I navigate to another `Spot` that I do not own |
| **Then** | I will not see any of the buttons: <ul><li>Edit</li><li>Delete</li></ul> |

#### Given that I'm logged out:
##### Success
| Scenario: | Logged out User can't add, edit, or delete a `Spot` |
| --- | :--- |
| **When** | I navigate to any `Spot` and try to make a booking |
| **Then** | I will be redirected `Login` or `Signup` page |

## Bookings
As a **logged-in user**, I want to be able to book a spot by making an appointment. 

### Acceptance Criteria ✅ 
#### Given that I'm logged in:
##### Success 1
| Scenario: | User can book a spot |
| --- | :--- |
| **When** | complete an appointment form | 
| **Then** | I receive a notification saying my booking was successful |
| **So That** | I know that I have successfully made an appointment |

##### Success 2
| Scenario: | User can edit a booking |
| --- | :--- |
| **When** | I navigate to my profile | 
| **Then** | I see all my bookings and can also they have edit and delete buttons |
| **So That** | I can edit or delete my appointments |

## Spots 🏠 
As a **logged-in** user, I want to be able to add, edit, or delete a Spot.

### Acceptance Criteria ✅ 
#### Given that I'm logged in:

##### Success 1
| Scenario: | User can add a `Spot` |
| --- | :--- |
| **When** | I press the `List your spot` |
| **Then** | I will see a form with the fields: <br><ul><li>title/name</li><li>description</li><li>image_url</li></ul> |

##### Success 2
| Scenario: | User can delete a `Spot` |
| --- | :--- |
| **When** | I press the `Delete` button on a `Spot` |
| **Then** | the `Spot` will be deleted dynamically |

##### Success 3
| Scenario: | User can edit a `Spot` |
| --- | :--- |
| **When** | I press the `Edit` button on a `Spot` |
| **And** | Change the text, change the image or any other content |
| **And** | I press `Enter` or `Finish` |
| **Then** | the `Spot` will be edited dynamically |


## Reviews
As a **logged-in** user, I want to be able to add, edit, or delete a review.

### Acceptance Criteria ✅ 
#### Given that I'm logged in:
* And I'm on any Spot page

##### Success 1
| Scenario: | User can add a `Review` |
| --- | :--- |
| **When** | I press the `Add a Review` |
| **Then** | I will see a form with the fields: <br><ul><li>review</li></ul> |

##### Success 2
| Scenario: | User can delete a `Review` |
| --- | :--- |
| **When** | I press the `Delete` button on an `Review` |
| **Then** | the `Review` will be deleted dynamically |

##### Success 3
| Scenario: | User can edit a `Review` |
| --- | :--- |
| **When** | I press the `Edit` button on a `Comment` |
| **And** | Change the text |
| **And** | I press `Enter` or `Finish` |
| **Then** | the `Comment` will be edited dynamically |

## Bonuses 🏆 

## Search 🔍 
As a **user**, I want to be able to search for Spots. 

### Acceptance Criteria ✅ 
#### Given that I'm _logged-in_ and/or _logged-out_:
| Scenario: | All Users can search for a spot |
| --- | :--- |
| **When** | I click into the search bar |
| **And** | I will be able to see <ul><li>`Recipes`</li><li>`Tags`</li><ul> |
| **Then** | I will hit enter |
| **And** | Be sent to another page with pertinent search results |