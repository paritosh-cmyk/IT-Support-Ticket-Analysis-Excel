# Excel Formulas and Techniques

The original project documentation records the following Excel techniques.

## 1. Retrieve an agent name from Agent ID

```excel
=XLOOKUP(D2,'IT Agents'!$A$2:$A$51,'IT Agents'!$B$2:$B$51,,0)
```

Looks up the ticket's Agent ID and returns the matching agent name. In the public-safe workbook, the returned name is an anonymized label.

## 2. Extract an email provider/domain label

```excel
=TEXTBEFORE(TEXTAFTER('IT Agents'!C2,"@"),".")
```

This extracts the text between `@` and the first `.`. The original agent email column is deliberately excluded from the public-safe GitHub workbook.

## 3. Clean extra spaces

```excel
=TRIM(A2)
```

Removes leading, trailing, and repeated spaces from text values.

## 4. Create age bands from an existing Age field

```excel
=IF([@Age]<=36,"Early Career",IF([@Age]<=42,"Mid Career",IF([@Age]<=48,"Experience","Senior")))
```

The original project used these bands:
- Early Career: 36 or younger
- Mid Career: 37–42
- Experience: 43–48
- Senior: over 48

The public-safe workbook excludes dates of birth and does not include an Age field.

## 5. Average resolution time

```excel
=AVERAGE('Tickets'[Resolution Time (Days)])
```

## 6. Average satisfaction

```excel
=AVERAGE('Tickets'[Satisfaction Rate])
```

## 7. Ticket count

```excel
=COUNTA('Tickets'[ID Ticket])
```

## Pivot Table suggestions

Create Pivot Tables for:
- Ticket count by Request Category.
- Ticket count by Issue Type.
- Ticket count by Severity and Priority.
- Ticket count by Agent ID.
- Ticket count by Year and Month.
- Average Resolution Time by Request Category.
- Average Resolution Time by Severity and Priority.
- Average Satisfaction Rate by Agent ID, Request Category, and time period.

*Formula references may need adjustment depending on whether the workbook data is formatted as an Excel Table and on the exact worksheet/table names used in your working copy.*
