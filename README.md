# Software Quality Engineering — Lab Submissions

- **Course Name:** Software Quality Engineering (SEN 305)
- **Student Name:** Ali Asghar
- **Registration Number:** CSC-23F-113
- **Semester and Section:** 7th Semester — Section CS7B
- **Lab Instructor:** Hassan Raza ([GitHub Profile](https://github.com/Hassan-Raza0))

## Repository Description

This repository contains the complete semester lab work for **Software Quality Engineering**, organized into individual lab directories (`Lab-01` through `Lab-07`). Each lab separates task deliverables and source scripts under `Tasks/` from execution logs, reports, and screenshots under `Output/`.

## Completed Labs

| Lab | Topic | Tasks | Description |
|---|---|---|---|
| **Lab-01** | Orientation to Testing Lab, STLC & Manual Test Case Design | Manual Lab Report (PDF) | Environment verification on SauceDemo, exploratory testing, login test scenarios, formal test cases with Pass % calculation, and Shopping Cart challenge (`REQ-CART-01`). |
| **Lab-02** | Defect Life Cycle & Professional Bug Reporting | Manual Lab Report (PDF) | Exploratory bug hunting with `problem_user` and `performance_glitch_user`, Severity vs Priority classification, formal bug reports, triage & life-cycle simulation, and Checkout challenge (`REQ-CHECKOUT-01`). |
| **Lab-03** | Interacting with Form Elements (Selenium) | `Task-01` – `Task-04` | Automated registration form input (`send_keys`, `clear`), checkbox toggling (`is_selected`), radio button group behavior, and HTML `<select>` dropdowns (`Select`). |
| **Lab-04** | Handling Alerts & Pop-ups (Selenium) | `Task-01` – `Task-03` | Handling JavaScript `alert`, `confirm` (dismiss/Cancel), and `prompt` (`send_keys` + accept) dialogs using `WebDriverWait` and `driver.switch_to.alert`. |
| **Lab-05** | Waiting Mechanisms (Basic) | `Task-01` – `Task-03` | Applying global `implicitly_wait`, condition-based `WebDriverWait` + `expected_conditions`, and timing implicit vs explicit waits on dynamic web elements. |
| **Lab-06** | Taking Screenshots (Selenium) | `Task-01` – `Task-03` | Capturing full viewport screenshots (`save_screenshot`, Base64, PNG bytes), element-only screenshots, and automated timestamped failure screenshots in `unittest`. |
| **Lab-07** | Form Validation using Selenium | `Task-01` – `Task-04` | Validating required field CSS styling & browser `validationMessage`, email format checks, alphabetical phone rejection, and password confirmation matching. |

## Repository Structure

```text
Software-Quality-Engineering-Labs/
├── README.md
├── .gitignore
├── Lab-01/
│   └── LAB01_CSC-23F-113_Ali_Asghar.pdf
├── Lab-02/
│   └── LAB02_CSC-23F-113_Ali_Asghar.pdf
├── Lab-03/
│   ├── Tasks/
│   │   ├── Task-01/ ... Task-04/
│   └── Output/
│       ├── results/
│       └── screenshots/
├── Lab-04/
│   ├── Tasks/
│   │   ├── Task-01/ ... Task-03/
│   └── Output/
│       ├── results/
│       └── screenshots/
├── Lab-05/
│   ├── Tasks/
│   │   ├── Task-01/ ... Task-03/
│   └── Output/
│       ├── results/
│       └── screenshots/
├── Lab-06/
│   ├── Tasks/
│   │   ├── Task-01/ ... Task-03/
│   └── Output/
│       ├── results/
│       └── screenshots/
└── Lab-07/
    ├── Tasks/
    │   ├── Task-01/ ... Task-04/
    └── Output/
        ├── results/
        └── screenshots/
```

## Setup & Running Automation Labs (Labs 03–07)

1. Install Python 3.10+ and Google Chrome.
2. Install Selenium:
   ```bash
   pip install selenium
   ```
3. Run any task script from the repository root, for example:
   ```bash
   python Lab-03/Tasks/Task-01/task01_registration_form.py
   ```
   > **Note:** `Lab-06/Tasks/Task-03/task03_failure_screenshot.py` includes an intentional assertion failure (`test_wikipedia_wrong_title_fails`) to demonstrate automated failure screenshot capture.
