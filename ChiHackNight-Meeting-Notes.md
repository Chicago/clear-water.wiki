This document contains brief notes on the progress of this project. Helps communicate completed tasks, dependencies, and new items that were discussed during ChiHackNight meetings.

## November 17, 2015

Introduced new participants to the repo and data set.

Cleaned-up issues in the Issue Tracker.

:+1: Major accomplishment: created a Python and shell script that converts the multiple [Excel workbooks](../tree/master/data/ChicagoParkDistrict/raw/Standard 18 hr Testing/) (and the multiple sheets within them) to CSVs.

## December 1, 2015

Discovered that data files differ by year:

* 2002, 2003, and 2004 data files _only_ contain the measurements from a single reading.
* The 2005 file contain additional fields:
  * A "Laboratory ID"
  * A "Units" field
  * A sample collection time
* Beginning in 2006 and onward, additional fields were added:
  * Two readings were added
  * An "Escherichia coli" field was added, which is the geometric mean of the two readings fields

Data quality issues: The _E. coli_ measures are maxed-out at 2420 and is often denoted as ">2420" that causes errors on data input.

:+1: Major accomplishment: Determined that data from 2008 and onward should be included in the model--removing earlier data.

:heavy_check_mark: Next steps:
* [Create a script which cleans-up non-numeric data](../../issues/17)
* [Create a binary variable for lab results above threshold](../../issues/18)

## December 8, 2015

Discovered that there is a high level of disagreement between reading 1 and reading 2. For instance, an initial reading may be zero ppm, but the second reading may be elevated levels (e.g., over 300 ppm). This [raises a question on how Parks district deals with large differences between the readings](https://github.com/Chicago/e-coli-beach-predictions/issues/20).

Data is _both_ right- and left-sensored. Many readings are left sensored near zero ppm. Meanwhile, the data is also moderately right-sensored at ~2419 ppm. Any analytical model will need to accomplish both.

The Python script is going to be deprecated as it has some issues. The raw data is rather messy, which the Python script is not handling. Will be moving to the ```stack_sheets.R``` script

The data has several more points of inconsistency:

  * Sometimes both readings are blank, but the lab tests show the geometric mean.
  * Occasionally, neither beach reading is provided, but a geometric mean is also provided.
  * The maximum values are somewhat inconsistent, ranging between 2419.6 to slightly above 2420.
  * There is a value that is around 6,000 ppm.

:+1: Major accomplishment: A better understanding of how the data is censored. Namely, there is a substantial left-senor.

:heavy_check_mark: Next steps:

  * [Ask questions on how Parks deals with large differences between Reading 1 and Reading 2](https://github.com/Chicago/e-coli-beach-predictions/issues/21).
  * [Ask Parks on how a geometric mean can be provided when no readings are displayed](https://github.com/Chicago/e-coli-beach-predictions/issues/21).
  * [Normalize the name of beaches](https://github.com/Chicago/e-coli-beach-predictions/issues/22).
  * [Remove significant outlier](https://github.com/Chicago/e-coli-beach-predictions/issues/24).