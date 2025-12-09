# Heart framework
Google's Heart framework measures various metrics that provide a measure of the quality of the user experience. It defines five areas from users to measure:

## Happiness
**Goal:** Ensure users feel delighted, confident, and inspired when cooking authentic regional meals.

**Metrics:**
- Net Promoter Score (NPS)
- Average recipe rating
- percentage of "helpful" AI feedback

**Metric Collection:** <br>
We will track user responses to the in-app NPS survey using Firebase Analytics events. Each submission logs a score from 0–10 under the nps_score event. We will use these values to calculate the average NPS and measure how satisfied and inspired users feel when cooking authentic regional meals. This metric aligns with the Happiness category of our HEART framework, focused on user delight and confidence.

## Engagement
**Goal:** Encourage users to actively use the app for daily or weekly meal planning and exploration.

**Metrics:**
- Daily Active Users (DAU)
- Click Through Rate (CTR)
- How often users search for recipes

**Metric Collection:** <br>
We will check user recipe search engagement. To do this, we will log a custom Firebase Analytics event recipe_search every time a user performs a search in the app. This measures how actively users explore new recipes and cuisines. This will be implemented via FlutterFlow’s “Log Firebase Event” action.

## Adoption
**Goal:** Attract new users to try GlobalFlavors’ discovery and grocery integration features.

**Metrics:**
- Amount of new users per week
- Percentage of users that complete their first recipe
- Ad-to-install conversion

**Metric Collection:** <br>
We will record how many recipes/searches it takes for a user to add a recipe to their cart. It will measure how effective our search is. Lower searches means more efficient search algorithm, more searches means tweaking needs to be done to our prompt.

## Retention
**Goal:** Keep users returning to use GlobalFlavors for meal planning or grocery shopping.

**Metrics:**
- Week 1 & Month 1 retention
- Saved-recipe reuse rate
- Percentage of users returning weekly or monthly

**Metric Collection:**
We will check if any users need help substituting ingredients. We will track if a user sees the pop-up and if they tap the “Helpful” button using Firebase Analytics events. We will also compare recipe completion rates to see if the pop-up helps users finish recipes when an ingredient substitution is needed.

## Task Success
**Goal:** Help users quickly and accurately complete recipe and shopping tasks.

**Metrics:**
- Task completion rate
- Average flow time
- API success rate
- error rate

**Metric Collection:** <br>
We will track how many users complete their first recipe / any given recipe. We can track this by tracking the first time the user scrolls all the way to the bottom of a recipe's page. We could also create a dedicated "Recipe complete" button for users to press when finishing a recipe.