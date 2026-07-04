# Password Services

## Overview

**Password Services** is a Java console application that helps users create strong passwords and evaluate the security of existing ones. The application provides a simple menu-driven interface where users can generate random passwords, check password strength, or perform both operations at once.

This project was developed as part of a Java programming course to demonstrate fundamental programming concepts such as methods, arrays, loops, user input, random generation, and regular expressions.

---

## Features

* Generate random passwords with a user-specified length.
* Generate three different password suggestions at a time.
* Check the strength of an existing password.
* Generate passwords and automatically evaluate their strength.
* Display user-friendly feedback describing password security.
* Simple console-based interactive menu.
* Input validation for password length.

---

## Technologies Used

* Java
* Scanner Class
* Regular Expressions (Regex)
* Object-Oriented Programming (OOP)

---

## How the Program Works

When the application starts, the following menu is displayed:

```text
Welcome to our Password Services Project

1. Generate passwords
2. Check the strength of your password
3. Generate passwords and check their strength
0. Exit
```

The user selects an option, and the program performs the requested operation until the user chooses to exit.

---

## Password Generation

The generated passwords consist of a random combination of:

* Uppercase letters (A–Z)
* Lowercase letters (a–z)
* Numbers (0–9)
* Special characters (e.g., !, @, #, $, %, &, *, ?, etc.)

The program generates **three unique password suggestions** for every request.

---

## Password Strength Evaluation

Each password is evaluated according to the following criteria:

| Criterion                       | Score |
| ------------------------------- | ----: |
| Contains numbers                |    +1 |
| Contains lowercase letters      |    +1 |
| Contains uppercase letters      |    +1 |
| Contains special characters     |    +1 |
| Length is at least 8 characters |    +1 |

**Maximum Score:** 5

### Strength Levels

| Score | Password Strength |
| ----: | ----------------- |
|     5 | Very Strong       |
|     4 | Good              |
|     3 | Medium            |
|   1–2 | Weak              |
|     0 | Very Weak         |

---

## Example

```text
Enter the password length:
12

Here are a few options:

A8#kLm9@Qr2P
T!6pXd4$Mn7W
Y2@Gh8*Lp5Qa
```

---

## Learning Objectives

This project demonstrates the use of:

* Methods
* Method Overloading
* Arrays
* Loops
* Switch Statements
* Conditional Statements
* User Input with Scanner
* Random Password Generation
* Regular Expressions (Regex)

---

## Future Improvements

* Allow users to choose the number of passwords to generate.
* Let users customize password requirements.
* Save generated passwords to a text file.
* Add password history.
* Develop a graphical user interface (GUI) using JavaFX.

---

## License

This project is intended for educational purposes only.
