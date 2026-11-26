# ShopSphere – Test Execution Report

## 1. Project Information

| Field | Details |
|---|---|
| Project Name | ShopSphere – Manual-Testing |
| Application | 	Practice Software Testing – Toolshop |
| Testing Type | Manual Testing |
| Test Environment | Firefox Browser – Ubuntu |
| Application URL | https://practicesoftwaretesting.com |
| Report Status | Completed |

## 2. Testing Objective

The main objective of this testing is to check whether the important features of the ShopSphere application are working correctly.I tested the main user activities, checked different inputs and recorded the issues found during testing.

## 3. Testing Scope

The following five modules were covered during testing:

1. **Login and Registration**
   - Registration with valid and invalid details.
   - Login with valid and invalid credentials.
   - Password validation and duplicate email checking.

2. **Product Search**
   - Search for existing and non-existing products.
   - Search using uppercase, lowercase and special characters.
   - Check product details and prices.

3. **Shopping Cart**
   - Add and remove products.
   - Increase and decrease product quantities.
   - Check zero, negative, decimal and above-stock quantities.
   - Verify cart calculations.

4. **Coupon Application**
   - Apply valid and invalid coupons.
   - Check minimum purchase requirements.
   - Verify coupon restrictions and discount calculations.

5. **Checkout and Payment**
   - Place an order with valid details.
   - Check mandatory address fields.
   - Test payment failure and retry.
   - Check payment validation.

## 4. Test Environment

| Component | Configuration |
|---|---|
| Application | ShopSphere / Practice Software Testing |
| Testing Type | Manual Testing |
| Browser | Firefox |
| Operating System | Ubuntu |
| Device | Desktop |
| Test Data | Valid and invalid user details, product details and payment data |

## 5. Test Execution Summary

A total of 28 test cases were executed or attempted during this testing cycle.

| Execution Status | Number of Test Cases |
|---|---:|
| Total Test Cases | 28 |
| Passed | 15 |
| Failed | 9 |
| Blocked | 4 |
| Not Executed | 0 |

**Pass Percentage:**

(15 / 24) × 100 = **62.50%**

**Fail Percentage:**

(9 / 24) × 100 = **37.50%**

**Blocked Percentage:**

(4 / 28) × 100 = **14.29%**

Note: Pass and fail percentages are calculated using the 24 test cases that were executed. Blocked cases are not included in that calculation.

## 6. Module-wise Test Execution Summary

| Module | Total Test Cases | Passed | Failed | Blocked |
|---|---:|---:|---:|---:|
| Login and Registration | 6 | 4 | 2 | 0 |
| Product Search | 6 | 5 | 1 | 0 |
| Shopping Cart | 6 | 3 | 3 | 0 |
| Coupon Application | 4 | 0 | 0 | 4 |
| Checkout and Payment | 6 | 3 | 3 | 0 |
| **Total** | **28** | **15** | **9** | **4** |

## 7. Failed Test Cases

During testing, the following 9 test cases failed.

| Test Case ID | Module | Defect Description | Status |
|---|---|---|---|
| TC_REG_003 | Registration | First Name field accepts numeric values. | Fail |
| TC_REG_004 | Registration | Password shorter than 8 characters is accepted according to the displayed minimum length of 6. | Fail |
| TC_SEARCH_006 | Product Search | Search does not return results for a two-character product name. | Fail |
| TC_CART_003 | Shopping Cart | Cart adds one item when quantity is set to zero or a negative value. | Fail |
| TC_CART_005 | Shopping Cart | Cart does not allow more than one Thor Hammer to be added. | Fail |
| TC_CART_006 | Shopping Cart | Cart price changes when a decimal quantity is entered. | Fail |
| TC-CHECKOUT_004 | Checkout and Payment | Checkout continues when the Country field is empty. | Fail |
| TC-CHECKOUT_005 | Checkout and Payment | Bank Transfer accepts an invalid account name and reports payment success. | Fail |
| TC-CHECKOUT_006 | Checkout and Payment | Credit Card payment error banner appears without an error message. | Fail |

## 8. Blocked Test Cases

The following test cases could not be completed during this testing cycle.

| Test Case ID | Module | Reason | Status |
|---|---|---|---|
| TC_COUPON_001 | Coupon Application | Valid coupon test could not be completed. | Blocked |
| TC_COUPON_002 | Coupon Application | Invalid and expired coupon testing could not be completed. | Blocked |
| TC_COUPON_003 | Coupon Application | Minimum purchase coupon testing could not be completed. | Blocked |
| TC_COUPON_004 | Coupon Application | Multiple coupon and discount calculation testing could not be completed. | Blocked |

## 9. Defect Summary

A total of 9 bugs were recorded during testing.

### Severity-wise Defect Summary

| Severity | Number of Defects |
|---|---:|
| Critical | 1 |
| High | 1 |
| Medium | 5 |
| Low | 2 |
| **Total** | **9** |

### Priority-wise Defect Summary

| Priority | Number of Defects |
|---|---:|
| P0 | 0 |
| P1 | 7 |
| P2 | 2 |
| P3 | 0 |
| **Total** | **9** |

The defects were recorded in the Bug Reports sheet with their reproduction steps, expected results, actual results, severity and priority.

## 10. Testing Conclusion

During this testing cycle, I covered five main modules of the ShopSphere application and prepared 28 test cases based on 15 test scenarios.

Out of 28 test cases, 15 passed, 9 failed and 4 were blocked. I found issues mainly in registration validation, product search, shopping cart and checkout and payment.

A total of 9 bugs were recorded for further review. The failed test cases need to be checked again after the issues are fixed. The coupon-related test cases also need to be completed.

Overall, the testing helped us understand how the application behaves with different inputs and identify areas that need improvement.
