## Description
The Access Log Analyzer is used to create custom access log reports.  It comes with a few stock reports, but the assumption is that you will want to do task-specific analysis of your logs.  Stock reports include UsageOverTime, UsageByIp and ErrorsByIP.  Custom analysis is done with Java code that extends the org.oclc.accessloganalyzer.Analyzer class.  More on that here.  Examples of custom reports for VIAF include tracking what IPs are using what features of VIAF or counts of what indexes are being used.

The Access Log Analyzer is designed to analyze access logs and store the results of the analysis.  This means that the access logs themselves do not need to be kept; but once they are deleted, no new reports can be created from them.  The Access Log Analyzer is capable of downloading access logs from iSoft, so you can determine the retention period of your logs.  Once you're happy with the reports you are creating, you can consider deleting the old access logs.
The Access Log Analyzer analyzes a single access log and writes the data from that analysis to a file of its own.  This file is significantly smaller than an access log and retention should not be a problem.  Reports are generated from the analyzed data.  Analyzed data can be aggregated to produce weekly, monthly and annual reports.  Reports can be in any simple text format.  To date we are generating HTML, JSON, and .tsv files for access from a browser and text reports that can be mailed.  Here are examples of daily, weekly, monthly and annual reports for VIAF.
## Original Goals:
I wanted a dashboard for VIAF that would be refreshed every 5 minutes with the latest status of the service.  The Analyzers produce HTML which gets incorporated into a template to produce the report.
I wanted to read the access logs to do this, but I didn't want it to reparse the entire log every 5 minutes.  The Analyzers write a file with the information they've extracted from the logs.  When they start up again, five minutes later, they read their data back in and skip the part of the log that they've already processed.
My service runs on multiple machines, but I wanted a consolidated report.  It turns out that reading in existing data and then reading an access log happens to describe the pattern of access on one machine or many, if the data file is shared across the multiple machines.

I wanted to be able to aggregate the daily reports into weekly, monthly and annual reports.  Analyzers can be called with multiple information files and aggregate that data.

I wanted the code to be reusable, so I abstracted the service-specific parts from the overall framework.  Analyzers are specified as command line arguments.

The switch-over between logs is tricky.  How do I get the last 3 minutes from the previous day's log when I get called 2 minutes into the current day?  The code recognizes when it is starting a new day and recurses back a day to pick up the previous day.
## Stretch Goals:
Parsing the logs every 5 minutes means that the code has to run on the same machines as the service.  That's easy enough for me to do with VIAF, but not everyone has that access.  Sometimes you have to download the access logs from somewhere.  That's not something you want to do every 5 minutes.  That's something you'd like to do daily.  I taught the Access Log Analyzer how to download logs from iSoft.

I didn't want just HTML.  I switched from having the individual Analyzers producing HTML to producing an object with their data and letting FreeMarker templates render the data into HTML, JSON, text or whatever.

I didn't want to have to run the job manually for every day when I first start up a project (or add an Analyzer to an existing project.)  When processing the log for a day, it looks to see if there is a log from the previous day that hasn't been processed.  This will let it recurse back through all the previous logs.

If you're going back through logs for several days, eventually you'll find one that has been gzipped.  If the Access Log Analyzer doesn't find a log by the name that it is expecting, it will try for that name with ".gz" added to the end.