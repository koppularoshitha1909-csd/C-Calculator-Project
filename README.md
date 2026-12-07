# C-Calculator-Project
A simple calculator application developed using C programming.


#include <stdio.h>

int main()
{
    int a, b;
    char op;

    printf("Enter first number: ");
    scanf("%d", &a);

    printf("Enter operator (+, -, *, /): ");
    scanf(" %c", &op);

    printf("Enter second number: ");
    scanf("%d", &b);

    switch(op)
    {
        case '+':
            printf("Result = %d", a + b);
            break;

        case '-':
            printf("Result = %d", a - b);
            break;

        case '*':
            printf("Result = %d", a * b);
            break;

        case '/':
            if(b != 0)
                printf("Result = %.2f", (float)a / b);
            else
                printf("Division by zero is not allowed");
            break;

        default:
            printf("Invalid operator");
    }

    return 0;
}

Simple Calculator Using C

About the Project

This is my first programming project developed using the C programming language.

Objective

To perform basic mathematical operations using a simple calculator.

Features

- Addition
- Subtraction
- Multiplication
- Division
- Division by zero validation

Technologies Used

- C Programming
- Visual Studio Code (or another C compiler)

Concepts Used

- Variables
- Input and Output
- Switch Statement
- If-Else
- Arithmetic Operators

Author

B.Tech 1st Year – Computer Science and Data Science Student