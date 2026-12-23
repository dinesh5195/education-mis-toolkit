# Education MIS Toolkit

Plan school outreach across a seven-day window and compare admissions with targets. Runs locally in a modern browser with no installation, login or external dependencies.

## Try it

1. Choose **Code → Download ZIP**, extract it and open **index.html**.
2. Pick a start date and filter the 18 fictional schools by district and executive.
3. Check the backlog before printing. Use **Print report** to save a PDF through your browser.
4. Expand **Replace sample data** to paste your own JSON array and click **Load records**. Reload restores demo data. Keep confidential data out of public issues and commits.

```json
[{"school":"Demo Academy","district":"East","owner":"Robin","prior":9,"target":12,"actual":6,"due":"2026-12-23"}]
```

Use one unique district and school pair per row. Enter nonnegative whole numbers for prior admissions, target and current admissions. Use YYYY-MM-DD for due dates. Use distinct owner labels for different people.

## Calculation rules

- The dashboard includes all filtered schools. Achievement divides summed actual admissions by summed targets. A zero target total shows a dash.
- Grade A starts at 10 prior admissions, B at 5 and C covers 0–4. These illustrative cutoffs can be changed in grade() and the accompanying page legend.
- The queue includes overdue records and visits due through day seven. Earliest due date wins, with higher prior admissions breaking ties. Each executive gets up to three visits per day from Monday through Saturday. Visits never precede their due date. Unplaced visits remain in backlog.
- Filtering recalculates capacity for the visible subset. Use All districts for a combined schedule. Holidays and travel times are not modeled.

## Contribute

Run `node test.js` with Node.js 18+ from the extracted folder. Include a synthetic example and expected result in bug reports. For scheduling changes, add a regression test and check the printed report.

MIT licensed. See LICENSE.
