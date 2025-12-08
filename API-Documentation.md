This page documents all APIs endpoints in use and their purpose and function within our app.

# API Endpoint
- OpenAI - Image Generation for profile pictures, and Language model for recipe formatting
- MealDB - Recipe sourcing
- Spoonacular - Recipe sourcing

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