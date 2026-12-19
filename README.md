# Manual Testing Assignment -- ShopSphere

## Project Overview

This repository contains the manual testing documentation for
**ShopSphere**, an e-commerce application tested using the Practice
Software Testing website.

**Application under test:** <https://practicesoftwaretesting.com>

The objective of this assignment is to evaluate the application's core
e-commerce workflows, identify defects, execute test cases, and document
the results in a structured and traceable manner.

## Scope of Testing

Testing is focused on the following modules:

1.  **Registration** -- Validate registration with valid and invalid
    user details, mandatory fields, password rules, and email
    uniqueness.
2.  **Login** -- Verify login with valid and invalid credentials and
    validate required fields.
3.  **Product Search and Listing** -- Verify product listing, search
    behaviour, filtering, product information, and prices.
4.  **Shopping Cart** -- Verify adding and removing products, quantity
    updates, stock limits, cart count, and total calculations.
5.  **Coupon Application** -- Verify coupon acceptance and rejection,
    minimum purchase conditions, and discount calculations where the
    functionality is available.
6.  **Checkout and Payment** -- Verify checkout validation, successful
    order placement, payment failure handling, and prevention of
    duplicate orders.

## Business Rules

The following business rules are used as the basis for testing:

-   Email addresses must be unique.
-   Passwords must contain at least 8 characters.
-   Product quantity must not exceed the available stock.
-   Cart quantity must not be zero or negative.
-   Only one coupon can be applied per order.
-   Coupon minimum purchase conditions must be satisfied.
-   The final order amount must reflect the correct discount.
-   Failed payments must not create successful orders.
-   Repeated payment submissions must not create duplicate orders or
    charges.


## Test Scenarios

The following scenarios define the high-level conditions to be
validated. Detailed test steps, test data, expected results, and
execution results are maintained in the Excel test-case files.

  -------------------------------------------------------------------------------
       Test Scenario ID                Reference          Test Scenario
                                                          Description
  --------------------------- --------------------------- -----------------------
             TS_01                        FRS             Validate registration
                                                          functionality.

             TS_02                        FRS             Validate login
                                                          functionality.

             TS_03                        FRS             Verify the product
                                                          listing page loads
                                                          properly with product
                                                          image, name, price, and
                                                          availability status.

             TS_04                        FRS             Verify searching
                                                          products with valid,
                                                          partial,
                                                          invalid/non-existent,
                                                          and blank keywords.

             TS_05                        FRS             Verify filtering
                                                          functionality in
                                                          products.

             TS_06                        FRS             Verify adding single
                                                          and multiple valid
                                                          products to the cart
                                                          updates cart items and
                                                          cart count accurately.

             TS_07                        FRS             Verify removing a
                                                          single or multiple
                                                          products from the cart
                                                          updates the cart list,
                                                          badge count, totals,
                                                          and displays the
                                                          empty-cart state when
                                                          the last item is
                                                          removed.

             TS_08                        FRS             Verify increasing and
                                                          decreasing product
                                                          quantity inside the
                                                          cart updates line-item
                                                          subtotals and overall
                                                          totals accurately.

             TS_09                        FRS             Verify quantity
                                                          boundary and
                                                          stock-limit validation,
                                                          including attempts to
                                                          add more than available
                                                          stock or set quantity
                                                          to zero or a negative
                                                          value.

             TS_10                        FRS             Verify placing an order
                                                          successfully with valid
                                                          shipping/billing
                                                          details, payment
                                                          method, and order
                                                          confirmation.

             TS_11                        FRS             Verify placing an order
                                                          successfully with valid
                                                          shipping/billing
                                                          details, payment
                                                          method, and order
                                                          confirmation.

             TS_12                        FRS             Verify checkout
                                                          validation blocks
                                                          submission when
                                                          required address or
                                                          contact details are
                                                          missing or invalid.

             TS_13                        FRS             Verify repeated or
                                                          rapid submission does
                                                          not create duplicate
                                                          orders or duplicate
                                                          charges.
  -------------------------------------------------------------------------------


## Repository Structure

``` text
.
├── Bug-Report.xlsx
├── README.md
├── Screenshots/
│   ├── b_001.png
│   ├── b_002.png
│   ├── b_003.png
│   └── b_004.png
**Scenario review note:** TS_10 and TS_11 currently have identical
descriptions. Review TS_11 and update it if it was intended to cover a
different requirement, such as coupon application or payment
failure/retry.
├── Test-Cases/
│   ├── Checkout & Payments.xlsx
│   ├── Login.xlsx
│   ├── Product.xlsx
│   ├── Registration.xlsx
│   └── Shoping Cart.xlsx
├── Test-Execution-Report.md
└── Test-Scenarios.xlsx
```

## Test Documentation

  ---------------------------------------------------------------------------
  Document                                Description
  --------------------------------------- -----------------------------------
  `Test-Scenarios.xlsx`                   Contains the high-level test
                                          scenarios for the application.

  `Test-Cases/Registration.xlsx`          Contains detailed registration test
                                          cases.

  `Test-Cases/Login.xlsx`                 Contains detailed login test cases.

  `Test-Cases/Product.xlsx`               Contains product listing, search,
                                          and filtering test cases.

  `Test-Cases/Shoping Cart.xlsx`          Contains shopping cart and quantity
                                          validation test cases.

  `Test-Cases/Checkout & Payments.xlsx`   Contains checkout and payment test
                                          cases.

  `Bug-Report.xlsx`                       Records defects identified during
                                          testing, including their details
                                          and status.

  `Screenshots/`                          Stores screenshots captured as
                                          evidence for reported defects.

  `Test-Execution-Report.md`              Summarises test execution results,
                                          including pass, fail, and blocked
                                          cases.
  ---------------------------------------------------------------------------

## Testing Approach

1.  Review the application and identify the relevant workflows.
2.  Prepare high-level test scenarios for each in-scope module.
3.  Derive detailed test cases from the scenarios and business rules.
4.  Execute the test cases manually using the defined test data.
5.  Compare actual results with expected results and record the
    execution status.
6.  Log defects with clear reproduction steps, expected and actual
    results, and supporting screenshots.
7.  Prepare the test execution report with a summary of the results.

## Defect Reporting

Each defect should be documented with enough information for another
team member to reproduce and investigate it. Include, where applicable:

-   Bug ID and concise title
-   Module and related test case ID
-   Environment or browser details
-   Preconditions
-   Steps to reproduce
-   Expected result
-   Actual result
-   Severity and priority
-   Status
-   Screenshot or other supporting evidence

## Test Execution Status

Use the following statuses when recording test execution:

-   **Pass** -- Actual result matches the expected result.
-   **Fail** -- Actual result differs from the expected result.
-   **Blocked** -- Testing cannot proceed because of an environment
    issue, dependency, or other blocker.
-   **Not Run** -- The test case has not yet been executed.

## Tools and Environment

-   **Application:** Practice Software Testing
-   **Testing type:** Manual functional testing
-   **Documentation:** Microsoft Excel (`.xlsx`) and Markdown (`.md`)
-   **Evidence:** Screenshots (`.png`)

## Disclaimer

This repository contains documentation prepared as part of a manual
testing assignment. Defects and execution results should reflect
observations made during actual testing of the application.