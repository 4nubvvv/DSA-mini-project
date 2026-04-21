# DSA-mini-project
/*
 * =============================================
 *     STUDENT SEARCH SYSTEM
 *     DSA Mini Project - Unit 2
 *     Language: C
 * =============================================
 */

#include <stdio.h>
#include <string.h>
#include <stdlib.h>

#define MAX_STUDENTS 100

// -----------------------------------------------
//           STUDENT STRUCTURE
// -----------------------------------------------
typedef struct {
    int rollNo;
    char name[50];
    char branch[30];
    float cgpa;
} Student;

// Global array to store students
Student students[MAX_STUDENTS];
int totalStudents = 0;

// -----------------------------------------------
//           UTILITY FUNCTIONS
// -----------------------------------------------
void printLine() {
    printf("================================================\n");
}

void printHeader() {
    printLine();
    printf("         STUDENT SEARCH SYSTEM\n");
    printLine();
}

void printStudentInfo(Student s) {
    printf("  Roll No : %d\n", s.rollNo);
    printf("  Name    : %s\n", s.name);
    printf("  Branch  : %s\n", s.branch);
    printf("  CGPA    : %.2f\n", s.cgpa);
    printf("  ----------------------------------------\n");
}

// -----------------------------------------------
//           ADD STUDENT
// -----------------------------------------------
void addStudent() {
    if (totalStudents >= MAX_STUDENTS) {
        printf("  [!] Database is full! Cannot add more students.\n");
        return;
    }

    Student s;
    printf("\n  --- Add New Student ---\n");

    printf("  Enter Roll No  : ");
    scanf("%d", &s.rollNo);

    // Check duplicate roll number
    for (int i = 0; i < totalStudents; i++) {
        if (students[i].rollNo == s.rollNo) {
            printf("  [!] Roll No %d already exists!\n", s.rollNo);
            return;
        }
    }

    printf("  Enter Name     : ");
    scanf(" %[^\n]", s.name);

    printf("  Enter Branch   : ");
    scanf(" %[^\n]", s.branch);

    printf("  Enter CGPA     : ");
    scanf("%f", &s.cgpa);

    students[totalStudents++] = s;
    printf("  [+] Student added successfully!\n");
}

// -----------------------------------------------
//           DISPLAY ALL STUDENTS
// -----------------------------------------------
void displayAll() {
    if (totalStudents == 0) {
        printf("  [!] No students in database.\n");
        return;
    }
    printf("\n  --- All Students (%d) ---\n", totalStudents);
    printLine();
    for (int i = 0; i < totalStudents; i++) {
        printStudentInfo(students[i]);
    }
}

// -----------------------------------------------
//    SEARCH BY ROLL NO (Linear Search)
// -----------------------------------------------
void searchByRollNo() {
    int roll;
    printf("\n  Enter Roll No to search: ");
    scanf("%d", &roll);

    printf("\n  Searching...\n");
    for (int i = 0; i < totalStudents; i++) {
        if (students[i].rollNo == roll) {
            printf("  [+] Student Found!\n");
            printLine();
            printStudentInfo(students[i]);
            return;
        }
    }
    printf("  [!] No student found with Roll No: %d\n", roll);
}

// -----------------------------------------------
//    SEARCH BY NAME (Linear Search)
// -----------------------------------------------
void searchByName() {
    char searchName[50];
    int found = 0;

    printf("\n  Enter Name to search: ");
    scanf(" %[^\n]", searchName);

    printf("\n  Searching...\n");
    printLine();

    for (int i = 0; i < totalStudents; i++) {
        char sName[50], dbName[50];
        strcpy(sName, searchName);
        strcpy(dbName, students[i].name);

        // Convert both to lowercase for comparison
        for (int j = 0; sName[j]; j++)
            if (sName[j] >= 'A' && sName[j] <= 'Z') sName[j] += 32;
        for (int j = 0; dbName[j]; j++)
            if (dbName[j] >= 'A' && dbName[j] <= 'Z') dbName[j] += 32;

        if (strstr(dbName, sName) != NULL) {
            printf("  [+] Match Found!\n");
            printStudentInfo(students[i]);
            found++;
        }
    }

    if (!found)
        printf("  [!] No student found with name: %s\n", searchName);
    else
        printf("  Total matches: %d\n", found);
}

// -----------------------------------------------
//    SEARCH BY BRANCH
// -----------------------------------------------
void searchByBranch() {
    char branch[30];
    int found = 0;

    printf("\n  Enter Branch to search: ");
    scanf(" %[^\n]", branch);

    printf("\n  Searching students in '%s'...\n", branch);
    printLine();

    for (int i = 0; i < totalStudents; i++) {
        char sBranch[30], dbBranch[30];
        strcpy(sBranch, branch);
        strcpy(dbBranch, students[i].branch);

        for (int j = 0; sBranch[j]; j++)
            if (sBranch[j] >= 'A' && sBranch[j] <= 'Z') sBranch[j] += 32;
        for (int j = 0; dbBranch[j]; j++)
            if (dbBranch[j] >= 'A' && dbBranch[j] <= 'Z') dbBranch[j] += 32;

        if (strstr(dbBranch, sBranch) != NULL) {
            printStudentInfo(students[i]);
            found++;
        }
    }

    if (!found)
        printf("  [!] No students found in branch: %s\n", branch);
    else
        printf("  Total: %d student(s) found.\n", found);
}

// -----------------------------------------------
//    SEARCH BY CGPA RANGE
// -----------------------------------------------
void searchByCGPA() {
    float minCGPA, maxCGPA;
    int found = 0;

    printf("\n  Enter Minimum CGPA: ");
    scanf("%f", &minCGPA);
    printf("  Enter Maximum CGPA: ");
    scanf("%f", &maxCGPA);

    printf("\n  Students with CGPA between %.2f and %.2f:\n", minCGPA, maxCGPA);
    printLine();

    for (int i = 0; i < totalStudents; i++) {
        if (students[i].cgpa >= minCGPA && students[i].cgpa <= maxCGPA) {
            printStudentInfo(students[i]);
            found++;
        }
    }

    if (!found)
        printf("  [!] No students found in this CGPA range.\n");
    else
        printf("  Total: %d student(s) found.\n", found);
}

// -----------------------------------------------
//    BINARY SEARCH BY ROLL NO (after sorting)
// -----------------------------------------------
void sortByRollNo() {
    for (int i = 0; i < totalStudents - 1; i++) {
        for (int j = 0; j < totalStudents - i - 1; j++) {
            if (students[j].rollNo > students[j+1].rollNo) {
                Student temp = students[j];
                students[j] = students[j+1];
                students[j+1] = temp;
            }
        }
    }
}

void binarySearchByRollNo() {
    int roll;
    printf("\n  Enter Roll No for Binary Search: ");
    scanf("%d", &roll);

    sortByRollNo();

    int low = 0, high = totalStudents - 1, mid;
    printf("  Performing Binary Search...\n");

    while (low <= high) {
        mid = (low + high) / 2;
        if (students[mid].rollNo == roll) {
            printf("  [+] Student Found!\n");
            printLine();
            printStudentInfo(students[mid]);
            return;
        } else if (students[mid].rollNo < roll) {
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }
    printf("  [!] No student found with Roll No: %d\n", roll);
}

// -----------------------------------------------
//    DELETE STUDENT BY ROLL NO
// -----------------------------------------------
void deleteStudent() {
    int roll;
    printf("\n  Enter Roll No to delete: ");
    scanf("%d", &roll);

    for (int i = 0; i < totalStudents; i++) {
        if (students[i].rollNo == roll) {
            for (int j = i; j < totalStudents - 1; j++) {
                students[j] = students[j+1];
            }
            totalStudents--;
            printf("  [+] Student with Roll No %d deleted successfully!\n", roll);
            return;
        }
    }
    printf("  [!] Student with Roll No %d not found!\n", roll);
}

// -----------------------------------------------
//    LOAD SAMPLE DATA
// -----------------------------------------------
void loadSampleData() {
    students[0] = (Student){101, "Rahul Sharma", "CSE", 8.5};
    students[1] = (Student){102, "Priya Singh",  "ECE", 7.9};
    students[2] = (Student){103, "Amit Kumar",   "CSE", 9.1};
    students[3] = (Student){104, "Neha Gupta",   "ME",  7.2};
    students[4] = (Student){105, "Rohit Verma",  "CSE", 8.0};
    totalStudents = 5;
    printf("  [+] 5 sample students loaded!\n");
}

// -----------------------------------------------
//              MAIN MENU
// -----------------------------------------------
int main() {
    int choice;

    printHeader();
    printf("  Loading sample data...\n");
    loadSampleData();

    while (1) {
        printf("\n");
        printLine();
        printf("              MAIN MENU\n");
        printLine();
        printf("  1. Add Student\n");
        printf("  2. Display All Students\n");
        printf("  3. Search by Roll No (Linear)\n");
        printf("  4. Search by Name\n");
        printf("  5. Search by Branch\n");
        printf("  6. Search by CGPA Range\n");
        printf("  7. Search by Roll No (Binary)\n");
        printf("  8. Delete Student\n");
        printf("  0. Exit\n");
        printLine();
        printf("  Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1: addStudent();           break;
            case 2: displayAll();           break;
            case 3: searchByRollNo();       break;
            case 4: searchByName();         break;
            case 5: searchByBranch();       break;
            case 6: searchByCGPA();         break;
            case 7: binarySearchByRollNo(); break;
            case 8: deleteStudent();        break;
            case 0:
                printf("\n  Goodbye! All the best bhai! :)\n\n");
                return 0;
            default:
                printf("  [!] Invalid choice! Try again.\n");
        }
    }

    return 0;
}
