This page documents all APIs endpoints in use and their purpose and function within our app.

# API Endpoint
- OpenAI
  - Image Generation API used to generate profile pictures
  - Language model used to convert recipes to desired format
- MealDB
  - Used to source recipes to add into our app
- Spoonacular
  - Used to source recipes to add into our app

# Request and Response Formats
**OpenAI Image Gen POST** <br>
```json
{
  "model": "dall-e-2",
  "prompt": "<prompt>",
  "n": 1,
  "size": "256x256",
  "response_format": "b64_json"
}
```

**Response Schema** <br>
```json
{
  "created": 1763653726,
  "data": [
    {
      "b64_json": "base 64 string"
    }
  ]
}
```

**MealDB Request** <br>
```python
mealdb_url = f"https://www.themealdb.com/api/json/v1/1/filter.php?a={region}"
mealdb_data = requests.get(mealdb_url).json()
```

**Spoonacular Request** <br>
```python
spoonacular_url = f"https://api.spoonacular.com/recipes/complexSearch?cuisine={region}&number=5&apiKey={SPOON_API_KEY}"


try:
  spoonacular_data = requests.get(spoonacular_url).json()
except:
  spoonacular_data = {"recipes": []}

```

**Authentication**
All databases used required a corresponding API key. These keys are stored and managed by the individuals who wrote the specific API calls.