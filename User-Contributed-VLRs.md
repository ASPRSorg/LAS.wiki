=========== DRAFT====================

This page is under construction

VLR Key List: https://www.asprs.org/misc/las-key-list.html

# Registry for User-Contributed Variable Length Records (VLRs)

words

## COPC

Placeholder text for Howard

## BayesMap 

BayesMap owns several software packages that write custom LAS VLRs. VLRs are divided by application.

### StripAlign

| User ID     | Record ID  | Length | VLR Description                   | Long Description                                      |
|-------------|------------|--------|-----------------------------------|-------------------------------------------------------|
| BayesMap    | 4001       | 32     | PROCESSING                        | A string of characters summarizing the geometric correction applied to the data (see manual for more). |
| BayesMap    | 3002       | 32     | PREVIOUS GENERATING SOFTWARE      | StripAlign replaces the generating software string, but it saves a copy of the original one. |