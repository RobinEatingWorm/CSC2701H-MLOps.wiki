# User Interface

## Minimum Viable Product

The most basic interface we could provide would be a table with a column for each field the model requires as input, and a row for each year of salary data. Then we have a button to add a row to the table, and every time the user presses that button the new row gets populated with data from the previous row (updating year and years of experience if necessary) but with the salary field populated with the predicted salary outputted from the model. The new row should be editable after that so the user can enter the true salary for that year if they want. We could also have an add row button that doesn't run the model, but just copies the previous year's salary, if we want. That way the user can enter multiple years of data before running the model if the model is slow to run.

Depending on how we [embed text fields](https://github.com/RobinEatingWorm/CSC2701H-MLOps/wiki/Model#embedding-string-fields), we might want some of the fields to be drop down menus if we treat them as categorical data. This will make it obvious to the user that only certain string are allowed.