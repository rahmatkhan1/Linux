sh Script: Compare Two Numbers

This is a simple bash script that compares two numbers entered by the user and prints which one is greater.

---

## 📌 Features

- Takes input from user (two numbers)
- Compares the numbers
- Prints the greater number
- Beginner-friendly bash script

---

## 📜 Script Content

```bash
#!/bin/bash

echo "This is my first program to check greater of 2 numbers"

echo "Enter first number:"
read a

echo "Enter second number:"
read b

if [ $a -gt $b ]
then
  echo "$a is greater"
else
  echo "$b is greater"
fi

