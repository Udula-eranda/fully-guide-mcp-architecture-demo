# SauceDemo Test Cases

## Overview
This document contains detailed test cases for the critical workflows of the SauceDemo e-commerce application. Each test case includes prerequisites, steps, and expected results.

## Test Coverage Summary

### Authentication Flow Coverage (TC-001)
- User login with standard credentials
- Validation of successful authentication
- Verification of post-login UI elements

### Product Management Coverage (TC-002)
- Product listing functionality
- Sorting capabilities
- Product display order verification

### Shopping Cart Coverage (TC-003, TC-004)
- Product selection and addition to cart
- Cart update verification
- Cart contents validation
- Price display accuracy
- Quantity management

### Checkout Process Coverage (TC-005, TC-006)
- Customer information entry and validation
- Shipping details verification
- Payment information display
- Order summary verification
- Final order confirmation
- Price calculations (subtotal, tax, total)

### Navigation Coverage (TC-007)
- Menu accessibility
- Navigation between pages
- Menu item functionality
- Application state management

### Key Metrics Verified
- UI/UX consistency
- Data accuracy
- Form validations
- Page transitions
- Error handling
- Performance aspects

### Total Steps Covered: 31
- Authentication: 4 steps
- Product Browsing: 4 steps
- Cart Management: 8 steps
- Checkout Process: 11 steps
- Navigation: 4 steps

## Test Suite: Authentication
### TC-001: Standard User Login
**Type:** Authentication & Security  
**Priority:** High  
**Prerequisites:**
- Access to https://www.saucedemo.com
- Valid standard user credentials

**Steps:**
1. Navigate to https://www.saucedemo.com
2. Enter username "standard_user" in the Username field
3. Enter password "secret_sauce" in the Password field
4. Click the "Login" button

**Expected Results:**
- User is successfully logged in
- User is redirected to the inventory page
- Product list is displayed
- Shopping cart icon is visible
- Menu button is accessible

## Test Suite: Product Navigation
### TC-002: Product Sorting
**Type:** UI & Functional  
**Priority:** Medium  
**Prerequisites:**
- User is logged in
- User is on the inventory page

**Steps:**
1. Locate the sort dropdown menu in the top right corner
2. Click the dropdown menu
3. Select "Price (low to high)" option
4. Observe the product listing

**Expected Results:**
- Products are reordered based on price
- Lowest priced item appears first
- Highest priced item appears last
- Sorting persists when navigating through pages

## Test Suite: Shopping Cart
### TC-003: Add Items to Cart
**Type:** Functional & Integration  
**Priority:** High  
**Prerequisites:**
- User is logged in
- User is on the inventory page

**Steps:**
1. Locate "Sauce Labs Onesie"
2. Click "Add to cart" button for Sauce Labs Onesie
3. Locate "Sauce Labs Bike Light"
4. Click "Add to cart" button for Sauce Labs Bike Light
5. Observe the shopping cart icon

**Expected Results:**
- "Add to cart" button changes to "Remove" for selected items
- Shopping cart icon shows updated item count
- Items are successfully added to cart
- No error messages are displayed

### TC-004: View Shopping Cart
**Type:** UI & Data Verification  
**Priority:** High  
**Prerequisites:**
- User is logged in
- Items have been added to cart

**Steps:**
1. Click the shopping cart icon
2. Review items in cart
3. Verify item quantities
4. Verify item prices

**Expected Results:**
- Cart page displays all added items
- Correct quantities are shown
- Correct prices are displayed
- "Checkout" button is visible and enabled

## Test Suite: Checkout Process
### TC-005: Customer Information Entry
**Type:** Form Validation & Data Entry  
**Priority:** High  
**Prerequisites:**
- User is logged in
- Items are in shopping cart
- User is on checkout page

**Steps:**
1. Click "Checkout" button in cart
2. Enter "Test" in First Name field
3. Enter "User" in Last Name field
4. Enter "12345" in Postal Code field
5. Click "Continue" button

**Expected Results:**
- All fields accept input
- Form validates successfully
- User proceeds to checkout overview
- No error messages are displayed

### TC-006: Order Review and Completion
**Type:** Integration & Business Logic  
**Priority:** High  
**Prerequisites:**
- User has entered customer information
- User is on checkout overview page

**Steps:**
1. Review item list
2. Verify payment information
3. Verify shipping information
4. Check item total
5. Verify tax amount
6. Confirm final total
7. Click "Finish" button

**Expected Results:**
- All order details are correctly displayed
- Payment information shows "SauceCard #31337"
- Shipping method shows "Free Pony Express Delivery"
- Tax calculation is correct
- Final total matches sum of items and tax
- Order completion confirmation is displayed

## Test Suite: Navigation and Menu
### TC-007: Menu Functionality
**Type:** UI & Navigation  
**Priority:** Medium  
**Prerequisites:**
- User is logged in

**Steps:**
1. Click hamburger menu button
2. Verify menu items:
   - All Items
   - About
   - Logout
   - Reset App State
3. Click each menu item

**Expected Results:**
- Menu opens smoothly
- All menu items are visible
- Links are clickable
- Each option performs expected function
- Menu can be closed

## Additional Considerations

### Performance Testing:
- Page load times should be under 3 seconds
- Cart updates should be instantaneous
- Sorting should complete within 1 second

### Accessibility Testing:
- All form fields have associated labels
- Images have alt text
- Color contrast meets WCAG standards
- Keyboard navigation works as expected

### Cross-browser Testing:
Test all flows in:
- Chrome
- Firefox
- Safari
- Edge

### Mobile Testing:
Verify responsive design:
- Portrait and landscape orientations
- Various screen sizes
- Touch interactions
- Mobile-specific features

## Notes
- All test cases should be executed in a clean browser session
- Reset app state between test runs
- Document any deviations from expected results
- Take screenshots of any errors encountered