# 🛒 ShoppersStack — Manual Testing Project

![Testing](https://img.shields.io/badge/Testing-Manual-blue) ![Status](https://img.shields.io/badge/Status-Completed-green) ![Bugs](https://img.shields.io/badge/Bugs%20Found-20-red) ![TCs](https://img.shields.io/badge/Test%20Cases-50-orange)

A complete manual testing project for the **ShoppersStack** retail management SaaS application.  
Testing was performed using **Fireflink** as the test management tool.

---

## 📁 Project Structure

```
shoppersstack-manual-testing/
│
├── test-plan/
│   └── TEST_PLAN.md            # Test Plan document
│
├── test-cases/
│   └── Test_Cases.xlsx         # 50 Test Cases with severity & priority
│
├── bug-reports/
│   └── Bug_Report.xlsx         # 20 Bug Reports with full details
│
└── rtm/
    └── RTM.xlsx                # Requirement Traceability Matrix
```

---

## 📊 Test Summary

| Metric | Count |
|--------|-------|
| Total Test Cases | 50 |
| Passed | 50 |
| Failed | 0 |
| **Total Bugs Found** | **20** |
| Critical | 2 |
| High | 9 |
| Medium | 7 |
| Low | 2 |

---

## 🧪 Modules Tested

| Module | Test Cases | Bugs Found |
|--------|-----------|------------|
| Admin Signup — First Name | TC_011 to TC_017 | — |
| Admin Signup — Last Name | TC_018 to TC_022 | — |
| Admin Signup — Gender | TC_023 to TC_025 | — |
| Admin Signup — Phone Number | TC_026 to TC_032 | — |
| Admin Signup — Email | TC_033 to TC_038 | — |
| Admin Signup — Password | TC_039 to TC_044 | BUG_014, BUG_015 ⚠️ |
| Admin Signup — Confirm Password | TC_045 to TC_047 | — |
| Location (Country/State/City) | TC_048 to TC_050 | BUG_020 ⚠️ |
| UI / Page Load | TC_001 to TC_010 | — |
| Navigation Popups | — | BUG_001 to BUG_005 ❌ |
| Social Links | — | BUG_006 to BUG_008 ❌ |
| Policy Links | — | BUG_009 to BUG_013 ❌ |
| Payment Module | — | BUG_017 to BUG_019 ❌ |
| Pincode / Address | — | BUG_016 ❌ |

---

## 🐛 Top Bugs

| Bug ID | Title | Severity |
|--------|-------|----------|
| BUG_014 | Password field shows error even for valid password | 🔴 Critical |
| BUG_015 | Password field not accepting valid password | 🔴 Critical |
| BUG_016 | Pincode field not accepting digit input | 🟠 High |
| BUG_020 | Changing country not resetting State & City | 🟠 High |
| BUG_002 to BUG_005 | Navigation popups broken for all sections | 🟠 High |

---

## 🛠️ Tools & Techniques

- **Test Management:** Fireflink
- **Testing Type:** Manual Functional Testing
- **Techniques:** Equivalence Partitioning, Boundary Value Analysis, Error Guessing
- **Requirement Doc:** Available on ShoppersStack website

---

## 👤 Tester

**Sk Aftab Amin**  
QA Engineer | Manual Testing  
📧 skaftabamin09@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/skaftabamin) | [GitHub](https://github.com/skaftab2003)
