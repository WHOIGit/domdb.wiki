# Overview

The command-line interface (CLI) provides an interactive means of loading data and metadata into the database, managing data and metadata, running queries, and exporting query results to files.

# Quickstart

The CLI requires Python 2.7, which is installed by default in most Linux distributions, such as Ubuntu.

Here's how to download and run it:

````
git clone https://github.com/joefutrelle/domdb.git
cd domdb
python db_demo.py
````

When you start for the first time, the CLI will create a file to hold the database. The filename will end with the extension ".db". You can delete this file if you want to discard your database and start from scratch. Otherwise it will be used to hold the contents of the database so that you can run the CLI again and you won't have to re-load your data.

# Commands

## add

Add an experiment to the database. Three parameters must be provided:

1. The (short) name you want to give the experiment. No spaces are allowed. Do not use quotation marks or other punctuation.
1. The pathname of a CSV file containing metabolite data for an experiment
1. The pathname of a CSV file containing experiment metadata

For example:

````
(Cmd) add tps4 data/Tps4_pos_2014.05.23.csv metadata/Tps4_metadata.csv
loading experiment tps4 from:
data file data/Tps4_pos_2014.05.23.csv
metadata file metadata/Tps4_metadata.csv
loading tps4 metadata from metadata/Tps4_metadata.csv
17 total samples loaded
loading tps4 metabolite data from data/Tps4_pos_2014.05.23.csv
loaded 1000 metabolites so far
loaded 2000 metabolites so far
loaded 3000 metabolites so far
loaded 4000 metabolites so far
loaded 5000 metabolites so far
loaded 6000 metabolites so far
loaded 6047 total metabolites
12700 metabolites in database
````

## list

List all experiments in the database. Shows the number of metabolites in each experiment. For example:

````
(Cmd) list
deepdom	3577
ventdom	3076
tps4	6047
````

## remove

Remove an experiment from the database

One parameter is required; the short name that you gave the experiment when you added it.


## search

Search for all metabolites matching a given m/z and retention time

## all

Search for matches from all metabolites from a given experiment

## exit

Exit the CLI.