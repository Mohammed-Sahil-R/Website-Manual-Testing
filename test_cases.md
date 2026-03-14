# Website Manual Testing Project

## Project Overview
This project demonstrates manual testing of common website modules such as login forms, navigation menus, and input validation.

## Scope
- Login page
- Registration form
- Navigation links
- Contact form

## Test Case Format
- Test Case ID
- Module
- Test Scenario
- Test Steps
- Expected Result
- Actual Result
- Status

## Sample Test Cases

### TC_001 - Valid Login
- **Module:** Login
- **Scenario:** Verify login with valid credentials
- **Steps:**
  1. Open login page
  2. Enter valid email and password
  3. Click login
- **Expected Result:** User should be redirected to dashboard
- **Actual Result:** User redirected to dashboard
- **Status:** Pass

### TC_002 - Invalid Password
- **Module:** Login
- **Scenario:** Verify login with incorrect password
- **Steps:**
  1. Open login page
  2. Enter valid email and invalid password
  3. Click login
- **Expected Result:** Error message should be displayed
- **Actual Result:** Error message displayed
- **Status:** Pass

### TC_003 - Empty Required Fields
- **Module:** Registration
- **Scenario:** Verify validation for blank mandatory fields
- **Steps:**
  1. Open registration page
  2. Leave all mandatory fields blank
  3. Click submit
- **Expected Result:** Validation messages should appear
- **Actual Result:** Validation messages appear
- **Status:** Pass

### TC_004 - Broken Navigation Link Check
- **Module:** Navigation
- **Scenario:** Verify menu links redirect correctly
- **Steps:**
  1. Click each navigation menu item
  2. Observe redirected page
- **Expected Result:** Each link should open the correct page
- **Actual Result:** One link redirected to wrong page
- **Status:** Fail
- **Defect ID:** BUG_001

## Sample Defect Report
### BUG_001 - Incorrect Navigation Redirect
- **Module:** Navigation
- **Description:** Clicking the "Services" menu redirects to the "About" page.
- **Severity:** Medium
- **Priority:** Medium
- **Steps to Reproduce:**
  1. Open homepage
  2. Click "Services"
- **Expected Result:** Should open Services page
- **Actual Result:** Opens About page
- **Status:** Open

## Learning Outcome
This project demonstrates test case design, execution, bug reporting, and validation of functional workflows.
