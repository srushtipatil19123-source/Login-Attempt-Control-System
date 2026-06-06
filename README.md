Login Attempt Control System

Overview

The Login Attempt Control System is a Python-based security project that restricts repeated incorrect login attempts. The program allows users to enter a password and tracks failed attempts. If the maximum number of allowed attempts is exceeded, access is temporarily locked to prevent unauthorized entry.

Features

* User password authentication
* Limits the number of incorrect login attempts
* Displays remaining attempts after each failure
* Temporarily locks access after reaching the maximum attempt limit
* Simple and easy-to-understand implementation

Technologies Used

* Python 3
* Time Module

How It Works

1. The user enters a password.
2. The system checks whether the password is correct.
3. If the password is incorrect, the remaining attempts are displayed.
4. After a predefined number of failed attempts, the system locks access for a few seconds.
5. The user can try again after the lock period ends.

Usage

1. Save the Python code as login_attempt_control.py.
2. Open a terminal or command prompt.
3. Navigate to the project directory.
4. Run the program:
