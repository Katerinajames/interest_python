# compound_interest.py

A Python program that calculates compound interest over 10 years.

## How it works

The user enters the principal amount. The program then calculates the amount on deposit at the end of each year, using a fixed interest rate of 5%.

The formula used is:
amount = principal * (1 + rate) ^ year


Where:
- `principal` = Initial amount entered by the user
- `rate` = Annual interest rate (0.05 = 5%)
- `year` = Year number (1 to 10)
- `amount` = Total amount on deposit

## Features

- Asks the user for the principal amount
- Uses a `for` loop to calculate 10 years
- Uses `pow()` for the compound interest calculation
- Prints the results in a formatted table with 2 decimal places

## How to run

```bash
python compound_interest.py
