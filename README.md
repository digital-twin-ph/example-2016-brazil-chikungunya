# Chikungunya in Brazil: in which week did each case begin?

A Fieldwork worked example, for teaching. It uses 18,795 chikungunya notifications from SINAN, Brazil's notifiable
disease information system, as SINAN exported them: one row per notification, most from Pernambuco and Amazonas,
2015 to 2020. Each row has the date the symptoms began and SINAN's own epidemiological week for that date. The example
counts the cases by week of onset and checks each week against SINAN's.

| File | What it holds |
| --- | --- |
| `data/chikungunya.csv` | The notifications as published, unchanged: 18,795 rows, 121 columns |
| `source/attributes.csv` | The dataset's list of its columns, as published |
| `fieldwork-project.json.gz` | The Fieldwork project, one workflow: *In which week did each case begin, by SINAN's own count?* |
| `manual.json` | The steps that build the project from an empty canvas, as the Manual tab shows them |
| `NOTICE.txt`, `provenance.json` | Where the data come from, their terms, and what was done |

**Terms.** The data are CC BY 4.0, as the dataset is published. `LICENSE` (CC0) covers this repository's own files
(the manual and the documentation), not the data.

**The dates.** The date of onset (`DT_SIN_PRI`) is written two ways in the same column:

| Written | Rows |
| --- | --- |
| year-month-day, 2016-02-09 | 16,447 |
| day/month/year, 09/02/2016 | 2,348 |

The dataset's `attributes.csv` gives the form as dd/mm/yyyy. Of the day/month/year dates, 975 have a day of 12 or
less, so read month first they would give a wrong date rather than none.

**The workflow.** Tabular data reads the notifications. Describe columns… says the date of onset is written
day/month/year; a date already written year-month-day is read as it is. Cases by period counts the cases by week of
onset, in weeks starting Sunday, as SINAN counts them. Query tables then sets each week beside SINAN's own count for
it, from `SEM_PRI`:

| Comparison | Weeks |
| --- | --- |
| The same number of cases | 290 |

Every one of SINAN's 290 weeks of onset, from 1983 week 11 to 2020 week 29, has the same number of cases in
Fieldwork's count, and Fieldwork has no week with cases that SINAN does not have. Python's `datetime`, reading the
dates the same way, agrees.

**Without the declaration.** With Describe columns left as it is, only the year-month-day dates are read. Week 7 of
2016 then holds 817 cases, not 849. Computed in Python for the whole file, 46 weeks would agree, 237 would differ and 7
would be missing.

**Limits.**
- The file is not a national count: 16,441 notifications are from Pernambuco and 2,297 from Amazonas.
- One onset is dated 14 March 1983 and was notified in 2018. SINAN gives it 1983's week 11, and the example keeps it,
  so the weekly table runs from 1983 to 2020.
- Weeks starting Saturday, and the date of notification (`DT_NOTIFIC`, written the same two ways), are not used here.
- Tabular data takes at most 250,000 values. The workflow keeps one value column, the age as SINAN codes it, so the
  file fits.

Source:
- Tabosa T. Arbovirus clinical data, Brazil, 2013–2020. Mendeley Data, version 4, 7 February 2022.
  doi:10.17632/2d3kr8zynf.4. CC BY 4.0. From SINAN.
