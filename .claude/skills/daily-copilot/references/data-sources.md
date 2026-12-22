# Data source rules

Read before querying the task list or content calendar. Each rule here comes from a wrong answer that happened in real use.

## Pull the full table, never a limit

- Always fetch every row of the task list and the content calendar. Never add a row limit "to save time".
- Why: a content calendar with more than 15 rows was once queried with a limit of 15. A post that was ready to go fell outside the limit, and the plan said nothing was due.

## Check which fields can be queried

- Some tools can't filter or sort on every field. In Notion, for example, a date property may not be queryable as a column in a database query.
- If a field fails in a query, select the other fields, then open each page to read the missing one. Don't drop the field and carry on.

## Use the exact stored values

- A checkbox or select can be stored as a literal string, not a true/false. In Notion queries a checkbox may come back as `__YES__` / `__NO__`.
- Write the exact values for each "done" field in `copilot-setup.md` so every run filters the same way.

## Report every edit

- After any change to a page or row, report: which item, which field, the old value, the new value.
- Never create or delete a page the user didn't ask for. Ask first.

## When a source can't be reached

- Say so in the first line of the reply, then plan from what the user tells you. Never fill the task list from memory.

## Calendar

- Create events in the calendar and time zone named in setup, with a popup reminder at the event time.
- If the user lives in another calendar app, remind them the event only shows there when that account is synced on their phone.
