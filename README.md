# ASSESSMENT-


# M3-A1 ASSESSMENT

## SECTION A

**A1.**

Agile (Scrum) is the best methodology because the project requirements are changing and the client needs working features every two weeks. Agile's two-week sprints and flexible backlog are perfect for this situation.

If the wrong methodology is selected, two risks may occur:

1. If Waterfall is used, requirements will become fixed, making changes difficult. Working builds may not be available for two-week demonstrations, and changes during the project may require significant rework.
2. If Agile is followed without proper discipline, scope creep may occur, and the team may face pressure to deliver incomplete features every two weeks.

**A2.**

The team should use a **Feature Branch + Pull Request (PR)** workflow, where the `main` branch is protected from direct pushes. Each team member should create a separate branch, complete their work, test it, and merge it into `main` after a pull request review.

- `git checkout -b <branch-name>`: Creates and switches to a new branch so that incomplete code does not affect the main branch.
- `git pull origin main`: Fetches the latest code from the remote main branch and updates the local branch, allowing conflicts to be identified and resolved early.

**A3.**

The HTML form should contain the following fields:

- Applicant Name: `<input type="text">`
- Email Address: `<input type="email">`
- Phone Number: `<input type="tel">`
- Preferred Domain: `<select>` with options (Web, Data, Mobile, AI).
- Resume File Upload: `<input type="file">`

Adding the `required` attribute to each field prevents users from submitting an empty form. The `type="email"` attribute performs basic email format validation directly in the browser without JavaScript.

HTML5 validation alone is not sufficient for production because users can remove attributes using browser developer tools or send direct API/POST requests. Therefore, server-side validation is also necessary.

**A4.**

Bootstrap's grid system divides a row into 12 columns and uses mobile-first breakpoints (`xs`, `sm`, `md`, `lg`, etc.) to adjust column widths without requiring custom media queries.

Class: `col-12 col-lg-4`

- `col-12`: Takes the full 12 columns on mobile and default screen sizes, displaying one card per row.
- `col-lg-4`: Takes 4 columns on large desktop screens (992px or wider), displaying three cards per row because 4 × 3 = 12.

**A5.**

Instead of creating 30 separate variables, using an array such as `float rain[30];` is easier, cleaner, and more suitable for loops.

1. First, use a loop to calculate the total rainfall for all 30 days and calculate the average using `avg = sum / 30.0`.
2. In the second loop, check whether `rain[i] > avg` and print the corresponding day number (`i + 1`).

Both tasks cannot be completed correctly in a single loop because the final monthly average cannot be calculated until all 30 days of rainfall data have been collected.

**A6.**

An empty input (`""`) contains the null character `'\0'` at its first position. If the pointer is `NULL`, or a loop accesses memory without checking `*ptr != '\0'` or array bounds, invalid memory access may occur and cause a crash (segmentation fault).

Before dereferencing a pointer, we should check `ptr != NULL` and `*ptr != '\0'`.

Pointer traversal (`*ptr++`) moves the address and may cause the original starting address to be lost. Array indexing (`str[i]`) uses a fixed base address and an index. Checking the array length or using array indexing makes it easier to identify empty-string bugs such as `str[0] == '\0'`.

---

## SECTION B

### B - Task 1 (`task1.c`)

```c
#include <stdio.h>

int main() {
    float p;
    printf("Enter percentage: ");
    if (scanf("%f", &p) != 1 || p < 0.0f || p > 100.0f) {
        printf("Invalid input! Percentage must be between 0 and 100.\n");
        return 1;
    }

    if (p >= 90.0f)
        printf("A - Outstanding work! Keep leading the pack.\n");
    else if (p >= 75.0f)
        printf("B - Good work! Keep pushing.\n");
    else if (p >= 60.0f)
        printf("C - Solid effort! Stay consistent to score higher.\n");
    else if (p >= 45.0f)
        printf("D - Passed! Focus on weak topics next time.\n");
    else
        printf("F - Tough round! Don't quit, bounce back stronger.\n");

    return 0;
}
```

### B - Task 2 (`task2.c`)

```c
#include <stdio.h>

int main() {
    float hrs[7], total = 0.0f;
    int bestDay = 0;

    for (int i = 0; i < 7; i++) {
        do {
            printf("Enter hours for Day %d (0-24): ", i + 1);
            scanf("%f", &hrs[i]);
            if (hrs[i] < 0.0f || hrs[i] > 24.0f) {
                printf("Invalid hours! Enter a value between 0 and 24.\n");
            }
        } while (hrs[i] < 0.0f || hrs[i] > 24.0f);

        total += hrs[i];
        if (hrs[i] > hrs[bestDay]) {
            bestDay = i;
        }
    }

    printf("\nWeekly Total: %.2f\n", total);
    printf("Daily Average: %.2f\n", total / 7.0f);
    printf("Highest Study Hours: Day %d (%.2f)\n\n", bestDay + 1, hrs[bestDay]);

    for (int i = 0; i < 7; i++) {
        int bars = (int)hrs[i];
        printf("Day %d: ", i + 1);
        for (int b = 0; b < bars; b++) {
            printf("*");
        }
        printf("\n");
    }

    return 0;
}
```

### B - Task 3 (`task3.c`)

```c
#include <stdio.h>

struct Student {
    char name[50];
    int rollno;
    float marks;
    char grade;
};

void assignGrade(struct Student *s) {
    if (s->marks >= 90.0f) s->grade = 'A';
    else if (s->marks >= 75.0f) s->grade = 'B';
    else if (s->marks >= 60.0f) s->grade = 'C';
    else if (s->marks >= 45.0f) s->grade = 'D';
    else s->grade = 'F';
}

void printTopper(struct Student s[], int n) {
    int top = 0;
    for (int i = 1; i < n; i++) {
        if (s[i].marks > s[top].marks) {
            top = i;
        }
    }
    printf("\nTopper: %s | Marks: %.2f\n", s[top].name, s[top].marks);
}

int main() {
    struct Student s[3];

    for (int i = 0; i < 3; i++) {
        printf("\nStudent %d Name: ", i + 1);
        scanf(" %[^\n]", s[i].name);
        printf("Roll No: ");
        scanf("%d", &s[i].rollno);
        printf("Marks: ");
        scanf("%f", &s[i].marks);
        assignGrade(&s[i]);
    }

    printf("\n%-10s %-25s %-10s %-6s\n", "Roll No", "Name", "Marks", "Grade");
    printf("--------------------------------------------------------\n");
    for (int i = 0; i < 3; i++) {
        printf("%-10d %-25s %-10.2f %-6c\n", s[i].rollno, s[i].name, s[i].marks, s[i].grade);
    }

    printTopper(s, 3);
    return 0;
}
```

### B - Task 4 (`task4.c`)

```c
#include <stdio.h>

struct Expense {
    char category[30];
    float amount;
};

int main() {
    struct Expense list[10];
    int count = 0, choice;

    while (1) {
        printf("\n1. Add Expense\n2. View All Expenses\n3. Save & Exit\nChoice: ");
        scanf("%d", &choice);

        if (choice == 1) {
            if (count >= 10) {
                printf("Limit reached (max 10).\n");
            } else {
                printf("Category: ");
                scanf(" %[^\n]", list[count].category);
                printf("Amount: ");
                scanf("%f", &list[count].amount);
                count++;
            }
        } else if (choice == 2) {
            float total = 0.0f;
            printf("\n--- Expenses ---\n");
            for (int i = 0; i < count; i++) {
                printf("%d. %s - %.2f\n", i + 1, list[i].category, list[i].amount);
                total += list[i].amount;
            }
            printf("Total: %.2f\n", total);
        } else if (choice == 3) {
            FILE *fp = fopen("expenses.txt", "w");
            if (fp != NULL) {
                for (int i = 0; i < count; i++) {
                    fprintf(fp, "%s, %.2f\n", list[i].category, list[i].amount);
                }
                fclose(fp);
            }
            printf("Saved to expenses.txt. Bye!\n");
            break;
        } else {
            printf("Invalid choice.\n");
        }
    }

    return 0;
}
```

---

## SECTION C (`capstone.c`)

```c
#include <stdio.h>

struct StudyLog {
    char subject[40];
    float hours[7];
};

void showReport(struct StudyLog logs[], int n) {
    for (int i = 0; i < n; i++) {
        float sum = 0.0f;
        for (int d = 0; d < 7; d++) {
            sum += logs[i].hours[d];
        }
        printf("\nSubject: %s | Weekly Total: %.2f | Daily Avg: %.2f\n",
               logs[i].subject, sum, sum / 7.0f);

        for (int d = 0; d < 7; d++) {
            int dots = (int)logs[i].hours[d];
            printf("  Day %d: ", d + 1);
            for (int k = 0; k < dots; k++) {
                printf("•");
            }
            printf("\n");
        }
    }
}

void saveReport(struct StudyLog logs[], int n) {
    FILE *fp = fopen("productivity_log.txt", "w");
    if (fp == NULL) {
        printf("File error!\n");
        return;
    }
    for (int i = 0; i < n; i++) {
        fprintf(fp, "%s", logs[i].subject);
        for (int d = 0; d < 7; d++) {
            fprintf(fp, ",%.2f", logs[i].hours[d]);
        }
        fprintf(fp, "\n");
    }
    fclose(fp);
}

int main() {
    struct StudyLog logs[3] = {
        {"C Programming", {0}},
        {"DBMS", {0}},
        {"Web Dev", {0}}
    };
    int choice;

    while (1) {
        printf("\n1. Log Today's Study Hours\n2. View Weekly Report\n3. Save & Exit\nChoice: ");
        scanf("%d", &choice);

        if (choice == 1) {
            int sIdx, day;
            float h;
            for (int i = 0; i < 3; i++) printf("%d. %s\n", i + 1, logs[i].subject);
            printf("Select subject (1-3): ");
            scanf("%d", &sIdx);
            printf("Select day (1-7): ");
            scanf("%d", &day);
            printf("Enter hours: ");
            scanf("%f", &h);

            if (sIdx >= 1 && sIdx <= 3 && day >= 1 && day <= 7 && h >= 0.0f && h <= 24.0f) {
                logs[sIdx - 1].hours[day - 1] += h;
            } else {
                printf("Invalid input!\n");
            }
        } else if (choice == 2) {
            showReport(logs, 3);
        } else if (choice == 3) {
            saveReport(logs, 3);
            printf("Saved to productivity_log.txt\n");
            break;
        } else {
            printf("Invalid choice.\n");
        }
    }

    return 0;
}
```

---

## SECTION D

**1. Prompt:**

Write a C program that takes 10 integers into an array using a loop, finds the maximum, minimum, and arithmetic mean (to 2 decimal places), sorts the array in ascending order, prints it, and displays whether the mean is closer to the minimum, closer to the maximum, or midway between them.

**2. AI Original (`d_ai.c`):**

```c
#include <stdio.h>

int main() {
    int a[10], sum = 0;
    printf("Enter 10 integers:\n");
    for (int i = 0; i < 10; i++) {
        scanf("%d", &a[i]);
        sum += a[i];
    }

    for (int i = 0; i < 9; i++) {
        for (int j = 0; j < 9 - i; j++) {
            if (a[j] > a[j + 1]) {
                int t = a[j];
                a[j] = a[j + 1];
                a[j + 1] = t;
            }
        }
    }

    int min = a[0], max = a[9];
    float mean = sum / 10.0f;

    printf("Min: %d, Max: %d, Mean: %.2f\n", min, max, mean);
    printf("Sorted: ");
    for (int i = 0; i < 10; i++) printf("%d ", a[i]);
    printf("\n");

    if ((mean - min) == (max - mean))
        printf("Mean is midway between min and max.\n");
    else if ((mean - min) < (max - mean))
        printf("Mean is closer to min.\n");
    else
        printf("Mean is closer to max.\n");

    return 0;
}
```

**3. Corrected Version (`d_fixed.c`):**

```c
#include <stdio.h>
#include <math.h>

int main() {
    int a[10];
    long long sum = 0;

    printf("Enter 10 integers:\n");
    for (int i = 0; i < 10; i++) {
        scanf("%d", &a[i]);
        sum += a[i];
    }

    for (int i = 0; i < 9; i++) {
        for (int j = 0; j < 9 - i; j++) {
            if (a[j] > a[j + 1]) {
                int t = a[j];
                a[j] = a[j + 1];
                a[j + 1] = t;
            }
        }
    }

    int min = a[0], max = a[9];
    double mean = (double)sum / 10.0;

    printf("Min: %d, Max: %d, Mean: %.2f\n", min, max, mean);
    printf("Sorted: ");
    for (int i = 0; i < 10; i++) printf("%d ", a[i]);
    printf("\n");

    double dMin = fabs(mean - min);
    double dMax = fabs(max - mean);

    if (fabs(dMin - dMax) < 1e-6)
        printf("Mean is midway between min and max.\n");
    else if (dMin < dMax)
        printf("Mean is closer to min.\n");
    else
        printf("Mean is closer to max.\n");

    return 0;
}
```

**4. Note:**

The original AI-generated code used `int` for the sum and an exact `==` comparison for floating-point values. This could cause incorrect results in midway cases due to floating-point precision and rounding. It could also cause integer overflow when handling large values.

To fix these issues, the following changes were made:

- Changed `sum` from `int` to `long long`.
- Changed the mean and distance calculations to `double`.
- Replaced exact equality checking with `fabs(dMin - dMax) < 1e-6` to handle floating-point precision more reliably.

This makes the corrected program more accurate and reliable.
