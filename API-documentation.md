# UserProfile

## Authorization 🛡️ 

This microsoverives is protected using [auth0](https://auth0.com/) meaning that each requests requires a valid access token. 
Sending any request without a token will result to login page being returned. 
Sending any request with a valid token will automatically assign user based on the token.

Proceeding forward all the mentions of user in this microservices related to the authenticated user.

Note: Those are bearer Tokens meaning that with someone can access your token they will have full access to your account.

## Endpoints

### ![Artboard 2](https://github.com/user-attachments/assets/05aeff90-6f4e-4f4c-868e-ab3ef1294dec) `user/updateDiary/`
<details>
<summary>Creates new entry in a user diary for a current date.</summary>



#### Fields:
* `total_calories`: **_integer_** representing the amount of calories to be added to the current entry in the diary (can be negative or null)
* `total_protein`: **_integer_** representing the amount of protein to be added to the current entry in the diary (can be negative or null)
* `total_carbs`: **_integer_** representing the amount of carbs to be added to the current entry in the diary (can be negative or null)
* `total_fats`: **_integer_** representing the amount of fats to be added to the current entry in the diary (can be negative or null)

#### Responses:
> ![200](https://github.com/user-attachments/assets/4b391fff-32d5-49a9-84d0-c345908cf94c)

**Message**: Dairy updated

**Description**: There was an existing matching diary for the user at current date which was updated with the given data.



> ![201](https://github.com/user-attachments/assets/8d95a6f0-9996-49ab-b057-727adc4aea0c)

**Message**: New entry created

**Description**: The user didn't have any matching diary entries for the current date so new one was created.

> ![400](https://github.com/user-attachments/assets/bd2f8491-a1bf-446e-957f-369eb81e3846)

**Message:** Json response matching format 

``` JSON
{
"field": "field which sent the error",
"message": "description of what was incorrect"
}
```
**Example:**
``` JSON
{
"field": "total_calories",
"message": "field must be an integer"
}
```
</details>

---

### ![Artboard 1](https://github.com/user-attachments/assets/99a3b685-bfd0-45a7-b6d4-c495c55a31f7) `user/getRecipes/`

<details>

<summary>Returns all recipes that belongs to the user. As a list of `JSON` objects</summary>

#### Responses:
> ![200](https://github.com/user-attachments/assets/4b391fff-32d5-49a9-84d0-c345908cf94c)

**Message**: Json response matching format 
``` JSON
[
{
"id": "id of the recipe",
"user_id": "id of the user to which the recipe belongs",
"name": "name of the recipe",
"image_path": "path to the profile image of the recipe", 
"ingredients": "list of ingredients that are within the recipe",
"total_calories": "amount of calories of all ingredients in the recipe",
"total_protein": "amount of calories of all ingredients in the recipe",
"total_carbs": "amount of calories of all ingredients in the recipe",
"total_fats": "amount of calories of all ingredients in the recipe"
}
]
```

**Example:**: 
``` JSON
[
{
"id": 12,
"user_id": 1,
"name": "lasagna",
"image_path": "/static/images/lasagna.png", 
"ingredients": "['ingredient1','ingredient2']",
"total_calories": 2345,
"total_protein": 120,
"total_carbs": 150,
"total_fats": 200
},
{
"id": 2,
"user_id": 1,
"name": "porkchop",
"image_path": "/static/images/lasagna.png", 
"ingredients": "['ingredient1','ingredient2']",
"total_calories": 2345,
"total_protein": 120,
"total_carbs": 150,
"total_fats": 200
}
]
```

</details>

---

### ![Artboard 1](https://github.com/user-attachments/assets/99a3b685-bfd0-45a7-b6d4-c495c55a31f7) `user/getRecipe/:recipe_id`

<details>

<summary>
Returns the recipe that matches the `recipe_id` and belongs to the user.
</summary>

**Metadata**: `:recipe_id` -> integer.

#### Responses:
> ![200](https://github.com/user-attachments/assets/4b391fff-32d5-49a9-84d0-c345908cf94c)

**Message**: Json response matching format 
``` JSON
{
"id": "id of the recipe",
"user_id": "id of the user to which the recipe belongs",
"name": "name of the recipe",
"image_path": "path to the profile image of the recipe", 
"ingredients": "list of ingredients that are within the recipe",
"total_calories": "amount of calories of all ingredients in the recipe",
"total_protein": "amount of calories of all ingredients in the recipe",
"total_carbs": "amount of calories of all ingredients in the recipe",
"total_fats": "amount of calories of all ingredients in the recipe"
}
```

**Example:**: 
``` JSON
{
"id": 2,
"user_id": 1,
"name": "porkchop",
"image_path": "/static/images/lasagna.png", 
"ingredients": "['ingredient1','ingredient2']",
"total_calories": 2345,
"total_protein": 120,
"total_carbs": 150,
"total_fats": 200
}
```
> ![404](https://github.com/user-attachments/assets/9dee68fb-39c1-43fe-97f8-db527b2ea1ef)

**Message:** Recipe not found

**Description:** Recipe with given id either doesn't exist or doesn't belong to the user.


</details>

---
### ![Artboard 2](https://github.com/user-attachments/assets/05aeff90-6f4e-4f4c-868e-ab3ef1294dec)  `user/createRecipe/`

<details>


<summary>
Creates a recipe for the user.
</summary>


#### Fields:
* `name`: **_string_** name of the recipe  

#### Responses:
 ![201](https://github.com/user-attachments/assets/8d95a6f0-9996-49ab-b057-727adc4aea0c)

**Message**: New recipe created

**Description**: new recipe with provided name was created for the user

 ![400](https://github.com/user-attachments/assets/bd2f8491-a1bf-446e-957f-369eb81e3846)

**Message:** Json response matching format 

``` JSON
{
"field": "field which sent the error",
"message": "description of what was incorrect"
}
```
**Example:**
``` JSON
{
"field": "name",
"message": "field is required"
}
```

</details>

---
### ![Artboard 3](https://github.com/user-attachments/assets/6b73c590-5973-41c9-9412-6f06dd38951b) `user/updateRecipe/:recipe_id`

<details>

<summary>
Updates the Recipes specified by the user.
</summary>

**Metadata**: `:recipe_id` -> integer.


#### Fields:
* `name` : **_string_** new name for the reciepe (optional)
* `to_delete` : **_string array_** stringify array of strings listing names of the igredients to delete (optional)
* `to_add` : **_string array_** stringify array of strings listing names of the igredients to add (optional)

#### Responses:

> ![200](https://github.com/user-attachments/assets/4b391fff-32d5-49a9-84d0-c345908cf94c)

**Message**: Recipe update

**Description**: Recipe was successfully updated with the received data.

> ![404](https://github.com/user-attachments/assets/9dee68fb-39c1-43fe-97f8-db527b2ea1ef)

**Message:** Recipe not found

**Description:** Recipe with given id either doesn't exist or doesn't belong to the user.


</details>

---

### ![Artboard 4](https://github.com/user-attachments/assets/953002e4-85ba-4f78-b105-5d671f189f8d) `user/deleteRecipe/:recipe_id`

<details>

<summary>
Delete Recipe with given id.
</summary>

**Metadata**: `:recipe_id` -> integer.



#### Responses:


> ![200](https://github.com/user-attachments/assets/4b391fff-32d5-49a9-84d0-c345908cf94c)

**Message**: Recipe succesfully deleted

**Description**: Recipe with the given id was deleted

> ![404](https://github.com/user-attachments/assets/9dee68fb-39c1-43fe-97f8-db527b2ea1ef)

**Message:** Recipe not found

**Description:** Recipe with given id either doesn't exist or doesn't belong to the user.



</details>

---
# NutriData

## Authorization 🕊️ 
This API is public meaning all endpoints can be access freely without a need for authorization.


## Endpoints





### ![Artboard 1](https://github.com/user-attachments/assets/575ddda5-5368-4ad0-94dc-fdfb1399b4d1) `/nutri/search/:ingredient`
<details>

<summary>
Returns up to 15 closes results to the string inputed as a paramater.
</summary>

**Metadata**: `:ingredient` -> string.

Note: Search works matching each individual word in `:ingredient` separeted by spaces in any order

#### Results:

**Message:**
``` JSON
[
	{
	"ingredient_code" : "reference number for specific ingredient resembling id",
	"ingredient_description" : "name of the ingredient"
	},
]
```

**Example:**
``` JSON
[
    {
        "ingredient_code": 4518,
        "ingredient_description": "Oil, corn"
    },
    {
        "ingredient_code": 20027,
        "ingredient_description": "Cornstarch"
    },
    {
        "ingredient_code": 19349,
        "ingredient_description": "Syrups, corn, dark"
    },
    {
        "ingredient_code": 19350,
        "ingredient_description": "Syrups, corn, light"
    },
    {
        "ingredient_code": 19036,
        "ingredient_description": "Snacks, popcorn, cakes"
    },
    {
        "ingredient_code": 11167,
        "ingredient_description": "Corn, sweet, yellow, raw"
    },
    {
        "ingredient_code": 19034,
        "ingredient_description": "Snacks, popcorn, air-popped"
    },
    {
        "ingredient_code": 22973,
        "ingredient_description": "Corn dogs, frozen, prepared"
    },
    {
        "ingredient_code": 19009,
        "ingredient_description": "Snacks, KRAFT, CORNNUTS, plain"
    },
    {
        "ingredient_code": 19040,
        "ingredient_description": "Snacks, popcorn, cheese-flavor"
    },
    {
        "ingredient_code": 36411,
        "ingredient_description": "Restaurant, Latino, tamale, corn"
    },
    {
        "ingredient_code": 20017,
        "ingredient_description": "Corn flour, masa, enriched, white"
    },
    {
        "ingredient_code": 20019,
        "ingredient_description": "Corn flour, masa, unenriched, white"
    },
    {
        "ingredient_code": 18279,
        "ingredient_description": "Muffins, corn, commercially prepared"
    },
    {
        "ingredient_code": 20022,
        "ingredient_description": "Cornmeal, degermed, enriched, yellow"
    }
]
```

</details>

---

### ![Artboard 1](https://github.com/user-attachments/assets/575ddda5-5368-4ad0-94dc-fdfb1399b4d1)  `/nutri/getNutritions/:ingredient_code`
<details>

<summary>
Get all nutrition names and their values for specific ingredient.
</summary>

**Metadata**: `:ingredient_code` -> integer.



#### Results:

**Message**:

``` JSON
[
	{
	"name" : "name of the nutrient",
	"nutrient_value" : "the amount of the nutrient present",
	"unit_nmae" : "name of the unit that describes the amount"
	},
]
```

**Example**:

Note: the example include only the first couple nutrients the actual call results in return of all of them.

``` JSON
[
    {
        "name": "Protein",
        "nutrient_value": 5.9,
        "unit_name": "G"
    },
    {
        "name": "Carbohydrate, by difference",
        "nutrient_value": 51,
        "unit_name": "G"
    },
    {
        "name": "Energy",
        "nutrient_value": 305,
        "unit_name": "KCAL"
    },
    {
        "name": "Alcohol, ethyl",
        "nutrient_value": 0,
        "unit_name": "G"
    },
    {
        "name": "Water",
        "nutrient_value": 32.6,
        "unit_name": "G"
    },
    {
        "name": "Caffeine",
        "nutrient_value": 0,
        "unit_name": "MG"
    },
    {
        "name": "Theobromine",
        "nutrient_value": 0,
        "unit_name": "MG"
    },
    {
        "name": "Total Sugars",
        "nutrient_value": 17.78,
        "unit_name": "G"
    },
    {
        "name": "Fiber, total dietary",
        "nutrient_value": 3.4,
        "unit_name": "G"
    },
]
```





</details>

---


### ![Artboard 1](https://github.com/user-attachments/assets/575ddda5-5368-4ad0-94dc-fdfb1399b4d1) `/nutri/getSuggestions/protein/:ingredient_code`

<details>

<summary>
Returns up to 10 ingrents_code's which ingredient protein are closest to the protein of inputed igredient_code.
</summary>

**Metadata**: `:ingredient_code` -> integer.

Note: It returns 5 codes with protein higher than of the inputed igredient and 5 with lower protein.


#### Results:

**Message**:

``` JSON
[
	{
	"ingredient_code" : "reference number for specific ingredient resembling id",
	"ingredient_description" : "name of the ingredient",
	"nutrient_value" : "the amount of protein present in grams"
	},
]
```

**Example**:

``` JSON
[
    {
        "ingredient_code": 11446,
        "ingredient_description": "Seaweed, laver, raw",
        "nutrient_value": 5.81
    },
    {
        "ingredient_code": 2025,
        "ingredient_description": "Spices, nutmeg, ground",
        "nutrient_value": 5.84
    },
    {
        "ingredient_code": 14036,
        "ingredient_description": "Beverages, CYTOSPORT, Muscle Milk, ready-to-drink",
        "nutrient_value": 5.87
    },
    {
        "ingredient_code": 19079,
        "ingredient_description": "Candies, confectioner's coating, yogurt",
        "nutrient_value": 5.87
    },
    {
        "ingredient_code": 19087,
        "ingredient_description": "Candies, white chocolate",
        "nutrient_value": 5.87
    },
    {
        "ingredient_code": 6112,
        "ingredient_description": "Sauce, teriyaki, ready-to-serve",
        "nutrient_value": 5.93
    },
    {
        "ingredient_code": 6189,
        "ingredient_description": "Sauce, teriyaki, ready-to-serve, reduced sodium",
        "nutrient_value": 5.93
    },
    {
        "ingredient_code": 22955,
        "ingredient_description": "Egg rolls, vegetable, frozen, prepared",
        "nutrient_value": 5.95
    },
    {
        "ingredient_code": 18158,
        "ingredient_description": "Cookies, chocolate chip, commercially prepared, regular, lower fat",
        "nutrient_value": 5.97
    },
    {
        "ingredient_code": 20125,
        "ingredient_description": "Pasta, whole-wheat, cooked (Includes foods for USDA's Food Distribution Program)",
        "nutrient_value": 5.99
    }
]
```

</details>

---

### ![Artboard 1](https://github.com/user-attachments/assets/575ddda5-5368-4ad0-94dc-fdfb1399b4d1)  `/nutri/getSuggestions/calories/:ingredient_code`

<details>

<summary>
Returns up to 10 ingrents_code's which ingredient calories are closest to the calories of inputed igredient_code.
</summary>

**Metadata**: `:ingredient_code` -> integer.

Note: It returns 5 codes with calories higher than of the inputed igredient and 5 with lower calories.


#### Results:

**Message**:

``` JSON
[
	{
	"ingredient_code" : "reference number for specific ingredient resembling id",
	"ingredient_description" : "name of the ingredient",
	"nutrient_value" : "the amount of calories present in kcal"
	},
]
```

**Example**:

``` JSON
[
    {
        "ingredient_code": 9298,
        "ingredient_description": "Raisins, dark, seedless (Includes foods for USDA's Food Distribution Program)",
        "nutrient_value": 299
    },
    {
        "ingredient_code": 18338,
        "ingredient_description": "Phyllo dough",
        "nutrient_value": 299
    },
    {
        "ingredient_code": 28285,
        "ingredient_description": "Bread, chapati or roti, whole wheat, commercially prepared, frozen",
        "nutrient_value": 299
    },
    {
        "ingredient_code": 1007,
        "ingredient_description": "Cheese, camembert",
        "nutrient_value": 300
    },
    {
        "ingredient_code": 19296,
        "ingredient_description": "Honey",
        "nutrient_value": 304
    },
    {
        "ingredient_code": 11663,
        "ingredient_description": "Seaweed, agar, dried",
        "nutrient_value": 306
    },
    {
        "ingredient_code": 18364,
        "ingredient_description": "Tortillas, ready-to-bake or -fry, flour, refrigerated",
        "nutrient_value": 306
    },
    {
        "ingredient_code": 1252,
        "ingredient_description": "Cheese product, pasteurized process, American, vitamin D fortified",
        "nutrient_value": 307
    },
    {
        "ingredient_code": 22901,
        "ingredient_description": "Tortellini, pasta with cheese filling, fresh-refrigerated, as purchased",
        "nutrient_value": 307
    },
    {
        "ingredient_code": 9079,
        "ingredient_description": "Cranberries, dried, sweetened (Includes foods for USDA's Food Distribution Program)",
        "nutrient_value": 308
    }
]
```

</details>

---