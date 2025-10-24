# Data

[https://www.ontario.ca/page/public-sector-salary-disclosure](https://www.ontario.ca/page/public-sector-salary-disclosure)

## Raw Data

Fields:

- Sector
- First Name
- Last Name
- Salary paid
- Taxable benefits
- Employer
- Job title
- Calendar year

## Data Stored in Database

Probably the same as the raw data, but possibly with hashed name instead of real names, and possible omitting Taxable benefits, since I'm not sure if we're going to use that.

## Data Inputted to Model

To train the model we'll have to extract all the data for one person together into a sequence, this may be easier if we store hashed names, but I don't know much about databases, so I'm not sure.

We'll also have to convert the text fields (Sector, Job title, Employer) to vectors. This could possibly be part of the model, or a data preprocessing step. We could possibly store them as vectors even, but I'm not sure that it's a good idea.

## Missing Data

The main source of missing data I see is someone being on the list one year, but not on the next, then on again the third year. Not sure the best way to deal with this, we may have to only consider contiguous sequences, or maybe we can pad with a special missing value or something.
