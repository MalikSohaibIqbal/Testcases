# Test Cases - Login & Signup System

## Overview

This document tracks the execution and status of test cases designed for a standard Login and Signup System. It encompasses functional testing for authentication and account creation, input validation, and basic user interface (UI) alignment checks.

## Test Case Execution Record

| Test ID | Test Description | Preconditions | Test Steps | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC_01** | Check login with correct email and password | User already has an account | Open login page, enter correct email and password, click login | User should login successfully and open dashboard | User logged in successfully | Pass |
| **TC_02** | Check login with incorrect password | User account exists | Open login page, enter correct email, enter wrong password, click login | System should show error message | User logged in with wrong password | Fail |
| **TC_03** | Check login with unregistered email | User not registered | Open login page, enter unregistered email, enter password, click login | System should show 'user not found' error | Error message displayed | Pass |
| **TC_04** | Check signup with valid details | User is on signup page | Enter name, email, password, click signup | Account should be created successfully | Account created successfully | Pass |
| **TC_05** | Check signup with empty fields | Signup page is open | Leave all fields empty and click signup | System should show validation messages | Account created without input | Fail |
| **TC_06** | Check password length validation | Signup page is open | Enter short password and click signup | System should show password length error | No error shown | Fail |
| **TC_07** | Check email format validation | Signup page is open | Enter invalid email, fill other fields, click signup | System should show invalid email error | Invalid email accepted | Fail |
| **TC_08** | Check logout functionality | User is logged in | Click logout button | User should be logged out and redirected to login page | Logout successful | Pass |
| **TC_09** | Check login button alignment (UI) | Login page is open | Observe login button position | Button should be properly centered | Button slightly misaligned | Fail |
| **TC_10** | Check error message visibility | Invalid login attempt | Enter wrong credentials and click login | Error message should be clearly visible | Message is unclear | Fail |