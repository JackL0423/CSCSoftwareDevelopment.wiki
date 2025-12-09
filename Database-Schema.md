The purpose of this page is to detail the structure of the Firestore database schemas used in the app.

# Database Schemas
## Users
The Users schema keeps track of several user variables including email, profile photo url, phone number, preferences, etc.
```json
{
  "email": "string",
  "display_name": "string",
  "uid": "string",
  "d7_retention_eligible": "boolean",
  "photo_urlStr": "string",
  "temp_urlStr": "string",
  "completedRecipes": ["doc_reference"],
  "role": "string",
  "photo_url": "string",
  "phone_number": "string",
  "created_time": "DateTime",
  "dietTags": ["string"]
}
```
**recipeCompletion** - subcollection <br>
recipeCompletion tracks how long it has taken for a user to complete a given recipe.
```json
{
  "completionTime": "string",
  "region": "doc_reference",
  "recipe": "doc_reference"
}
```
**uPref** - subcollection <br>
uPref keeps track of a users favorited recipes and their dietary preferences / restrictions.
```json
{
  "favoriteRecipes": ["doc_reference"],
  "dietTag": ["string"]
}
```
**groceryList** - subcollection <br>
groceryList keeps track of the ingredients from a recipe that need to be bought in order for users to complete that recipe.
```json
{
  "title": "string",
  "IngredientQuantities": ["string"],
  "IngredientNames": ["string"],
  "createdAt": "DateTime",
  "recipeRef": "doc_reference"
}
```
## user_recipe_completion
This schema tracks what recipes this user had completed. We also estimate how much they've completed by recording how much of the recipe page they've scrolled through.
```json
{
  "recipe_name": "string",
  "cuisine": "string",
  "completed_at": "DateTime",
  "session_id": "string",
  "is_first_recipe": "boolean",
  "scroll_percentage": "double",
  "User": "doc_reference"
}
```

## retention_metrics
This keeps track of variables used to measure retention data within the app itself.
```json
{
  "cohort_data": "string",
  "calculation_data": "DateTime",
  "total_users": "integer",
  "retained_users": "integer",
  "retention_rate": "double",
  "metric_type": "string"
}
```

## regions
This schema records the names of recipes in each region, as well as how many recipes are in each region.
```json
{
  "regionName": "string",
  "lastUpdated": "string",
  "recipeCount": "integer"
}
```
**recipes** - subcollection <br>
This schema holds the data for each recipe. This includes the title, description, ingredients, and any other information the user may need to complete it.
```json
{
  "title": "string",
  "desc": "string",
  "descLong": "string",
  "prep": "string",
  "difficulty": "string",
  "category": "string",
  "idMeal": "string",
  "img": "string",
  "ingredientNames": ["string"],
  "ingredientQuantities": ["string"],
  "prepSteps": ["string"],
  "region": "string",
  "sourceURL": "string",
  "timestamp": "string"
}
```