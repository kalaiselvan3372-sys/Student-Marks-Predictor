### 📁 Repo Name:
`recipe-idea-finder`

### 📁 GitHub la ippadi irukanum:
recipe-idea-finder/
├── main.c
└── README.md
---

### 1️⃣ `main.c` - Copy pannu
#include <stdio.h>
#include <string.h>

void showRecipe(char name[], char ingredients[], char steps[], char time[], char cost[]) {
    printf("\n----------------------------------\n");
    printf("🍳 %s\n", name);
    printf("Ingredients: %s\n", ingredients);
    printf("Steps: %s\n", steps);
    printf("Time: %s | Cost: %s\n", time, cost);
    printf("----------------------------------\n");
}

int main() {
    int choice;
    char ing[50];

    printf("\n==========================================\n");
    printf("  🍳 RECIPE IDEA FINDER - in C\n");
    printf("  Author: karthikeyan22072008\n");
    printf("==========================================\n");

    while(1) {
        printf("\n--- MENU ---\n");
        printf("1. Ingredient vachu Thedu\n");
        printf("2. Ellam Recipes Paaru\n");
        printf("3. Breakfast Recipes\n");
        printf("4. Lunch Recipes\n");
        printf("5. Dinner Recipes\n");
        printf("6. 5 Mins Quick Recipes\n");
        printf("7. Surprise Recipe\n");
        printf("0. Exit\n");
        printf("Un choice: ");
        scanf("%d", &choice);

        if(choice == 0) {
            printf("\nThanks! Sapadu super ah samaichidu! 😋\n");
            break;
        }
        else if(choice == 1) {
            printf("Ingredient sollu (egg / potato / banana / tomato / milk / rice / bread): ");
            scanf("%s", ing);
            if(strstr(ing, "egg") != NULL) {
                showRecipe("Onion Omelette", "Egg, Onion, Salt, Chilli", "1. Egg adichu onion mix pannu. 2. Pan la fry pannu.", "5 mins", "Rs.20");
                showRecipe("Tomato Egg Fry", "Tomato, Egg, Onion", "1. Onion fry pannu. 2. Tomato add pannu. 3. Egg oothi kilari vidu.", "10 mins", "Rs.30");
            }
            else if(strstr(ing, "potato") != NULL) {
                showRecipe("Potato Fry", "Potato, Chilli Powder, Salt", "1. Potato thin ah cut pannu. 2. Oil la crispy ah fry pannu.", "15 mins", "Rs.30");
                showRecipe("Potato Masala", "Potato, Onion, Tomato", "1. Potato boil pannu. 2. Onion tomato vachu masala pannu.", "20 mins", "Rs.40");
            }
            else if(strstr(ing, "banana") != NULL) {
                showRecipe("Banana Smoothie", "Banana, Milk, Sugar", "1. Banana + Milk + Sugar mixi la podu. 2. Ice potu kudichidu!", "5 mins", "Rs.25");
            }
            else if(strstr(ing, "tomato") != NULL) {
                showRecipe("Tomato Chutney", "Tomato, Chilli, Salt", "1. Tomato fry pannu. 2. Mixi la araichu thalichidu.", "10 mins", "Rs.20");
                showRecipe("Tomato Rice", "Tomato, Rice, Onion", "1. Tomato masala pannu. 2. Rice mix panni kilari vidu.", "20 mins", "Rs.40");
            }
            else if(strstr(ing, "milk") != NULL) {
                showRecipe("Badam Milk", "Milk, Badam, Sugar", "1. Milk soodu pannu. 2. Badam powder + Sugar mix pannu.", "10 mins", "Rs.30");
                showRecipe("Tea", "Milk, Tea Powder, Sugar, Water", "1. Water boil pannu. 2. Tea powder + Milk + Sugar potu filter pannu.", "5 mins", "Rs.10");
            }
            else if(strstr(ing, "rice") != NULL) {
                showRecipe("Curd Rice", "Rice, Curd, Salt", "1. Rice aara vachu. 2. Curd + Salt mix panni thalichidu.", "5 mins", "Rs.20");
                showRecipe("Lemon Rice", "Rice, Lemon, Chilli", "1. Rice vachu. 2. Lemon juice + thalippu potu mix pannu.", "10 mins", "Rs.25");
            }
            else if(strstr(ing, "bread") != NULL) {
                showRecipe("Bread Omelette", "Bread, Egg, Onion", "1. Egg fry pannu. 2. Bread mela vachu saapidu.", "8 mins", "Rs.30");
                showRecipe("Bread Jam", "Bread, Jam, Butter", "1. Bread la butter + Jam thadavi saapidu.", "2 mins", "Rs.15");
            }
            else {
                printf("\nSorry! egg / potato / banana / tomato / milk / rice / bread try pannu.\n");
            }
        }
        else if(choice == 2) {
            showRecipe("Onion Omelette", "Egg, Onion, Salt", "Egg adichu fry pannu.", "5 mins", "Rs.20");
            showRecipe("Potato Fry", "Potato, Chilli Powder", "Crispy ah fry pannu.", "15 mins", "Rs.30");
            showRecipe("Banana Smoothie", "Banana, Milk", "Mixi la adichidu.", "5 mins", "Rs.25");
            showRecipe("Tomato Chutney", "Tomato, Chilli", "Araichu thalichidu.", "10 mins", "Rs.20");
            showRecipe("Curd Rice", "Rice, Curd", "Mix panni thalichidu.", "5 mins", "Rs.20");
        }
        else if(choice == 3) {
            showRecipe("Bread Omelette", "Bread, Egg", "Egg fry panni bread la vai.", "8 mins", "Rs.30");
            showRecipe("Banana Smoothie", "Banana, Milk", "Mixi la adichidu.", "5 mins", "Rs.25");
            showRecipe("Tea", "Milk, Tea Powder", "Boil panni kudichidu.", "5 mins", "Rs.10");
        }
        else if(choice == 4) {
            showRecipe("Tomato Rice", "Tomato, Rice", "Masala panni rice mix pannu.", "20 mins", "Rs.40");
            showRecipe("Curd Rice", "Rice, Curd", "Mix panni thalichidu.", "5 mins", "Rs.20");
            showRecipe("Potato Fry", "Potato, Chilli", "Crispy ah fry pannu.", "15 mins", "Rs.30");
        }
        else if(choice == 5) {
            showRecipe("Potato Masala", "Potato, Onion, Tomato", "Boil panni masala pannu.", "20 mins", "Rs.40");
            showRecipe("Tomato Egg Fry", "Tomato, Egg", "Kilari vidu.", "10 mins", "Rs.30");
            showRecipe("Badam Milk", "Milk, Badam", "Soodu panni kudichidu.", "10 mins", "Rs.30");
        }
        else if(choice == 6) {
            showRecipe("Bread Jam", "Bread, Jam", "Thadavi saapidu.", "2 mins", "Rs.15");
            showRecipe("Banana Smoothie", "Banana, Milk", "Mixi la adichidu.", "5 mins", "Rs.25");
            showRecipe("Curd Rice", "Rice, Curd", "Mix pannidu.", "5 mins", "Rs.20");
            showRecipe("Tea", "Milk, Tea Powder", "Boil panni kudichidu.", "5 mins", "Rs.10");
        }
        else if(choice == 7) {
            printf("\n🎲 Surprise Recipe!\n");
            showRecipe("Banana Smoothie", "Banana, Milk, Sugar", "1. Banana + Milk + Sugar mixi la podu. 2. Ice potu kudichidu!", "5 mins", "Rs.25");
        }
        else {
            printf("Wrong choice! 0-7 kulla kudu.\n");
        }
    }
    return 0;
}
### 2️⃣ `README.md` - Copy pannu
# 🍳 Recipe Idea Finder - in C Language
Unkitta irukura ingredients vachu recipe kandupudikira simple app - implemented in C Language.

👤 Author: karthikeyan22072008

## 🚀 What is this?
Ingredient type panna, adha vachu enna samaykalam nu sollum.

## 📚 Features
1. Ingredient vachu Thedu - 7 Ingredients
2. Ellam Recipes Paaru
3. Breakfast / Lunch / Dinner Menu
4. 5 Mins Quick Recipes
5. Surprise Recipe
6. Time + Cost kooda kaatum

## 📚 What You Will Learn
1. How to use if-else in real project
2. How to use string in C
3. How to use functions in C
4. How to make menu based app in C

## 💻 How to Run
### Option 1: Online (Mobile)
Copy main.c > Go to onecompiler.com/c > Paste and Tap Run

### Option 2: On Computer
gcc main.c -o recipe
./recipe

### Option 3: On Mobile App
Install Cxxdroid from Play Store > Open main.c > Tap Run
---

### 📤 GitHub la epdi podanum?

1. GitHub -> *New Repository* -> Name: `recipe-idea-finder` -> Create
2. *Add file > Create new file* -> Name: `main.c` -> Code paste pannu -> *Commit*
3. *Add file > Create new file* -> Name: `README.md` -> Code paste pannu -> *Commit*

Mudinjiduchu! 🏆 GitHub link kedacha anupu pa!