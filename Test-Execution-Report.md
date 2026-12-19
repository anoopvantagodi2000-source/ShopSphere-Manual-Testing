# Test Execution Report — Tool Box

## Overview
- **Project / Client:** Tool Box
- **Reference Document:** FRS
- **Created By:** Anoop
- **Creation Date:** 17/12/2026
- **Last Modified:** 19/12/2026
- **Source Spreadsheet:** [Test Scenarios](https://docs.google.com/spreadsheets/d/16qX2QUx0E8Lon8InJr3gcPpEMMwKtgMshfJEFu-LPRc/edit?gid=0#gid=0)


## 1. Summary by Module

| Module | Visible Test Cases | Pass | Fail | Blocked |
| :--- | :---: | :---: | :---: | :---: | 
| **Registration** | 14 | 11 | 3| 0 
| **Login** | 5 | 5 | 0 | 0 
| **Product** | 9 | 9 | 0 | 0 | 0 |
| **Shopping Cart** | 13  | 12 | 2 | 0 
| **Checkout & Payment** | 6 | 6 | 0 | 0 
| **Total** | **47** | **42** | **5** | **0** |



---
## 2. Failed
| Test Case ID | Module | Description | Status | Actual Result |
| :--- | :--- | :--- | :---: | :--- |
| **TC_01_02** | Registration | First and last name fields with spaces only | **Fail** | System accepted without validation error |
| **TC_01_03** | Registration | First and last name fields with special characters only | **Fail** | System accepted without validation error |
| **TC_01_08** | Registration| email with invalid domain | **Fail** | system should not accept and show validation error |
| **TC_09_13** | Shoping Cart| adding the same product cumulatively beyond available stock or quantity limit | **Fail** | No error shown; cart items reflect cumulative count|
| **TC_09_14** | Shoping Cart| Product added to cart not indicated on individual product page | **Fail** | No indication of the product or the quantity on individual page|

---



## 3. Open Bugs (`bug report` tab)

| Bug ID | Module | Related TC | Summary | Severity | Priority | Status |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **BUG_001** | Registration | TC_01_02 | First/last name fields accept whitespace-only values | Medium | High | Open |
| **BUG_002** | Registration | TC_01_03 | First/last name fields accept special characters only | Medium | High | Open |
| **BUG_003** | Registration | TC_01_08 | Email address field accepts invalid email format (`"anoo@.com"`) | High | High | Open |
| **BUG_004** | Shopping Cart | TC_09-13 | Cart allows cumulative quantity to exceed stock (104 vs. 99) | High | High | Open |
| **BUG_005** | Shopping Cart | TC_09_14 |  | High | High | Open |



---

## 4. Quick Observations & Next Steps

- **Overall Status:** **Not ready for sign-off** while 2 High-severity bugs (`BUG_003`, `BUG_004`) and 2 Medium-severity/High-priority registration bugs (`BUG_001`, `BUG_002`,`BUG_005`) remain open.