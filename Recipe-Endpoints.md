# Create Recipe

Endpoint : POST /api/recipes

Takes headers: Authorization

Request shape : takes json object below and also a FormFile for image upload

```
{
  "title": xxx,
  "user_id": xxx, 
  "description": xxx,
  "ingredients": [
    {
      "id": xxx,
      "quantity": xxx,
      "unit": xxx,
    }
}
```
"user_id" must be a valid user id
"ingredients.unit" must be an existing unit for that ingredient

OK Response : 201, RecipeFullViewModel

BAD Response :

    500: bad request body couldn't be decoded
    401: bad authorization step
    401: invalid media type. MIME types for image upload is jpg or png
    500: io failure in image upload
    500: s3 upload failure
    404/500: database query failed
    
---

# Get Recipe by ID

Endpoint : GET /recipes/${recipe_id}

Takes headers : Accept

Request shape : None

OK Response: 200, RecipeFullViewModel or HTML

---

# Get List of Recipes

Endpoint : GET /api/recipes

Takes headers : None

Request shape : None

OK Response: 200, RecipeCardViewModel