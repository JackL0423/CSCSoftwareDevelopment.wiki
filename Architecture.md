This section describes the architecture of the frontend and backend for our app GlobalFlavors. It shows and explains the available routes each user can take while using the app.

# Architecture Diagram
![alt](https://github.com/JackL0423/CSCSoftwareDevelopment/blob/main/images/architecture1.jpg)

## Frontend Architecture
GlobalFlavors was first designed in Figma in order to create the layout and theme we wanted. After being satisfied with our design, the frontend was built collaboratively using Flutterflow. This allowed us to make design changes we wanted visually while the software wrote the code needed for the components to function.

# Pages
## Profile creation pages
These pages allow the user to create their profile, and also serves as a way to introduce users to the way AI will be used in the app. This is done through allowing the user to create a custom profile picture using OpenAI’s Dall-E image generator.

## Search Page
The initial landing page of our app showcases several recipes that AI will recommend to a user based on past completed recipes. If the user decides not to choose any of these, they can utilize the search bar to find recipes by country, ingredients, time to cook, and several other factors.

## Recipe Pages
Each recipe page contains exactly what one would expect from a recipe card including a picture of the dish, the country of origin, the necessary ingredients, and the instructions just to name a few. Each recipe has been summarized by AI to streamline the recipe-following process. If the user decides they want to cook this recipe, they can use the "Add recipe" button to add that recipe's ingredients to a grocery list.

## Edit Profile Page
This page allows users to edit their personal information, with any changes made being uploaded to Firebase to update that user’s data. Any steps skipped during the initial profile creation process can also be completed here.

## Grocery List Page
Here, users can see all ingredients they've added, and from here can know what exactly they need to buy. Future additions may include integration with delivery services to allow users to order the ingredients directly within the app.

# Backend Architecture
**Firebase Authentication** <br>
- User creation, login, and verification
- User account recovery

**Firestore Database** <br>
- User data storage
  - preferences, profile picture, preferred recipes, completed recipes, etc.
- recipe data storage

**Firebase Functions** <br>
- Regular recipe updates if applicable
- Get any new recipes from current databases
