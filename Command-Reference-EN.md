# Command Reference — English (`--lang en`)

## Core Intents

| Intent | Keywords / Synonyms | Example |
|--------|---------------------|---------|
| **Source** | `from`, `open`, `read`, `load` | `from "employees.xlsx"` |
| **Filter** | `filter`, `where`, `keep where` | `where status = "inactive"` |
| **Date / Year** | `year`, `from ... to ...`, `between ... and ...` | `year join_date 2018 to 2024` |
| **Split** | `split ... by ...`, `into folder ...` | `split "sales.csv" by city into folder out_cities/` |
| **Deduplicate** | `remove duplicates`, `deduplicate` | `remove duplicates by national_id` |
| **Clean** | `clean trim`, `clean normalize date`, `clean normalize number` | `clean normalize date join_date` |
| **Sort** | `sort`, `asc`, `desc` | `sort by name asc, salary desc` |
| **Columns** | `keep columns`, `drop columns`, `rename` | `keep columns name, national_id, city` |
| **Merge (Folder)** | `merge folder ... into one` | `merge folder "branches/" into one` |
| **Join (2 Tables)** | `left join ... with ... on ...`, `inner join` | `left join "orders.csv" with "customers.csv" on customer_id` |
| **Summarize** | `summarize sum/avg/count/min/max ... by ...` | `summarize sum sales, count id by city` |
| **Save** | `save to`, `export to`, `write to` | `save to "clean.xlsx"` |

## Operators
- Comparisons: `=`, `!=`, `>`, `<`, `>=`, `<=`
- Strings: `contains`, `starts with`, `ends with`
- Nulls & ranges: `is empty`, `is not empty`, `in [...]`, `between x and y`
- Logic: `and`, `or`, `not`, `(...)`
