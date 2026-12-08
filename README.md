*1. `main.c` - C Code*
#include <stdio.h>
#include <string.h>

float predictMarks(float study_hours, float attendance, float internal, float previous) {
    float predicted = (study_hours * 8.0 * 0.30) + (attendance * 0.20) + (internal * 0.25) + (previous * 0.25);
    if (predicted > 100) predicted = 100;
    if (predicted < 0) predicted = 0;
    return predicted;
}

void getGrade(float marks, char grade[]) {
    if (marks >= 90) strcpy(grade, "O - Outstanding");
    else if (marks >= 80) strcpy(grade, "A+");
    else if (marks >= 70) strcpy(grade, "A");
    else if (marks >= 60) strcpy(grade, "B");
    else if (marks >= 50) strcpy(grade, "C");
    else strcpy(grade, "F - Fail");
}

int main() {
    char name[50], grade[20];
    float study_hours, attendance, internal, previous, predicted;

    printf("STUDENT MARK PREDICTOR\n");
    printf("By M. Kalaiselvan | BSc AIDS | Takshashila University\n\n");

    printf("Enter Name: ");
    scanf("%s", name);
    printf("Enter Study Hours (0-12): ");
    scanf("%f", &study_hours);
    printf("Enter Attendance %% (0-100): ");
    scanf("%f", &attendance);
    printf("Enter Internal Marks (0-100): ");
    scanf("%f", &internal);
    printf("Enter Previous Marks (0-100): ");
    scanf("%f", &previous);

    predicted = predictMarks(study_hours, attendance, internal, previous);
    getGrade(predicted, grade);

    printf("\nResult for %s\n", name);
    printf("Predicted Marks: %.2f / 100\n", predicted);
    printf("Grade: %s\n", grade);
    return 0;
}
*2. `README.md`*
🎓 Student Mark Predictor - In C

**Author:** M. Kalaiselvan  
**Course:** BSc AIDS  
**College:** Takshashila University

Run
gcc main.c -o predictor
./predictor
GitHub la Ippadi Podu - 2 Minutes Work

1.  http://github.com la poi *New Repository* -> Name: `student-mark-predictor-c` -> Create
2.  Antha page la irukura link-a copy pannu
3.  VS Code terminal la:
git init
git add .
git commit -m "Student Mark Predictor"
git branch -M main
git remote add origin https://github.com/UN-PERU/student-mark-predictor-c.git
git push -u origin main
Pottuta unakku kedaikura link:
`https://github.com/UN-PERU/student-mark-predictor-c`

Itha than `pz.run` link ku badhila anuppanum.

*Oru help pannu da:* Antha http://pz.run link la irukura code-a inga paste pannidu, naan atheye GitHub format ku convert panni correct-a tharen. Link open aagala, athanala paste panna than mudiyum.