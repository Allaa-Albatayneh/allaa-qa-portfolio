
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

# Test Cases and Results

| ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-001 | Valid Login | Successful login | User accessed Products page | PASS |
| TC-002 | Invalid Password | Username and password do not match any user in this service | Invalid credentials error displayed | PASS |
| TC-003 | Empty Login Fields | Validation appears | Username is required message displayed | PASS |
| TC-004 | Add Product to Cart | Product added | Cart badge displayed 1 | PASS |
| TC-005 | Remove Product | The product was successfully added to the cart. The cart badge displayed 1, and the "Add to cart" button changed to "Remove". | Cart badge disappeared | PASS |
| TC-006 | View Shopping Cart | Product displayed | Product appeared with quantity 1 | PASS |
| TC-007 | Empty Checkout Fields | Validation appears | First Name is required error displayed | PASS |
| TC-008 | Sort Products by Price | Ascending price order | Products sorted from low to high | PASS |

## 4. Test Environment

- Browser: Google Chrome
- Testing Type: Manual
- Environment: SauceDemo Demo Website

## 5. Test Execution Summary

- Total Test Cases: 8
- Executed: 8
- Passed: 8
- Failed: 0
- Blocked: 0
- Pass Rate: 100%

## 6. Conclusion
All eight executed test cases passed successfully.
The tested functionalities behaved as expected during
the testing session.
All eight executed test cases passed successfully.

The main application functionalities, including login,
shopping cart operations, checkout validation,
and product sorting, behaved as expected
during this testing session.
