# Manual QA Testing Portfolio

**Sanjeev Parajuli**

Two manual QA projects covering e-commerce functionality and mobile UI verification. The reports show how I document test results, capture evidence, and give developers steps to reproduce and retest findings.

## Madhusala e-commerce storefront

Tested guest browsing, search, signup, login and password recovery, the customer dashboard, cart, and checkout. The report includes test cases with expected and actual results, a defect register with severity and reproduction steps, screenshot evidence, and a mobile Lighthouse audit.

| Cases tracked | Executed | Passed | Failed | Blocked | Functional defects |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 40 | 39 | 34 | 5 | 1 | 4 |

The 30 December 2026 workbook snapshot recorded an **87.2% pass rate** across executed cases. The report flags five cases marked Pass that still have pre-run wording in the Actual Result column.

[Read the Madhusala QA Test Report](./madhusala/Madhusala_QA_Test_Report.pdf)

## MakeLocalTrip mobile UI

Compared the development site against Figma across 13 side-by-side screenshot pairs covering public pages and traveller onboarding. Findings included missing navigation, horizontal overflow, and inconsistent button labels. Each comparison includes a suggested retest. Local Friend coverage ended at profile entry because the Dashboard and Incoming Requests required approved credentials.

[Read the MakeLocalTrip Mobile UI Report](./makelocaltrip/MakeLocalTrip_Mobile_UI_Report.pdf)

## Tools

Google Sheets for test tracking, Google Docs for defect reporting, Figma for design comparisons, and Google PageSpeed Insights for the Lighthouse audit.
