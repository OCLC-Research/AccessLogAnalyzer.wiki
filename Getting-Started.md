# Create a basic report
## 1. Set up a directory layout
You'll need at least a root directory and four subdirectories.  The root directory will contain your report template, the scripts for running the reports, and any miscellaneous support files needed by the analyzers (e.g. hostNames.properties).  You'll need subdirectories for your java libraries, for your access logs, for your reports, and for the data extracted from the access logs by the analyzers.  The structure I settled on looks like this:

      root
        |------java
                    |------lib
        |------abstractedAccessLogs
        |------logs
                   |------host1
                   |------host2...
        |------reports
You'll notice that the "logs" directory has subdirectories.  That's so you can download the access logs from multiple servers, if your service uses multiple servers. (Don't they all anymore?)

If you clone the project from the git repository, you'll find that the src/main/resources directory has everything you need to run these examples.  It is the "root" directory described above.

## 2. Install the software
If you are embedding the report generation in a project, then you can let Maven fetch the jars for you.  Here are the dependencies you want:

    Maven Dependencies
    <dependency>
        <groupId>org.oclc</groupId>
        <artifactId>accessloganalyzer</artifactId>
        <version>1.02</version>
    </dependency>
    <dependency>
        <groupId>org.freemarker</groupId>
        <artifactId>freemarker</artifactId>
        <version>2.3.25-incubating</version>
    </dependency>
    <dependency>
        <groupId>ORG.oclc.os</groupId>
        <artifactId>JSAP</artifactId>
        <version>2.3</version>
    </dependency>

If you're running this by hand, you can find the Access Log Analyzer jar at http://releases.dev.oclc.org/archiva/repository/releases/org/oclc/accessloganalyzer/.  Pick the latest version and download the accessloganalyzer-{version}.jar file and put it in your java/lib directory.  You'll also need our JSAP jar and the FreeMarker jar.
## 3. Create a report template
The Access Log Analyzer uses FreeMarker templates.  A FreeMarker template is text with embedded FreeMarker commands.  FreeMarker doesn't care what the text is, which is why we can produce HTML or JSON or Tab-Separated-Value or plain text reports.  You can find complete documentation for FreeMarker here.  There is a robust FreeMarker community and a Google search will usually find an answer to any questions you have.

FreeMarker templates take a Java object as input and insert the contents of that object into the text of the template.  FreeMarker has tools for handling Java containers and arrays and tools for formatting primitives like numbers and strings.  The data passed to the FreeMarker template comes from the access log Analyzers.  The AccessLogAnalyzer main program is passed a list of Java classes that extend the Analyzer class.  Each of these analyzers produce an object with their output and the FreeMarker template is passed a HashMap with the short name of each analyzer as the key and the object they produced as the value.  In the case of the UsageByIP analyzer that we are going to use in our example, it returns an ArrayList of key/value pairs, where the key is the IP address and the value is the count of the number of transactions for that IP address.  (There are important details about the UsageByIP Analyzer that are being omitted here.  Be sure to read the documentation for that Analyzer if you intend to use it in production.)
### 3.1 Simple Text Report
Let's start out just producing some text.

    FreeMarker Template Example 1
    My First Report
    <#list UsageByIP as entry>
    ${entry.key}  ${entry.value}
    </#list>

What we've told FreeMarker is that we want to iterate over the object returned by UsageByIP and call each instance "entry".  This is pretty much the same as an enhanced "for" loop.  FreeMarker understands that the objects contained in the UsageByIP object are AbstractMap.SimpleEntry<String,Long> and that they have "key" and "value" properties.  We ask FreeMarker to insert those values into a line.  It will create a new line for every entry.  The result is a report like this:

    FreeMarker Report Example 1
    My First Report
    spider.google.com  1,234,567
    1.2.3.4  123,456
    example.com  17
### 3.2 Simple HTML report
Now suppose you want to produce HTML?  You create a template that contains your HTML as you'd like to see it and use FreeMarker to insert your content.  Here's the example from above with the data being inserted into a table.

    FreeMarker Template Example 2
    <html>
        <head>
            <title>My Second Report</title>
        </head>
        <body>
            <h1>My Second Report</h1>
            <table>
                <tr><th>IP Address</th><th>Count</th></tr>
                <#list UsageByIP as entry>
                    <tr><td>${entry.key}</td><td>${entry.value}</td></tr>
                </#list>
            </table>
        </body>
    </html>

This is the result.  It's not much different from the first one.

    FreeMarker Report Example 2
    <html>
        <head>
            <title>My Second Report</title>
        </head>
        <body>
            <h1>My Second Report</h1>
            <table>
                <tr><th>IP Address</th><th>Count</th></tr>
                <tr><td>spider.google.com</td><td>1,234,567</td></tr>
                <tr><td>1.2.3.4</td><td>123,456</td></tr>
                <tr><td>example.com</td><td>17</td></tr>
            </table>
        </body>
    </html>
And the rendered page looks like this:

### 3.3 HTML plus Google Charts
Suppose you'd like that data in a Google Chart?  Explaining Google Charts is way out of scope for this documentation, so I'm just going to use the example of a pie chart from the Google documentation and modify it to let FreeMarker drop my data into place.

    Google Pie Chart Example
    <html>
      <head>
        <script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>
        <script type="text/javascript">
          google.charts.load('current', {'packages':['corechart']});
          google.charts.setOnLoadCallback(drawChart);
          function drawChart() {
     
            var data = google.visualization.arrayToDataTable([
              ['Task', 'Hours per Day'],
              ['Work',     11],
              ['Eat',      2],
              ['Commute',  2],
              ['Watch TV', 2],
              ['Sleep',    7]
            ]);
     
            var options = {
              title: 'My Daily Activities'
            };
     
            var chart = new google.visualization.PieChart(document.getElementById('piechart'));
     
            chart.draw(data, options);
          }
        </script>
      </head>
      <body>
        <div id="piechart" style="width: 900px; height: 500px;"></div>
      </body>
    </html>

What we need to do is rip out the Google content and replace it with ours.  That would look like this:

    FreeMarker Template Example 3
    <html>
      <head>
        <script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>
        <script type="text/javascript">
          google.charts.load('current', {'packages':['corechart']});
          google.charts.setOnLoadCallback(drawChart);
          function drawChart() {
      
            var data = google.visualization.arrayToDataTable([
              ['IP Address', 'Count'],
              <#list UsageByIP as entry>
                    ['${entry.key}', ${entry.value}],
              </#list>
            ]);
      
            var options = {
              title: 'Usage By IP'
            };
      
            var chart = new google.visualization.PieChart(document.getElementById('piechart'));
      
            chart.draw(data, options);
          }
        </script>
      </head>
      <body>
        <div id="piechart" style="width: 900px; height: 500px;"></div>
      </body>
    </html>

It produces this:

    FreeMarker Report Example 3
    <html>
      <head>
        <script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>
        <script type="text/javascript">
          google.charts.load('current', {'packages':['corechart']});
          google.charts.setOnLoadCallback(drawChart);
          function drawChart() {
     
            var data = google.visualization.arrayToDataTable([
              ['IP Address', 'Count'],
              ['spider.google.com',     1,234,567],
              ['1.2.3.4',      123,456],
              ['example.com',  17],
            ]);
     
            var options = {
              title: 'Usage By IP'
            };
     
            var chart = new google.visualization.PieChart(document.getElementById('piechart'));
     
            chart.draw(data, options);
          }
        </script>
      </head>
      <body>
        <div id="piechart" style="width: 900px; height: 500px;"></div>
      </body>
    </html>

If you look at that closely, you'll see two problems.  First, the numbers have commas in them.  That's lovely for human consumed data, but not so good for JSON, embedded in Javascript, embedded in HTML.  FreeMarker has elaborate formatting abilities and it's easy to tell it to omit the commas that it adds by default.
The other problem is that there is a bogus trailing comma after the last entry.  I haven't figured out how (or if) you can tell when you've reached the last element in a FreeMarker list, but I know when I'm at the first element.  If I put the comma before each entry, instead of after and omit it for the first entry, then I get my commas right.

Here's the corrected template:

    FreeMarker Template Example 3.1
    <html>
      <head>
        <script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>
        <script type="text/javascript">
          google.charts.load('current', {'packages':['corechart']});
          google.charts.setOnLoadCallback(drawChart);
          function drawChart() {
      
            var data = google.visualization.arrayToDataTable([
              ['IP Address', 'Count'],
              <#assign comma="">
              <#list UsageByIP as entry>
                    ${comma}['${entry.key}', ${entry.value?c}]
                    <#assign comma=",">
              </#list>
            ]);
      
            var options = {
              title: 'Usage By IP'
            };
      
            var chart = new google.visualization.PieChart(document.getElementById('piechart'));
      
            chart.draw(data, options);
          }
        </script>
      </head>
      <body>
        <div id="piechart" style="width: 900px; height: 500px;"></div>
      </body>
    </html>

That produced this:

    FreeMarker Report Example 3.1
    <html>
      <head>
        <script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>
        <script type="text/javascript">
          google.charts.load('current', {'packages':['corechart']});
          google.charts.setOnLoadCallback(drawChart);
          function drawChart() {
     
            var data = google.visualization.arrayToDataTable([
              ['IP Address', 'Count'],
              ['spider.google.com',     1234567]
              ,['1.2.3.4',      123456]
              ,['example.com',  17]
            ]);
     
            var options = {
              title: 'Usage By IP'
            };
     
            var chart = new google.visualization.PieChart(document.getElementById('piechart'));
     
            chart.draw(data, options);
          }
        </script>
      </head>
      <body>
        <div id="piechart" style="width: 900px; height: 500px;"></div>
      </body>
    </html>

And the rendered page looks like this:

## 4. Find your access logs
If you're running your reports on the same server as the service, then you have direct access to your logs.  They're probably in /prod/{serviceName}/prod/logs on each of your servers.  You should go to that directory now and check the format of the access log names.  For VIAF, an example name would be catalina_access_log.2017-01-10.log.  I've seen other formats for other services, so check now.

If you don't have access to the directory with the access logs in it, then you're going to have to ask AMP/iSoft/OccWebLook to provide them to you.  Here are instructions for how to do that.
Go to AMP: http://dashboard.oclc.org/amp/amp.cgi

In the upper right hand corner is a search box.  Enter the name of your service.  It will auto-populate a list of options.
Click on the name of one of your servers under the "AMP Server Pages" entry.
You are probably on a page named "Display Isoft Info".  If you aren't, just to the right of the "Submit" button is a pulldown list.  Pull that down and select "Isoft Info" and then click the "Submit" button.  Record the "OccWebLookUrl" value.  For VIAF, on the host I selected, it is http://viafap01pxdu.prod.oclc.org:8007
Just to the right of the "Submit" button is a pulldown list that should have "Isoft Info" in it. Pull that down and select "LogFile Analysis" and then click the "Submit" button

Click the "Submit" button on the new page.  This will produce a list of all the logs available.
Look for the access logs on that page.  They'll look something like  "logs/catalina.2017-01-10.log"

## 5. Build and configure the run scripts
The Access Log Analyzer processes one log at a time.  If a service has more than one server, then more than one log needs to be processed for each day.  This means that the Access Log Analyzer needs to be called for each of the logs.  The pattern of scripts that I have developed is to have a single script with the call to the Access Log Analyzer in it and pass to that script the name of the host whose logs are being processed.  I call this script "analyzeOneHost.sh".  I then have another script, dailyAccessLogAnalyzer.sh, that calls analyzeOneHost.sh and passes it the name of the host to be processed.  Finally, there's a script called dailyRollup.sh that is responsible for calling the Report Consolidator which produces the weekly, monthly and annual reports.  (It can also produce daily reports, but we'll talk about that on the page for Report Consolidator operation.)
analyzeOneHost.sh

Assuming the directory layout described at the top of the page and assuming that the scripts will be run in the root directory, then we invoke the Access Log Analyzer like this: java -cp "java/lib/*" org.oclc.accessloganalyzer.AccessLogAnalyzer  (Remember, the classpath must be in quotes to keep the command line processor from trying to expand the wildcard into a list of files!)

We need to tell it where the log is that it is to process.  I'm going to assume that we are processing VIAF logs, so the path to the logs would be logs/viafap01pxdu or logs/viafap02pxdu.  The name of the particular host will be passed to us as a parameter, so the actual path in the script is logs/$1.  From our investigation above, we know that an example of an access log name in VIAF is catalina.2017-01-10.log.  To turn that into a Java SimpleDateFormat template, we name the log "'catalina.'yyyy-MM-dd'.log'".  Note that the "catalina." and ".log" parts of the name template are surrounded in single quotes.  This tells the SimpleDataFormat that it isn't to look for formatting instruction in those parts and to pass them through untouched.  Our parameter becomes: --logNameTemplate "'logs/$1/catalina_access_log.'yyyy-MM-dd'.log'"
If your logs already reside locally, then the parameter above is all you need.  But, if you need to download the logs from a remote server, then you need to tell the Access Log Analyzer where to find them.  We do that with the remoteLogNameTemplate parameter and another SimpleDateFormat template.  First, we need to construct a URL to fetch a log and then turn it into a name template.  We take the OccWebLook URL and combine it with the remote log file name to get the URL for that log file.  In out VIAF example this is http://viafap01pxdu.prod.oclc.org:8007 + logs/catalina.2017-01-10.log =   http://viafap01pxdu.prod.oclc.org:8007/logs/catalina.2017-01-10.log. (Note! This URL probably doesn't work now because the file has gone away or been gzipped.)  Turn this into our parameter by replacing the hostname with our $1 command line argument and the date with SimpleDateFormat styling and you get --remoteLogNameTemplate "'http://$1.prod.oclc.org:8007/logs/catalina.'yyyy-MM-dd'.log'"  The Access Log Analyzer will download the file and put it where you told it to expect to find the log locally.

We need to specify where the report is going to go and what it should be named.  We'll pass it another SimpleDateFormat template and let the AccessLogAnalyzer generate a name using the date of the log.  Let's use: --reportNameTemplate "'reports/day-'yyyyMMdd'.html'"

Where should we put the data that we've extracted from the log?  Yet another SimpleDate Format template: --contentNameTemplate "'abstractedAccessLogs/content-'yyyyMMdd"

What data are we going to extract from the log? We specify the Analyzers to use by specifying the short classname of the Analyzers, separated by commas and spaces, in the --analyzers parm. In our case, we'll use: --analyzers "UsageByIP"

Where is the Freemarker template that generates the report?  --freemarkerTemplateName "Template Example 3.1.html"

What day's logs do we want to process?  If we're downloading the reports, then we don't want to do today's log because it's incomplete.  We could pass in yesterday's date, but that's a pain to calculate in a script.  Instead, there's a special date parameter value of "yesterday".  If we're downloading logs, the date parameter is almost always "--date yesterday".  If you have logs already downloaded and want to point at them, specify the date in a yyyyMMdd format.  e.g. "--date 20170110"

Finally, because this is a demonstration and not production, we don't want to download all the available logs. Let's restrict our processing to just the last two days. For that, we use the --maxDaysToProcess parm.

The end result is this: 

    java -cp "java/lib/*" org.oclc.accessloganalyzer.AccessLogAnalyzer 
    --logNameTemplate "'logs/$1/catalina_access_log.'yyyy-MM-dd'.log'" 
    --remoteLogNameTemplate "'http://$1.prod.oclc.org:8007/logs/catalina.'yyyy-MM-dd'.log'" 
    --reportNameTemplate "'reports/day-'yyyyMMdd'.html'" 
    --contentNameTemplate "'abstractedAccessLogs/content-'yyyyMMdd" 
    --analyzers "UsageByIP"
    --freemarkerTemplateName "Template Example 3.1.html"
    --date yesterday
    --maxDaysToProcess 2
 
dailyAccessLogAnalyzer.sh

    stuff
 
dailyRollup.sh

    stuff

## 6. Run the reports