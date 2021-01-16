# TASK

Create the web application for income and expense where it has features:
1. Login / Forgot password but no registration.
2. Multiple role with different functionality
3. Multiple account, multiple account means that able to add accounts with different currency.
4. Multiple currency, multiple currency are related with an account also it is containing with the jurnal of it.
5. Reporting accordingly to Calendar for each of the dates income and/or expense
6. Each of the notification for goal and budget are sending to an email using SMTP (Gmail)
7. Each of different current in account can be convert to another account, use the manual convert for exchange.
8. Income and expense has category and/or sub-category, for instance:

Income 
- Primary
  - Salary
  - Bonus

Expense
- FnB
  - Meals
  - Snack

Each of the income and expense for category and sub-category are being dynamic in which can create/edit/delete those thing.


9. Every day will receive notification for Daily Summary contain with income and expense or just in table:

| Income | Expense |
|--------|-----------|
| Rp 100,000 | Rp 500,000 |
| USD 5,000 | USD 24,000 |
|JPY 24,000|JPY 324,000|

Put every currency available in the app with different row.



Criteria:
1. Develop using Laravel and MySQL
2. Use the laravel component such as Eloquent, Migration, Artisan, Queue, and etc would be a plus point.
3. Wrote the unit testing using artisan test would be a plus point
4. Create the report in-depth but just in sum for each of category and sub-category on expense and income.