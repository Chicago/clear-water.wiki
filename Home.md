# Project Workflow

A [kanban](https://www.atlassian.com/agile/kanban/) board is located at [Waffle.io](https://waffle.io/Chicago/e-coli-beach-predictions). The project contains the following high-level tasks:
- [x] Combine the [raw data files](../data/ChicagoParkDistrict/raw/Standard%2018%20hr%20Testing) of the lab tests for 2008 and beyond.
- [ ] Create a variable indicating lab results above the acceptable threshold.
- [ ] Clean-up advisories from [DrekBeach](../data/DrekBeach) and remove advisories not caused by high predicted values of _E. coli_.
- [ ] Merge (cleaned) advisories from above with lab results to determine if the advisory was correct.
- [ ] Determine the baseline performance of the current model.
- [ ] Create alternative models
- [ ] Use test-train framework to compare performance of the new model.

## Replication

Split raw data from Excel workbooks into individual CSVs
```bash
python e-coli-beach-predictions/data/ChicagoParkDistrict/raw/Standard 18 hr Testing/split_sheets.py
```

Stack the sheets into a single Excel workbook for a given year:
```bash
csvstack 2006\ *.csv > 2006.csv
csvstack 2007\ *.csv > 2007.csv
csvstack 2008\ *.csv > 2008.csv
csvstack 2009\ *.csv > 2009.csv
csvstack 2010\ *.csv > 2010.csv
csvstack 2011\ *.csv > 2011.csv
csvstack 2012\ *.csv > 2012.csv
csvstack 2013\ *.csv > 2013.csv
csvstack 2014\ *.csv > 2014.csv
csvstack 2015\ *.csv > 2015.csv
```
Then, combine the annual files into a single file:
```bash
csvstack 2006.csv 2007.csv 2008.csv 2009.csv 2010.csv 2011.csv 2012.csv 2013.csv 2014.csv 2015.csv > beach_lab_readings.csv
```


