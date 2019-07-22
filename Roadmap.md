# Project Roadmap

### :black_square_button: Version [ 1.4 ]
Estimated Release Date: 2019-08-18

#### REPORTS!

---

### :black_square_button: Version [ 1.3 ]
Estimated Release Date: 2019-08-18

#### User settings/preferences.

---

### :black_square_button: Version [ 1.2 ]
Estimated Release Date: 2019-08-18

#### Bank Integrations for 3 Turkish banks. Enpara, Garanti and Akbank.

---

### :black_square_button: Version [ 1.1 ]
Estimated Release Date: 2019-08-18

#### Transactions overhaul. Split transaction into multiple categories.

---

### :black_square_button: Version [ 1.0 ]
Estimated Release Date: 2019-08-25

#### Category and Account overhaul

---

### :ballot_box_with_check: Version [ 0.4 ]
Release Date: 2019-07-21

- New template
  - Remaining pages to finish using the new template -> Budget Management pages
- Quick add transaction (transaction drafts)
- Display Budgeted/Spent/Remaining amounts on BudgetPlan page
- Display spent and remaining budget amounts after selecting a category on Transaction/Add page
- [bugfix]
  - Newly registered user cannot browse Budget Plan page
  - Transaction/Edit page doesn't care about the income/expense flag. Page is always loaded as if the transaction is an "Expense".
  - Amount field is empty on Transaction/Edit load
  - Fixed code coverage reports using Coveralls: https://coveralls.io/github/chakian/expense-tracker-web-ui.

---

### :ballot_box_with_check: Version [ 0.3 ]
Release Date: 2019-07-07

- New template
  - Transaction related pages
  - Category management pages
  - Budget management pages
  - Account management pages
- Localization
  - I have just started. There's only Turkish language available for now.
- Transaction/Account/Category deletion is done after a confirmation modal is shown. There's no Delete Confirmation middle pages around the site any more.
- [bugfix] Datepicker
- [bugfix] Bundle minimizing

---

### :ballot_box_with_check: Version [ 0.2 ]
Release Date: 2019-07-03

* New template to give the app a friendlier look.
  * Layouts are redesigned for the new template
  * Add Transaction page design
* Report page is added to display budgeted & spent amounts for categories.
* Added Next & Previous Month navigation buttons on the Transaction List page.

---

### :ballot_box_with_check: Version [ 0.1 ]  
Release Date: 2019-06-09

* Basic authentication and authorization
* Create/List/Edit/Delete budgets
* Define a budget as default
* Create/List/Edit/Delete accounts related to budgets
* Create/List/Edit/Delete categories related to budgets
* Set budget amounts for categories for each month