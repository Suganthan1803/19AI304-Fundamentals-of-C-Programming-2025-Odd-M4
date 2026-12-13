# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M4
# IAPR-4- Module 4 - FoC
## 7. Implementation of Functions.
## 8. Implementation of passing parameters.
# Ex.No:16
  Implement a C program to read a date in the format DD/MM/YYYY and determine whether the entered date is valid. The program should check the correctness of the day, month, and year, including leap year calculations for February.
# Date : 12/11/2026
# Aim:
 To implement a C program that validates a user-entered date using a function without parameters and without return value, ensuring the correctness of day, month, year, and leap year conditions.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
### Call the function `validateDate()`.
### Inside `validateDate()` function:
### Step 4: 
  Declare variables `dd`, `mm`, and `yy`.
### Step 5: 
  Ask the user to enter a date in `DD/MM/YYYY` format.
### Step 6: 
  Read the date values using `scanf`.
### Step 7: 
  Check if the year is between **1900 and 9999**.
 - If the year is invalid, display **"Year is not valid"** and stop further checks.
### Step 8: 
  Check if the month is between **1 and 12**.
- If the month is invalid, display **"Month is not valid"** and stop further checks.
### Step 9: 
  If the month has **31 days**, check if the day is between **1 and 31**.
### Step 10: 
  If the month has **30 days**, check if the day is between **1 and 30**.
### Step 11: 
  If the month is **February**:
  - Check if the day is between **1 and 28**, or if the day is **29**, verify if it's a **leap year**.
### Step 12: 
  If any valid condition is satisfied, display **"Date is valid."**
### Step 13: 
  Otherwise, display **"Date is invalid."**
### Step 14: 
  Stop
# Program:
#include <stdio.h>

// Function with no parameters and no return value to validate a DD/MM/YYYY date
void validateDate(void) {
    int dd, mm, yy;
    int isLeap = 0;
    int maxDays = 0;

    printf("Enter date (DD/MM/YYYY): ");
    scanf("%d/%d/%d", &dd, &mm, &yy);

    // Check year validity (1900 to 9999)
    if (yy < 1900 || yy > 9999) {
        printf("Year is not valid.\n");
        return;
    }

    // Check month validity (1 to 12)
    if (mm < 1 || mm > 12) {
        printf("Month is not valid.\n");
        return;
    }

    // Determine leap year status for yy
    if ((yy % 400 == 0) || (yy % 4 == 0 && yy % 100 != 0)) {
        isLeap = 1;
    }

    // Determine maximum days in the given month
    if (mm == 1 || mm == 3 || mm == 5 || mm == 7 ||
        mm == 8 || mm == 10 || mm == 12) {
        maxDays = 31;
    } else if (mm == 4 || mm == 6 || mm == 9 || mm == 11) {
        maxDays = 30;
    } else {
        // February: 29 days in a leap year, 28 otherwise
        maxDays = isLeap ? 29 : 28;
    }

    // Check day validity
    if (dd >= 1 && dd <= maxDays) {
        printf("Date is valid.\n");
    } else {
        printf("Date is invalid.\n");
    }
}

int main() {
    validateDate();
    return 0;
}
# Output:
<img width="402" height="117" alt="image" src="https://github.com/user-attachments/assets/9280ca55-2f5a-4753-8ec7-6c234b7a1e25" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M4
# IAPR-4- Module 4 - FoC
# Ex.No:17
  Develop a C program to read two numbers from the user and determine the maximum and minimum values. Use user-defined functions with arguments and return values—one function to find the maximum (max()) and another to find the minimum (min()).
# Date : 12/11/2026
# Aim:
 To develop a C program that uses functions with parameters and return values to compute and display the maximum and minimum of two user-entered numbers.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare variables `num1`, `num2`, `maximum`, and `minimum`.
### Step 4: 
  Ask the user to enter two numbers.
### Step 5: 
  Read the numbers using `scanf`.
### Step 6: 
  Call the function `max(num1, num2)`.
### Step 7: 
  Inside function `max(num1, num2)`:
- **Step 7.1:** Receive two integer arguments.  
- **Step 7.2:** Compare the two numbers.  
- **Step 7.3:** If `num1 > num2`, return `num1`.  
- **Step 7.4:** Otherwise, return `num2`.
### Step 8: 
  Store the returned value in `maximum`.
### Step 9: 
  Call the function `min(num1, num2)`.
### Step 10: 
  Inside function `min(num1, num2)`:
- **Step 10.1:** Receive two integer arguments.  
- **Step 10.2:** Compare the two numbers.  
- **Step 10.3:** If `num1 > num2`, return `num2`.  
- **Step 10.4:** Otherwise, return `num1`.
### Step 11: 
  Store the returned value in `minimum`.
### Step 12: 
  Display the returned maximum and minimum values.
### Step 13: 
  Stop
# Program:
#include <stdio.h>

// Function to return the maximum of two integers
int max(int a, int b) {
    if (a > b) {
        return a;
    } else {
        return b;
    }
}

// Function to return the minimum of two integers
int min(int a, int b) {
    if (a > b) {
        return b;
    } else {
        return a;
    }
}

int main() {
    int num1, num2;
    int maximum, minimum;

    // Prompt user to enter two numbers
    printf("Enter two numbers: ");
    scanf("%d %d", &num1, &num2);

    // Compute maximum and minimum using user-defined functions
    maximum = max(num1, num2);
    minimum = min(num1, num2);

    // Display results
    printf("Maximum: %d\n", maximum);
    printf("Minimum: %d\n", minimum);

    return 0;
}
# Output:
<img width="317" height="182" alt="image" src="https://github.com/user-attachments/assets/2a57db9a-5628-4a06-acc4-ed60a4170f5f" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M4
# IAPR-4- Module 4 - FoC
# Ex.No:18
  Develop a C program to convert temperatures between Celsius and Fahrenheit: Convert Celsius to Fahrenheit using a function that returns the converted value. Convert Fahrenheit to Celsius using another function that returns the converted value. Display the results in the main() function.
# Date : 12/11/2026
# Aim:
 To develop a C program that converts temperatures between Celsius and Fahrenheit using functions with return values.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.  
### Step 3:
 Declare function prototypes:
 - `float celtof();`  
 - `float ftocel();`
### Step 4: 
  Enter the `main()` function.
### Step 5:
  Call the `celtof()` function to convert Celsius to Fahrenheit.
### Step 6: 
  Inside `celtof()` function:
 - Declare float variables `C` and `F`.  
 - Display the message: **"Enter the temperature in Celsius"**.  
 - Read the value of `C` from the user.  
 - Calculate Fahrenheit using the formula: `F = (C * 9 / 5) + 32`.  
 - Return `F` to `main()`.
### Step 7: 
  Print the returned Fahrenheit value in `main()`.
### Step 8: 
  Call the `ftocel()` function to convert Fahrenheit to Celsius.
### Step 9: 
  Inside `ftocel()` function:
 - Declare float variables `f` and `celsius`.  
 - Display the message: **"Enter the temperature in Fahrenheit"**.  
 - Read the value of `f` from the user.  
 - Calculate Celsius using the formula: `celsius = (f - 32) * 5 / 9`.  
 - Return `celsius` to `main()`.
### Step 10: 
 Print the returned Celsius value in `main()`.
### Step 11: 
 Stop
# Program:
#include <stdio.h>

// Function prototypes
float celtof();
float ftocel();

int main() {
    float fahrenheit, celsius;

    // Convert Celsius to Fahrenheit and display result in main()
    fahrenheit = celtof();
    printf("Temperature in Fahrenheit: %.2f\n", fahrenheit);

    // Convert Fahrenheit to Celsius and display result in main()
    celsius = ftocel();
    printf("Temperature in Celsius: %.2f\n", celsius);

    return 0;
}

// Function to convert Celsius to Fahrenheit
float celtof() {
    float C, F;

    printf("Enter the temperature in Celsius: ");
    scanf("%f", &C);

    F = (C * 9.0f / 5.0f) + 32.0f;
    return F;
}

// Function to convert Fahrenheit to Celsius
float ftocel() {
    float f, celsius;

    printf("Enter the temperature in Fahrenheit: ");
    scanf("%f", &f);

    celsius = (f - 32.0f) * 5.0f / 9.0f;
    return celsius;
}
# Output:
<img width="472" height="192" alt="image" src="https://github.com/user-attachments/assets/082dccc4-b93c-40fd-82ae-e28bb17926c7" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

 
# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M4
# IAPR-4- Module 4 - FoC
# Ex.No:19
  Build a C program to print the elements of a given 4×4 matrix in spiral order starting from the top-left element and moving clockwise,using a user-defined parameterized function without return spiralPrint().
# Date : 12/11/2026
# Aim:
 To build a C program to display the elements of a 2D array in spiral form, traversing the outer elements first and then moving inward in a clockwise direction, using a user-defined parameterized function without return spiralPrint().
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.  
### Step 3: 
  Define constants `R` and `C` for the number of rows and columns in the matrix.
### Step 4: 
  Declare a function `spiralPrint(int m, int n, int a[R][C])` to print the matrix in spiral order.
### Step 5: 
  Inside `spiralPrint()` function:
 - Initialize variables:  
   - `k = 0` → starting row index  
   - `l = 0` → starting column index  
   - `m` → ending row index  
   - `n` → ending column index  
 - Repeat the following while `k < m` and `l < n`:
   - a. **Print the top row from left to right**:  
     - Loop from column `l` to `n-1` and print `a[k][i]`.  
     - Increment `k`.       
   - b. **Print the last column from top to bottom**:  
     - Loop from row `k` to `m-1` and print `a[i][n-1]`.  
     - Decrement `n`.       
   - c. **If `k < m`, print the bottom row from right to left**:  
     - Loop from column `n-1` to `l` and print `a[m-1][i]`.  
     - Decrement `m`.       
   - d. **If `l < n`, print the first column from bottom to top**:  
     - Loop from row `m-1` to `k` and print `a[i][l]`.  
     - Increment `l`.
### Step 6: 
  In the `main()` function:
- Declare and initialize a 4×4 matrix `a`.  
- Call `spiralPrint(R, C, a)` to print the elements in spiral order.
### Step 7: 
  Stop
# Program:
#include <stdio.h>

#define R 4
#define C 4

// Function to print a matrix in clockwise spiral order (no return value)
void spiralPrint(int m, int n, int a[R][C]) {
    int i;
    int k = 0; // Starting row index
    int l = 0; // Starting column index

    printf("Spiral Order:\n");

    while (k < m && l < n) {
        // a. Print the top row from left to right
        for (i = l; i < n; i++) {
            printf("%d ", a[k][i]);
        }
        k++;

        // b. Print the last column from top to bottom
        for (i = k; i < m; i++) {
            printf("%d ", a[i][n - 1]);
        }
        n--;

        // c. If k < m, print the bottom row from right to left
        if (k < m) {
            for (i = n - 1; i >= l; i--) {
                printf("%d ", a[m - 1][i]);
            }
            m--;
        }

        // d. If l < n, print the first column from bottom to top
        if (l < n) {
            for (i = m - 1; i >= k; i--) {
                printf("%d ", a[i][l]);
            }
            l++;
        }
    }
    printf("\n");
}

int main() {
    int a[R][C] = {
        {1,  2,  3,  4},
        {5,  6,  7,  8},
        {9,  10, 11, 12},
        {13, 14, 15, 16}
    };

    spiralPrint(R, C, a);

    return 0;
}
# Output:
<img width="445" height="136" alt="image" src="https://github.com/user-attachments/assets/6b96327e-4722-4b43-8d65-7904841b6687" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M4
# IAPR-4- Module 4 - FoC
# Ex.No:20
  Build a C program to convert a string such that the first and last characters, as well as the characters before and after each space, are converted to uppercase. Implement this using a user-defined parameterized function without return.
# Date : 12/11/2026
# Aim:
To build a C program to convert a string as described above, using a user-defined parameterized function without return convertFirstCLastC(char str[]).
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.  
### Step 3: 
  Declare a user-defined void function `convertFirstCLastC(char str[])` that takes the string as a parameter.
### Step 4: 
 Inside `convertFirstCLastC(char str[])` function:
 - Find the length of the string `len`.  
 - Convert the first character `str[0]` to uppercase.  
 - Loop through the string from index `1` to `len-2`:  
   - If a character is a space, capitalize the character before and after it.  
 - Convert the last character `str[len-1]` to uppercase.
### Step 5: 
 In `main()` function:
 - Declare a string `str[100]`.  
 - Read the input string from the user.  
 - Call the function `convertFirstCLastC(char str[])`.  
 - Print the modified string.
### Step 6: 
 Stop
# Program:
#include <stdio.h>
#include <string.h>

// Helper to convert a lowercase letter to uppercase without extra headers
static char toUpperChar(char ch) {
    if (ch >= 'a' && ch <= 'z') {
        return (char)(ch - ('a' - 'A'));
    }
    return ch;
}

// Function with parameter and no return value to modify string in place
void convertFirstCLastC(char str[]) {
    int len = (int)strlen(str);
    int i;

    if (len <= 0) {
        return;
    }

    // Capitalize first character
    str[0] = toUpperChar(str[0]);

    // Capitalize characters immediately before and after each space
    for (i = 1; i <= len - 2; i++) {
        if (str[i] == ' ') {
            str[i - 1] = toUpperChar(str[i - 1]);
            str[i + 1] = toUpperChar(str[i + 1]);
        }
    }

    // Capitalize last character
    str[len - 1] = toUpperChar(str[len - 1]);
}

int main() {
    char str[100];

    // Read a line of text including spaces until newline
    printf("Enter a string: ");
    scanf(" %99[^\n]", str);

    // Modify string using parameterized void function
    convertFirstCLastC(str);

    // Display the modified string
    printf("Modified string: %s\n", str);

    return 0;
}
# Output:
<img width="410" height="112" alt="image" src="https://github.com/user-attachments/assets/3b70fe97-1fc0-43a9-8ad8-c074316eccd3" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

