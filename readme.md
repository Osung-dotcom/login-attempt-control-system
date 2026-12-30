# Login Attempt Control System

Protects accounts from brute-force attacks by locking after 3 failed logins.

## Features
- 3 failed attempts = 5 minute lockout
- Passwords stored as salted hash (PBKDF2-HMAC-SHA256), never plain text
- Same message for wrong username or wrong password (no user enumeration)
- Every attempt logged to login_attempts.log
- Counter resets after successful login

## Use
python login_system.py register victor MyPass123
python login_system.py login victor MyPass123
python login_system.py login victor wrongpass

## Files
- login_system.py - main program
- users.json - created automatically, stores hashed passwords
- login_attempts.log - created automatically, audit log
