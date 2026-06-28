# Test Plan — ShoppersStack Application
**Version:** 1.0  
**Prepared By:** Sk Aftab Amin  
**Date:** June 2025  
**Tool Used:** Fireflink  

---

## 1. Introduction

ShoppersStack is a retail management SaaS application. This test plan covers manual functional testing of the **Admin Signup Module** and related UI components including navigation, social links, policy links, and payment modules.

**Application URL:** https://shoppersstack.com/admin-signup

---

## 2. Scope

### In Scope
- Admin Signup Form (all fields)
- Navigation Popups (Men, Women, Kids, Electronic, Beauty)
- Footer — Social Links (Facebook, Twitter, YouTube)
- Footer — Policy Links (Return Policy, Terms of Use, Security, Sitemap, EPR)
- Payment Module (Debit Card, Credit Card, Net Banking)
- Location dropdowns (Country → State → City)

### Out of Scope
- Merchant Signup
- Product Management
- Voucher/Coupon Module
- Performance & Load Testing

---

## 3. Objectives

- Verify all mandatory fields function as per requirements
- Validate positive and negative scenarios for each input field
- Identify and report functional defects
- Ensure navigation and links redirect correctly

---

## 4. Test Approach

| Attribute | Details |
|---|---|
| Testing Type | Manual Functional Testing |
| Techniques | Equivalence Partitioning, Boundary Value Analysis, Error Guessing |
| Test Design | Positive + Negative Scenarios |
| Test Management | Fireflink |

---

## 5. Test Environment

| Attribute | Details |
|---|---|
| Browser | Google Chrome (Latest), Mozilla Firefox |
| OS | Windows 10 / 11 |
| Device | Desktop + Mobile (Responsive) |
| Network | Standard broadband |

---

## 6. Entry Criteria

- [x] Requirement Document reviewed and available
- [x] Application is accessible and stable
- [x] Test cases are prepared

---

## 7. Exit Criteria

- [x] All test cases executed
- [x] All Critical & High defects logged
- [x] Test Summary prepared

---

## 8. Deliverables

| Deliverable | File |
|---|---|
| Test Plan | `test-plan/TEST_PLAN.md` |
| Test Cases | `test-cases/Test_Cases.xlsx` |
| Bug Reports | `bug-reports/Bug_Report.xlsx` |
| RTM | `rtm/RTM.xlsx` |

---

## 9. Defect Severity & Priority Definition

| Severity | Definition |
|---|---|
| Critical | Application crash / core feature broken |
| High | Major feature not working, no workaround |
| Medium | Feature partially working, workaround exists |
| Low | Minor UI issue, cosmetic defect |

---

## 10. Risk & Mitigation

| Risk | Mitigation |
|---|---|
| Application instability | Test during stable hours |
| Requirement change | Re-validate before execution |
| Environment unavailability | Use backup browser/device |

---

## 11. Test Summary

| Metric | Count |
|---|---|
| Total Test Cases | 50 |
| Passed | 50 |
| Failed | 0 |
| Total Bugs Found | 20 |
| Critical | 2 |
| High | 9 |
| Medium | 7 |
| Low | 2 |
