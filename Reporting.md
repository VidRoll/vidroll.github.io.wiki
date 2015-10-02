#VidRoll Reporting
Welcome to the VidRoll reporting wiki! VidRoll reporting consists of two sub-systems :

1. [API Scraper](#API-Scraper)
2. [Realtime Reporting][#Realtime-Reporting]

##API Scraper
The API Scraper is comprised of a few Node.js scripts written using [Commander](https://www.npmjs.com/package/commander). There is an indvidual Node.js commander script for each exchange that is configured specifically for that API. The approach to provide a standardized input and output interface for all the exchanges requires the scripts to be called at a standard interval (currently set to an hour). This can be easily updated through command line parameters.

Due to the non-deterministic retrieval times of 3rd party reports (thinking LiveRail here), the "pulling" of reports is de-coupled from the parsing and uploading to VidRoll reporting infra. There is an assumption that there will be a script that would trigger the API Scraper scripts for each exchange that manages report retrieval and parsing/upload intervals.

### Consistent Input
The command line options are meant to be consistent across all exchanges. This allows a common interface to call all scripts.

#### Consistent Output
There are a separate set of generalized scripts that take standardized output from the API Scraper and parse and upload to VidRoll infra.

##Realtime Reporting