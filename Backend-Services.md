This section describes the backend services used in our app including authentication, storage, metrics, and analytics.

# Authentication Methods
- Email/Password
- Google
- Apple

# Cloud Functions
- dailyRecipeUpdate
- fetchAndNormalizeRecipes
- daily-recipe-pipeline
- getRetentionTrend
- calculateD7RetentionManual
- getD7RetentionMetrics
- calculateD7Retention
- onUserDeleted

# Database Security
Database rules for Firebase are set through Flutterflow.

# Metrics/Analytics
**Net Promoter Score**
- To measure Net Promoter Score, we use an in-app survery asking users to rate this app from 1-10. This triggers the "nps_score" event, which will add user responses and find the average NPS to measure how satisfied users are.

**Recipe Search Engagement**
- To measure recipe search engagement, we created a custom Firebase Analytics event called "RecipeSearch". This tells us how many times users use the search function, which will give us an indicator of how much users are engaging with our app's main function. <br>

**Searches Until Added to Cart**
- To measure adoption, we will measure how many recipes are viewed before a user actually adds a recipe to their cart. To measure this metric, we use the Firebase event "RecipeView" which tells us how many times a user views recipes. <br>

**Recipe Completion Rates**
- To measure user retention, we can measure the recipe completion rate for users. A higher completion rate means they are returning to and using the app, while a lower metric indicates retention issues. For this, we use the Firebase event "RecipeCompletionRate". <br>

**First Recipe Completion**
- To measure task success, we will track when users scroll to the bottom of a recipe page. This will indicate that the user has actually completed the recipe, and has succeeded in a task. For this, we use the metric "scrollPercentage" to measure how much of the page the user has scrolled down.

# A/B Testing
We have one A/B test using Remote Config, called "Search Text Test". This test changes the text within the search text field between the baseline, "Search", and the variant, "Find Recipes". We apply this test to 50% of users.