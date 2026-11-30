# Campus Canteen Billing & Budget Assistant

## Project Description

A menu-driven console application written in C as part of Task 1 of my C Programming Internship at CodeOrbit Tech. The program allows students to order food from a canteen menu, calculate their total bill and check whether their order is within their budget.

## Features

- Food menu with item prices and quantity selection
- Automatic bill calculation for multiple items
- Budget tracking and over-budget warnings
- Item-wise receipt with the total amount and remaining balance
- Order cancellation and basic input validation

## Technologies Used

- C programming language
- Visual Studio Code (VS Code)
- GCC compiler
- Git and GitHub for version control and project hosting

## Programming Concepts Used

Arrays, strings, functions, loops, conditional statements and input validation using `fgets()` and `sscanf()`.

## Setup Instructions

1. Install GCC and make sure it is available in your terminal. VS Code is optional.
2. Clone the repository or download it using **Code > Download ZIP** on GitHub and extract it.

   ```bash
   git clone https://github.com/justkaif-glitch/CodeOrbit_CampusCanteen.git
   cd CodeOrbit_CampusCanteen
   ```

3. Open a terminal in the project folder and compile the program:

   ```bash
   gcc canteen.c -o canteen.exe
   ```

4. Run the program in Windows PowerShell:

   ```powershell
   .\canteen.exe
   ```

   On Linux or macOS, use `gcc canteen.c -o canteen` and then `./canteen`.

5. Enter your budget, select items and quantities, and choose Checkout to view the final bill.

## GitHub Repository

[CodeOrbit_CampusCanteen](https://github.com/justkaif-glitch/CodeOrbit_CampusCanteen)

## Internship Details

- Organization: CodeOrbit Tech
- Internship: C Programming
- Task 1: Basic Console Application
