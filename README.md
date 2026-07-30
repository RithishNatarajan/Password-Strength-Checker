INTERNID : CITS4274
# Password Strength & Reuse Checker

## Overview

Password Strength & Reuse Checker is a Python-based security utility that validates the strength of a user's password and checks whether it appears to be reused across several popular online services.

The project performs two types of validation:

- **Password Strength Validation**
  - Minimum length
  - Uppercase letter check
  - Lowercase letter check
  - Numeric digit check
  - Password should not match the username or email

- **Password Reuse Detection**
  - Twitter
  - Facebook
  - GitHub
  - Reddit
  - Hacker News

> **Note:** The reuse detection works by attempting to log in to the supported websites using the provided credentials. Many modern websites use CAPTCHA, rate limiting, multi-factor authentication, or updated login mechanisms, so this implementation may no longer function correctly.

---

# Features

- Checks password length
- Ensures password contains:
  - Uppercase letter
  - Lowercase letter
  - Number
- Prevents password from matching username/email
- Attempts to detect password reuse across multiple platforms
- Uses HTTP sessions for maintaining cookies
- Parses authentication tokens where required

---

# Technologies Used

- Python 3
- Requests
- BeautifulSoup4
- urllib.parse

---

# Project Structure

```
project/
│
├── password_checker.py
├── README.md
└── requirements.txt
```

---

# Installation

Clone the repository

```bash
git clone https://github.com/yourusername/password-checker.git
```

Move into the project

```bash
cd password-checker
```

Install dependencies

```bash
pip install requests beautifulsoup4
```

or

```bash
pip install -r requirements.txt
```

---

# Usage

Import the function

```python
from password_checker import check_pass
```

Example

```python
errors = check_pass(
    pw="Password123",
    email="user@example.com",
    username="myusername"
)

if errors:
    for error in errors:
        print(error)
else:
    print("Password is valid.")
```

---

# Example Output

Weak password

```
Your password must be at least 8 characters long
Your password must contain at least one uppercase letter, one lowercase letter, and one number
```

Password reuse

```
Your password must not be the same as your GitHub password
```

Strong password

```
Password is valid.
```

---

# Functions

## `_get()`

Sends HTTP GET requests with a custom browser User-Agent.

---

## `_post()`

Sends HTTP POST requests with a custom browser User-Agent.

---

## `_check_twitter()`

Attempts to authenticate against Twitter and determines whether the supplied credentials are valid.

---

## `_check_github()`

Retrieves the GitHub authentication token and attempts login.

---

## `_check_fb()`

Attempts Facebook authentication.

---

## `_check_reddit()`

Attempts Reddit authentication.

---

## `_check_hn()`

Attempts Hacker News authentication.

---

## `check_pass()`

Main function that performs:

- Password strength validation
- Username/email comparison
- Password reuse detection
- Returns a list of validation errors

---

# Dependencies

- requests
- beautifulsoup4

Install with

```bash
pip install requests beautifulsoup4
```

---

# Limitations

- Login endpoints frequently change.
- CAPTCHA protection may prevent automated requests.
- Multi-Factor Authentication (MFA) is not supported.
- Some services may block automated login attempts.
- Password reuse detection may not work reliably due to website security updates.

---

# Security Notice

This project is intended **only for educational and research purposes**.

Do **not** use it against accounts you do not own or have explicit permission to test. Many websites prohibit automated login attempts in their Terms of Service, and repeated requests may trigger rate limits, account lockouts, or other protections.

---

# Future Improvements

- Integration with the Have I Been Pwned password API (k-Anonymity model)
- Password entropy calculation
- Password dictionary attack detection
- Common password blacklist
- Password history checking
- Password scoring system
- Unit tests
- Logging support

---

# License

This project is licensed under the MIT License.

