# User Stories

## Sign Up
**As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.**

### Success Path
- **When I'm on the `/signup` page:**
  - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
  - I would like the website to log me in upon successful completion of the sign-up form.
  - **So that** I can seamlessly access the site's functionality.

### Failure Path
- **When I enter invalid data on the sign-up form:**
  - I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
  - **So that** I can try again without needing to refill forms I entered valid data into.

## Login
**As a registered user, I want to be able to log in to the website.**
- **When I'm on the `/login` page:**
  - I would like to be able to enter my username and password on a clearly laid out form.
  - **So that** I can access my personalized settings and features like my wishlist, shopping cart, and library.

### Failure Path
- **When I enter invalid login credentials:**
  - I would like the website to inform me of the error and allow me to try again.
  - **So that** I can correct my mistake and log in successfully.

## Game Reviews Management
### Posting Reviews
**As a gamer, I want to post reviews for the games I've played, so that I can share my experience and opinions with the community.**
- **When I'm on the individual game page (`/games/:id`):**
  - I would like to click on a button on the game page that will open up a modal where I can leave, both a star rating and a text review.
  - **So that** I can share my thoughts and experiences with others.

### Browsing Reviews
- **Details on browsing, searching, and filtering reviews can be listed similarly, focusing on the user's journey and the specific page routes they will interact with.**



## Shopping Cart Management

### Adding Games to Cart
**As a customer, I want to be able to add games to my shopping cart so that I can easily purchase them later.**
- **When I'm browsing the game detail page (`/games/:id`), I want to see an "Add to Cart" button prominently displayed.**
- **Upon clicking the "Add to Cart" button, I expect the game to be added to my shopping cart.**
- **I want to receive visual confirmation that the game has been successfully added to my cart.**


**As a customer, I want to view the items currently in my shopping cart so that I can review my selections before proceeding to checkout.**
- **When I navigate to the shopping cart page (`/user/cart`), I expect to see a list of all the items in my cart.**
- **For each item, I want to see details such as the game title, price, quantity, and total cost.**
- **I want to have the option to update the quantity of each item or remove items from my cart if needed.**
- **If there are no items in my cart, I want to see a message indicating that my cart is empty.**
- **In case of any errors or issues loading my cart, I want to be notified so that I can try again later.**

### Updating Cart Items
**As a customer, I want to be able to update the quantity of items in my shopping cart to reflect any changes in my purchasing decisions.**
- **When viewing my cart, I want to see controls (e.g., input fields or buttons) to adjust the quantity of each item.**
- **Upon updating the quantity of an item, I expect the total cost to be recalculated and displayed accordingly.**
- **I want to receive visual feedback confirming that my changes have been successfully applied to the cart.**

### Deleting Cart Items

**As a customer, I want to be able to remove items from my shopping cart that I no longer wish to purchase.**

- **When viewing my cart, I want to see a "Remove" button or similar control next to each item.**
- **Upon clicking the "Remove" button for an item, I expect the item to be promptly removed from my cart.**
- **I want to receive visual confirmation that the item has been successfully removed from my cart.**
Failure Path:
- **In case I accidentally attempt to remove an item that is no longer available or already removed, I expect to see a message indicating the unavailability.**


## Wishlist Management
### Adding Games to Wishlist
**As a gamer, I want to add games to my wishlist.**
- **When I'm on the game detail page (`/games/:id`):**
  - I would like to click an "Add to Wishlist" button, so the game is added to my wishlist.
  - **So that** I can keep track of games I am interested in purchasing in the future.

### Viewing Wishlist
- **when I go to (`/user/wishlist`).**
  - I can view my wishlist
  - I can delete items off my wishlist





## Library Management
### Adding Games to Library
**As a gamer, When I go to (`/user/library`)**
- I want to add new games to my library after purchase.**
- **When I have completed a purchase:**
  - I would like the game(s) to be automatically added to my library.
  - **So that** I can easily access my purchased games without additional steps.

### Viewing and Organizing Library
**As a player, I want to view and organize the games in my library.**
- **When I'm on the library page (`/user/library`):**
  - I would like to sort and filter my games based on criteria such as genre, playtime, or purchase date.
  - I would like to categorize games into custom collections for easier access.
  - **So that** I can personalize my gaming experience and navigate my collection efficiently.

## Adding Friends
**As a user, I want to be able to send friend requests to other gamers to connect and interact with them on the platform.**

- **When I visit another user's profile page (`/users/:id`):**
  - I would like to click on an "Add Friend" button to send a friend request.
  - **So that** I can connect with other gamers and expand my social circle within the platform.

- **When I am using the friend chat feature:**
  - I would like to have an option to add someone as a friend directly from the chat interface (like a plus button to add friend) **So that** I can easily send a friend request to someone I enjoy chatting with it directs me to: 
**(`/friends/add`):**
  - I would like to search for friends by their username through a search bar.
  - Upon finding the desired user, I would like to have an option to send a friend request directly from the search results.
  - **So that** I can quickly and easily connect with new friends by their usernames.
