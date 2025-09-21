# Simple ATM Program (Java)

This project is a simple Java console application that simulates an ATM (Automated Teller Machine). It demonstrates the use of loops, conditionals, and methods to manage user authentication and basic banking operations.

## Features

- **PIN Authentication**  
  - Predefined PIN: `1234`  
  - User has 3 attempts to enter the correct PIN.  
  - After 3 failed attempts, the account locks and the program ends.

- **Main Menu**  
  - **Deposit** – Add money to the account (amount must be positive).  
  - **Withdraw** – Remove money from the account (only if sufficient funds).  
  - **Check Balance** – Displays current account balance.  
  - **Exit** – End the program.

- **Input Validation**  
  - No negative or zero deposits/withdrawals allowed.  
  - Invalid menu options return to the menu automatically.

## How It Works

1. **Start the Program** – The program asks for a PIN.  
2. **Login** – Enter the correct PIN within 3 attempts to access the menu.  
3. **Perform Transactions** – Choose Deposit, Withdraw, or Check Balance.  
4. **Exit** – Select Exit to leave the program safely.

## Example Run

