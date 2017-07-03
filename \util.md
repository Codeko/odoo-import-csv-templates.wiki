# \util

The util folder contains utility scripts.

## split_csv.sh

Script to split a csv file into smaller parts.

### Usage ###

`$>./split_csv.sh FILE.csv [SPLIT_SIZE_IN_LINES] [HEADER_LINES]`

### Parameters ###

* `FILE.csv`: File to be splitted. Required.
* `SPLIT_SIZE_IN_LINES`: Number of lines in each file. Default 1000.
* `HEADER_LINES`: Size of the CSV header in lines. Default 1.

## Examples ##

`split_csv.sh product.templates.csv`

Splits the file product.templates.csv in chuncks of 1000 lines plus one header line.


`split_csv.sh product.templates.csv 2500`

Splits the file product.templates.csv in chuncks of 2500 lines plus one header line.

`split_csv.sh product.templates.csv 2500 2`

Splits the file product.templates.csv in chuncks of 2500 lines plus two header line.