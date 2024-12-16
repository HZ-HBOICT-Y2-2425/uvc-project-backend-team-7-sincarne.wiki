# Microservices


## UserProfile

Authentication 

## NutriData

### Endpoints



1.  ![Artboard 1](https://github.com/user-attachments/assets/6752b99c-5a29-4cb8-9a07-805b366e51a8) `/search/:ingredient`

ingredient_name<string> 
Input a string that resembles a name of the ingredient. 
Returns 15 closes results from the database where ingredient input matches the description of the ingredient in the database

Returns:
- ingredient_code: number
- ingredient_description: string


2.![Artboard 1](https://github.com/user-attachments/assets/6752b99c-5a29-4cb8-9a07-805b366e51a8)  `/getNutritions/:ingredient_code`

ingredient_code<number> 
Takes ingredient code and returns it's marcos 

Returns a list where each item follows:
- name: string
- nutrient_value: number
- unit_name: string


3. ![Artboard 1](https://github.com/user-attachments/assets/6752b99c-5a29-4cb8-9a07-805b366e51a8) `/getSuggestions/protein/:ingredient_code`

ingredient_code<number> 
Takes ingredient code and returns 10 closest in protein not meat ingredients

Returns:
- ingredient_code: number
- ingredient_description: string
- nutrient_value: number

4. ![Artboard 1](https://github.com/user-attachments/assets/6752b99c-5a29-4cb8-9a07-805b366e51a8)  `/getSuggestions/calories/:ingredient_code`

ingredient_code<number> 
Takes ingredient code and returns 10 closest in calories not meat ingredients

Returns:
- ingredient_code: number
- ingredient_description: string
- nutrient_value: number