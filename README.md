🖇c project link: https://onecompiler.com/c

📁 Repo Name:
student-mark-predictor

📁 GitHub la ippadi irukanum:
student-mark-predictor/ ├── main.c └── README.md
1️⃣ main.c - Copy pannu
#include <stdio.h> #include <string.h>

void showResult(char name[], int roll, float total, float average, float predicted) { printf("\n----------------------------------\n"); printf("📊 %s | Roll: %d\n", name, roll); printf("Total: %.2f / 500\n", total); printf("Average: %.2f\n", average); printf("Predicted Next Mark: %.2f / 100\n", predicted); printf("Predicted Total: %.2f / 500\n", predicted * 5); printf("Grade: "); if (predicted >= 90) printf("A+ - Excellent!\n"); else if (predicted >= 75) printf("A - Very Good\n"); else if (predicted >= 60) printf("B - Good\n"); else if (predicted >= 35) printf("C - Pass, Need More Study\n"); else printf("Fail - Work Hard\n"); printf("----------------------------------\n"); }

int main() { int choice; char name[50]; int roll; float tamil, english, maths, science, social; float study_hours, attendance, total, average, predicted;

printf("\n==========================================\n");
printf("  📊 STUDENT MARK PREDICTOR - in C\n");
printf("  Author: kani-priya17\n");
printf("==========================================\n");

while(1) {
    printf("\n--- MENU ---\n");
    printf("1. Mark Predict Pannu\n");
    printf("2. Grade Calculator\n");
    printf("3. Topper Predict Pannu\n");
    printf("4. Pass / Fail Check\n");
    printf("5. Study Tips Paaru\n");
    printf("6. Ellam Students Paaru (Demo)\n");
    printf("0. Exit\n");
    printf("Un choice: ");
    scanf("%d", &choice);

    if(choice == 0) {
        printf("\nThanks! Nalla padichu topper aayidu! 😎\n");
        break;
    }
    else if(choice == 1) {
        printf("Name sollu: ");
        scanf("%s", name);
        printf("Roll No: ");
        scanf("%d", &roll);
        printf("Tamil mark: ");
        scanf("%f", &tamil);
        printf("English mark: ");
        scanf("%f", &english);
        printf("Maths mark: ");
        scanf("%f", &maths);
        printf("Science mark: ");
        scanf("%f", &science);
        printf("Social mark: ");
        scanf("%f", &social);
        printf("Daily Study Hours (0-10): ");
        scanf("%f", &study_hours);
        printf("Attendance %% (0-100): ");
        scanf("%f", &attendance);

        total = tamil + english + maths + science + social;
        average = total / 5;
        predicted = (average * 0.6) + (study_hours * 4) + (attendance * 0.1);
        if (predicted > 100) predicted = 100;

        showResult(name, roll, total, average, predicted);
    }
    else if(choice == 2) {
        printf("Mark sollu (0-100): ");
        scanf("%f", &average);
        printf("\nGrade: ");
        if (average >= 90) printf("A+ - Excellent!\n");
        else if (average >= 75) printf("A - Very Good\n");
        else if (average >= 60) printf("B - Good\n");
        else if (average >= 35) printf("C - Pass\n");
        else printf("Fail - Work Hard\n");
    }
    else if(choice == 3) {
        printf("\n🏆 Topper Predict Pannu\n");
        printf("Name sollu: ");
        scanf("%s", name);
        printf("Current Average sollu: ");
        scanf("%f", &average);
        printf("Study Hours: ");
        scanf("%f", &study_hours);
        predicted = average + (study_hours * 1.5);
        if (predicted > 100) predicted = 100;
        printf("Topper Predicted Mark: %.2f / 100\n", predicted);
        if (predicted >= 90) printf("Neenga Topper than! 🔥\n");
        else printf("Innum konjam padicha Topper aayidalam!\n");
    }
    else if(choice == 4) {
        printf("Average mark sollu: ");
        scanf("%f", &average);
        if (average >= 35) printf("\nPASS! 🎉\n");
        else printf("\nFAIL! Innum hard work pannu.\n");
    }
    else if(choice == 5) {
        printf("\n📚 Study Tips:\n");
        printf("1. Daily 4 hours padichu\n");
        printf("2. Maths ku daily practice pannu\n");
        printf("3. Previous year question paper paaru\n");
        printf("4. Phone ah konjam korachidu 😅\n");
    }
    else if(choice == 6) {
        showResult("Priya", 101, 350, 70, 76);
        showResult("Rahul", 102, 420, 84, 88.4);
        showResult("Karthi", 103, 250, 50, 58);
    }
    else {
        printf("Wrong choice! 0-6 kulla kudu.\n");
    }
}
return 0;
}

2️⃣ README.md - Copy pannu
📊 Student Mark Predictor - in C Language
Unoda 5 subject marks, study hours, attendance vachu adutha exam la evlo mark varum nu predict panra simple app - implemented in C Language.

👤 Author: kani-priya17

🚀 What is this?
Marks type panna, total, average, predicted mark, grade ellam calculate panni kaatum.

📚 Features
Mark Predict Pannu - Average + Study Hours + Attendance vachu predict pannum
Grade Calculator
Topper Predict Pannu
Pass / Fail Check
Study Tips Paaru
Demo Students Data
📚 What You Will Learn
How to use if-else in real project
How to use functions in C
How to use loops & menu based app in C
Simple prediction logic in C
💻 How to Run
Option 1: Online (Mobile)
Copy main.c > Go to onecompiler.com/c > Paste and Tap Run

Option 2: On Computer
gcc main.c -o mark ./mark

Option 3: On Mobile App
Install Cxxdroid from Play Store > Open main.c > Tap Run
📤 GitHub la epdi podanum?
GitHub -> New Repository -> Name: student-mark-predictor -> Create
Add file > Create new file -> Name: main.c -> Code paste pannu -> Commit
Add file > Create new file -> Name: README.md -> Code paste pannu -> Commit
Mudinjiduchu! 🏆 GitHub link kedacha anupu pa!# csb-g05-student-mark-predictor- Student mark predictor using AI