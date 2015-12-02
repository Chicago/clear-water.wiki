This document contains brief notes on the progress of this project. Helps communicate completed tasks, dependencies, and new items that were discussed during ChiHackNight meetings.

## November 17, 2015

Introduced new participants to the repo and data set.

Cleaned-up issues in the Issue Tracker.

:+1: Major accomplishment: created a Python and shell script that converts the multiple [Excel workbooks](../tree/master/data/ChicagoParkDistrict/raw/Standard 18 hr Testing/) (and the multiple sheets within them) to CSVs.

## December 1, 2015

Discovered that data files differ by year:

* 2002, 2003, and 2004 data files _only_ contain the measurements from a single reading.
* The 2005, 2006, and 2007 files contain additional fields:
  * A "Laboratory ID"
  * A "Units" field
  * A sample collection time
* Beginning in 2008 and onward, additional fields were added:
  * Two readings were added
  * An "Escherichia coli" field was added, which is the geometric mean of the two readings fields

Data quality issues: The _E. coli_ measures are maxed-out at 2420 and is often denoted as ">2420" that causes errors on data input.

:+1: Major accomplishment: Determined that data from 2008 and onward should be included in the model--removing earlier data.

:heavy_check_mark: Next steps:
* [Create a script which cleans-up non-numeric data](../../issues/17)
* [Create a binary variable for lab results above threshold](../../issues/18)