
# Manual Testing – SauceDemo

## 1. Project Overview

**Application:** SauceDemo  
**Testing Type:** Manual Testing  
**Project Type:** E-commerce Web Application

## 2. Testing Scope

The purpose of this project is to verify the main functionalities of the application, including:

- User Login
- Product Listing
- Shopping Cart
- Checkout Process
- Product Sorting

## 3. Test Cases

| ID | Test Scenario | Expected Result | Actual Result| Status |
|---|---|---|---|---|
| TC-001 | Login with valid credentials | User should log in successfully |User was redirected to the Products page successfully| Pass |
| TC-002 | Login with invalid password | Error message should appear | The application displayed: "Epic sadface: Username and password do not match any user in this service"|Pass |
| TC-003 | Login with empty fields | Validation message should appear | The application displayed: "Epic sadface: Username is required"|Pass |
| TC-004 | Add a product to cart | Product should be added to cart |The product was added successfully, the cart icon displayed 1, and the button changed to Remove|Pass |
| TC-005 | Remove a product from cart | Product should be removed |The product was removed successfully, the cart badge disappeared, and the button changed back to Add to cart| Pass |
| TC-006 | Open shopping cart | Selected products should be displayed | Sauce Labs Backpack was displayed in the cart with quantity 1 and its price|Pass |
| TC-007 | Continue checkout with empty fields | Required field validation should appear | The application displayed: "Error: First Name is required"|Pass |
| TC-008 | Sort products by price | Products should be sorted correctly | Not Run |

## 4. Test Environment

- Browser: Google Chrome
- Testing Type: Manual
- Environment: SauceDemo Demo Website

## 5. Test Execution
Test execution results will be documented after running each test case.

Test execution results will be documented after running each test case.
