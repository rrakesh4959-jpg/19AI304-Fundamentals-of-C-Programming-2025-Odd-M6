# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
## 11. Implementation of the concept of pointer to function.
## 12. Implementation of programs using structure and union.
## 13. Implementation of programs for different storage classes.
# Ex.No:26
  Develop a C program using static storage class in function with parameter and without return to display the incremental float values as indicated in the following output.
| Input | Output                                       |
|-------|----------------------------------------------|
| 1     | 101.25&nbsp;&nbsp;201.50&nbsp;&nbsp;301.75&nbsp;&nbsp;402.00&nbsp;&nbsp;502.75 |
# Date : 
# Aim:
To develop a C program using the static storage class in a function with a parameter and without a return value to display the required output.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  a. Declare an integer variable `input` to store the user’s number.  
  b. Inside the function `display(int n)`, declare a static float variable `base` and initialize it to 100.25.
### Step 4:
  Read an integer from the user and store it in `input`.
### Step 5:
  Call the function `display(input)` five times.
### Step 6:
  Inside the `display` function, for each call:  
  a. Calculate the sum of `base` and `n`.  
  b. Display the value.  
  c. Increase the value of `base` by 100.25.
### Step 7:
  Repeat Step 6 for all function calls.
### Step 8:
  Stop
# Program:
#include <stdio.h>

// Function declaration: parameterized, no return value
void displayCount(int value);

int main() {
    int n, i, num;

    printf("How many times do you want to call the function? ");
    scanf("%d", &n);

    for (i = 0; i < n; i++) {
        printf("Enter value %d: ", i + 1);
        scanf("%d", &num);
        displayCount(num);
    }

    return 0;
}

// Function using static storage class
void displayCount(int value) {
    // static local variables are initialized only once and retain their values
    static int callCount = 0;
    static int total = 0;

    callCount++;
    total += value;

    printf("Call %d: Value = %d | Running Total = %d\n", callCount, value, total);
}
# Output:
How many times do you want to call the function? 3
Enter value 1: 10
Call 1: Value = 10 | Running Total = 10
Enter value 2: 25
Call 2: Value = 25 | Running Total = 35
Enter value 3: 15
Call 3: Value = 15 | Running Total = 50
# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:27
  Implement a C program to perform arithmetic operations (addition, subtraction, multiplication, division) on two integers using function pointers. The user should input two numbers and select the desired operation from a menu.
# Date : 
# Aim:
  To implement a C program that uses function pointers to perform arithmetic operations (add, subtract, multiply, divide) on two integers based on user choice.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare four functions to perform arithmetic operations:  
  - `add(int a, int b)`  
  - `subtract(int a, int b)`  
  - `multiply(int a, int b)`  
  - `divide(int a, int b)`
### Step 4:
  Declare a function pointer `int (*operation)(int, int)` to point to any of the arithmetic functions.
### Step 5:
  Input two integers from the user (`num1` and `num2`).
### Step 6:
  Display a menu for the user to choose an operation:  
  - Add  
  - Subtract  
  - Multiply  
  - Divide
### Step 7:
  Read the user’s choice.
### Step 8:
  Use a switch statement to assign the function pointer `operation` to the appropriate function based on the user’s choice.  
  - **Step 8.1:** If the choice is 4 (divide), check if the second number is zero. If yes, display an error and terminate.  
  - **Step 8.2:** If the choice is invalid, display an error and terminate.
### Step 9:
  Call the function using the function pointer and store the result in a variable `result`.
### Step 10:
  Display the result.
### Step 11:
  Stop
# Program:
#include <stdio.h>

// Function declarations
int add(int a, int b);
int subtract(int a, int b);
int multiply(int a, int b);
int divide(int a, int b);

int main() {
    int num1, num2, choice, result;

    // Declare a function pointer that takes two ints and returns an int
    int (*operation)(int, int) = NULL;

    printf("Enter two integers: ");
    scanf("%d %d", &num1, &num2);

    printf("\nChoose an operation:\n");
    printf("1. Add\n");
    printf("2. Subtract\n");
    printf("3. Multiply\n");
    printf("4. Divide\n");
    printf("Enter your choice (1-4): ");
    scanf("%d", &choice);

    // Assign the selected function's address to the function pointer
    switch (choice) {
        case 1:
            operation = add;
            break;
        case 2:
            operation = subtract;
            break;
        case 3:
            operation = multiply;
            break;
        case 4:
            if (num2 == 0) {
                printf("Error: Division by zero is not allowed.\n");
                return 1;
            }
            operation = divide;
            break;
        default:
            printf("Invalid choice. Please select a number between 1 and 4.\n");
            return 1;
    }

    // Call the chosen function using the function pointer
    result = operation(num1, num2);
    printf("Result: %d\n", result);

    return 0;
}

int add(int a, int b) {
    return a + b;
}

int subtract(int a, int b) {
    return a - b;
}

int multiply(int a, int b) {
    return a * b;
}

int divide(int a, int b) {
    return a / b;
}
# Output:
Enter two integers: 20 5

Choose an operation:
1. Add
2. Subtract
3. Multiply
4. Divide
Enter your choice (1-4): 3
Result: 100
# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:28
  Develop a C program to store details of n employees (employee number, name, and salary) using structures, and display the employee(s) with the highest salary.
# Date : 
# Aim:
  To develop and implement a C program that uses a structure to store employee details (employee number, name, and salary) and determine the employee(s) with the highest salary.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure `employee` with the following members:  
  - `eno` (employee number)  
  - `ename` (employee name)  
  - `salary` (employee salary)
### Step 4:
  Declare an array of structures to store details of multiple employees.
### Step 5:
  Input the number of employees, `n`.
### Step 6:
  For each employee (`i = 0` to `n-1`), do the following:  
  - **Step 6.1:** Input employee number.  
  - **Step 6.2:** Input employee name (allow spaces).  
  - **Step 6.3:** Input employee salary.  
  - **Step 6.4 (Optional):** Print the entered details for verification.
### Step 7:
  Initialize a variable `high` with the salary of the first employee.
### Step 8:
  For each employee (`i = 1` to `n-1`), do the following:  
  - **Step 8.1:** Compare employee salary with `high`.  
  - **Step 8.2:** If the salary is greater than `high`, update `high` with this salary.
### Step 9:
  Print the details of employee(s) whose salary matches `high`:  
  - **Step 9.1:** Loop through all employees.  
  - **Step 9.2:** If employee salary equals `high`, print employee number, name, and salary.
### Step 10:
  Stop
# Program:
#include <stdio.h>
#include <string.h>

// Define structure to store employee details
struct Employee {
    int empNo;
    char name[50];
    float salary;
};

int main() {
    struct Employee emp[100];
    int n, i;
    float maxSalary;

    printf("Enter the number of employees: ");
    scanf("%d", &n);

    if (n <= 0 || n > 100) {
        printf("Please enter a valid number of employees (1 to 100).\n");
        return 1;
    }

    // Input details for each employee
    for (i = 0; i < n; i++) {
        printf("\nEnter details for Employee %d:\n", i + 1);

        printf("Employee Number: ");
        scanf("%d", &emp[i].empNo);

        // Consume the leftover newline character before reading the name
        getchar();

        printf("Name: ");
        fgets(emp[i].name, sizeof(emp[i].name), stdin);
        size_t len = strlen(emp[i].name);
        if (len > 0 && emp[i].name[len - 1] == '\n') {
            emp[i].name[len - 1] = '\0';
        }

        printf("Salary: ");
        scanf("%f", &emp[i].salary);
    }

    // Find the highest salary
    maxSalary = emp[0].salary;
    for (i = 1; i < n; i++) {
        if (emp[i].salary > maxSalary) {
            maxSalary = emp[i].salary;
        }
    }

    // Display all employee(s) matching the highest salary
    printf("\nEmployee(s) with the highest salary (%.2f):\n", maxSalary);
    for (i = 0; i < n; i++) {
        if (emp[i].salary == maxSalary) {
            printf("Employee Number: %d | Name: %s | Salary: %.2f\n",
                   emp[i].empNo, emp[i].name, emp[i].salary);
        }
    }

    return 0;
}
# Output:
Enter the number of employees: 3

Enter details for Employee 1:
Employee Number: 101
Name: Arun Kumar
Salary: 55000

Enter details for Employee 2:
Employee Number: 102
Name: Priya Nair
Salary: 68000

Enter details for Employee 3:
Employee Number: 103
Name: Vikram Rao
Salary: 68000

Employee(s) with the highest salary (68000.00):
Employee Number: 102 | Name: Priya Nair | Salary: 68000.00
Employee Number: 103 | Name: Vikram Rao | Salary: 68000.00
# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:29
  Create the C program to calculate the present age of a person by passing structure as a reference.
# Date : 
# Aim:
  To create a C program that uses a structure to store the current date and birth date, and to calculate the person’s present age in years, months, and days by passing the structure as a reference.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure named `date` with members to store:  
  - Current date (`c_date`, `c_month`, `c_year`)  
  - Birth date (`b_date`, `b_month`, `b_year`)  
  - Calculated age (`cal_date`, `cal_month`, `cal_year`)
### Step 4:
  Initialize a structure variable with the current date and birth date values.
### Step 5:
  Pass the structure variable to a function `findAge()` by reference.
### Step 6:
  Inside `findAge()`:  
  - a. Declare an integer array `month[]` to store the number of days in each month.  
  - b. If the birth date is greater than the current date:  
     - Add the number of days of the previous month to the current date.  
     - Decrease the current month by 1.  
  - c. If the birth month is greater than the current month:  
     - Decrease the current year by 1.  
     - Add 12 to the current month.  
  - d. Calculate the age in days, months, and years by subtracting the corresponding birth values from the current values.
### Step 7:
  Return the structure pointer containing the calculated age.
### Step 8:
  Display the calculated age (years, months, and days) in the `main` function.
### Step 9:
  Stop
# Program:
#include <stdio.h>

// Structure to store a date
struct Date {
    int day;
    int month;
    int year;
};

// Function declarations
int isLeapYear(int year);
int daysInMonth(int month, int year);
void calculateAge(struct Date *current, struct Date *birth, struct Date *age);

int main() {
    struct Date current, birth, age;

    printf("Enter the current date (DD MM YYYY): ");
    scanf("%d %d %d", &current.day, &current.month, &current.year);

    printf("Enter the birth date (DD MM YYYY): ");
    scanf("%d %d %d", &birth.day, &birth.month, &birth.year);

    // Basic validation: birth date should not be after current date
    if (birth.year > current.year ||
        (birth.year == current.year && birth.month > current.month) ||
        (birth.year == current.year && birth.month == current.month && birth.day > current.day)) {
        printf("Invalid input: Birth date cannot be in the future.\n");
        return 1;
    }

    // Pass structures by reference (addresses)
    calculateAge(&current, &birth, &age);

    printf("\nPresent Age: %d years, %d months, and %d days.\n", age.year, age.month, age.day);

    return 0;
}

// Helper function to check for leap year
int isLeapYear(int year) {
    return (year % 4 == 0 && year % 100 != 0) || (year % 400 == 0);
}

// Helper function to return the number of days in a given month
int daysInMonth(int month, int year) {
    if (month == 2) {
        return isLeapYear(year) ? 29 : 28;
    } else if (month == 4 || month == 6 || month == 9 || month == 11) {
        return 30;
    } else {
        return 31;
    }
}

// Function to calculate age by passing structures as pointers (call by reference)
void calculateAge(struct Date *current, struct Date *birth, struct Date *age) {
    int currDay = current->day;
    int currMonth = current->month;
    int currYear = current->year;

    // Borrow days from the previous month if birth day > current day
    if (birth->day > currDay) {
        int prevMonth = currMonth - 1;
        int prevYear = currYear;
        if (prevMonth == 0) {
            prevMonth = 12;
            prevYear--;
        }
        currDay += daysInMonth(prevMonth, prevYear);
        currMonth--;
    }

    // Borrow months from the previous year if birth month > current month
    if (birth->month > currMonth) {
        currMonth += 12;
        currYear--;
    }

    // Store the calculated age directly in the referenced structure
    age->day = currDay - birth->day;
    age->month = currMonth - birth->month;
    age->year = currYear - birth->year;
}
# Output:
Enter the current date (DD MM YYYY): 22 12 2026
Enter the birth date (DD MM YYYY): 15 08 2005

Present Age: 21 years, 4 months, and 7 days.
# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:30
  Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.
# Date : 
# Aim:
  To build a program in C that uses a pointer to a union to store an integer value and display it in both integer and character format.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a union `abc` with the following members:  
  - `int a`  
  - `char b`
### Step 4:
  Declare a union variable `var` of type `abc`.
### Step 5:
  Declare a pointer `ptr` of type `union abc*`.
### Step 6:
  Assign the address of `var` to `ptr`.
### Step 7:
  Store an integer value (e.g., 90) in `var.a`.
### Step 8:
  Access and print the value of `a` using the pointer `ptr` in integer format.
### Step 9:
  Access and print the same value using the pointer `ptr` in character format.
### Step 10:
  Stop
# Program:
#include <stdio.h>

// Define a union with an integer and a character member
union Data {
    int num;
    char ch;
};

int main() {
    union Data d;
    union Data *ptr = &d; // Pointer to the union

    printf("Enter an integer value (e.g., 65 for 'A'): ");
    scanf("%d", &ptr->num);

    // Display the value in both integer and character format using the pointer
    printf("Integer format:   %d\n", ptr->num);
    printf("Character format: %c\n", ptr->ch);

    return 0;
}
# Output:
Enter an integer value (e.g., 65 for 'A'): 65
Integer format:   65
Character format: A
# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


