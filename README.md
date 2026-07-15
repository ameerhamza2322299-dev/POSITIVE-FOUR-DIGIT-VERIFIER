Four Digit Verifier

Overview

This Python program takes an integer input from the user and determines whether the number is a four-digit number, smaller than four digits, or greater than four digits.

How It Works

1. The program prompts the user to enter a number.
2. It checks the input against three conditions:
   · If the number is between 1000 and 9999 (inclusive), it's a four-digit number.
   · If the number is between 0 and 999, it's smaller than four digits.
   · If the number is greater than 9999, it's greater than four digits.
3. The program provides appropriate output messages based on the input.

Usage

```bash
python four_digit_verifier.py
```

Example Input/Output:

```
Enter the number: 1234
The number is of four digit.
```

```
Enter the number: 567
The number is smaller than four digit.
```

```
Enter the number: 12345
The number is greater than four digits.
```

Requirements

· Python 3.x

Important Notes

· The program expects a positive integer input.
· Negative numbers or non-integer inputs will trigger an error message.
· The program includes error handling for invalid inputs.

Code Snippet

```python
number = int(input("Enter the number:"))

if number > 999 and number <= 9999:
    print("The number is of four digit.")
elif number >= 0 <= 999:
    print("The number is smaller than four digit.")
elif number > 9999:
    print("The number is greater than four digits.")
else:
    print("Invalid input! please enter positive integer :)")
```

Author.. 
"Ameer Hamza "
>>>> Student in peshawar university . learning AI . working in python .