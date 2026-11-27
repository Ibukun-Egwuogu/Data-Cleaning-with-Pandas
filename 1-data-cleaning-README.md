# Customer Call List Data Cleaning

A pandas data cleaning pipeline that takes a raw customer contact list and turns it into a usable call sheet. The project covers the full sequence from duplicate removal through to filtering the records down to the customers who can actually be contacted.

## Overview

Raw contact data rarely arrives in a usable state. This dataset carried duplicate records, stray characters inside names, phone numbers in several inconsistent formats, three pieces of information packed into a single address field, mixed spellings in the yes and no columns, and missing values appearing in more than one disguise.

The notebook works through each of those problems in order, then goes one step further than cleaning alone by filtering the table down to the records that can be acted on.

## The Dataset in Numbers

| Stage | Rows | Columns |
| --- | --- | --- |
| Raw file | 21 | 8 |
| After removing 1 duplicate and the unused column | 20 | 7 |
| After splitting the address into three fields | 20 | 10 |
| After removing 4 opt-outs | 16 | 10 |
| After removing 3 records with no reachable number | **13** | **10** |

38 cells across the raw table were empty or held text standing in for emptiness. The finished call list retains 61.9 per cent of the original records.

## Techniques Covered

**Duplicate handling.** Counting duplicates before removal so the result can be verified, then dropping them and reassigning the result.

**Column removal.** Dropping a column that carries no analytical value before it has to be moved through every later step.

**String stripping.** Clearing stray leading and trailing characters with the `strip` family, passing a character set rather than a literal string.

**Regular expressions.** Removing every non alphanumeric character from the phone numbers in a single pass with a negated character class.

**String slicing.** Reformatting bare digit strings into a consistent layout using half open slices joined by separators.

**Column splitting.** Breaking a single address field into street, state and zip code with a capped split returned as separate columns.

**Value standardisation.** Renaming a column to match the naming style of the rest, and collapsing mixed yes and no spellings to a single consistent form.

**Missing value handling.** Resolving real empty cells, placeholder text and values created by earlier steps into one consistent representation.

**Filtering and indexing.** Removing contacts who opted out, removing records with no reachable number, and resetting the index so the final table numbers cleanly from zero.

## Repository Structure

```
.
├── Data Cleaning with Pandas by Egwuogu Ibukun.ipynb   # the full cleaning pipeline, step by step
├── Data Cleaning with Pandas by Egwuogu Ibukun.docx    # the write up explaining each decision
├── Customer Call List.xlsx                             # the raw source data
└── README.md
```

The notebook reads an Excel source file and writes a cleaned Excel file on completion. Both paths are set near the top and at the bottom of the notebook, so point them at your own copy before running.

## Running the Notebook

```bash
pip install pandas openpyxl jupyter
jupyter notebook "Data Cleaning with Pandas by Egwuogu Ibukun.ipynb"
```

`openpyxl` is required because the source and output are both Excel files rather than CSV.

## Key Takeaways

Cleaning steps have a required order. The phone numbers had to be converted to strings before special characters could be stripped, and stripped before they could be reformatted. Any other sequence either fails outright or produces values that look right and are not.

Most pandas methods return a modified copy rather than changing the original table. Calling a method and seeing the correct output on screen is not the same as having saved it, and the result has to be assigned back for the change to persist.

The regular expression replacement does nothing at all unless the `regex` argument is set. There is no error, just an unchanged column, which makes it harder to spot than a crash.

Missing values are not a single problem. Here they appeared as genuine empty cells, as placeholder text, and as malformed values produced by the cleaning steps themselves, and each form needed its own handling.

Clean is not the same as useful. The cleaning steps produced an accurate table of 20 records, but it took three further decisions to get to the 13 that could actually drive a call list. More than a third of the cleaned data turned out to be unusable for the purpose it was cleaned for, and that only becomes visible once the purpose is stated.

## Author

Ibukun Egwuogu  
VEPH/50B/AI059  
Vephla University, Artificial Intelligence and Machine Learning, Cohort 50B
