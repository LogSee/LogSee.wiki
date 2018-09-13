## How are the logs collected?
LogSee follows a simple data flow, 

Logs are sent from a client device to a central LogSee server, they can be transported via two methods.

1. LogSee Client
2. Remote Syslog

To expand on the above, we supply a client with LogSee, this is designed to be a very lightweight client that runs on your end device to read log files you specify within the configuration and then send them onto the central server. The client has in built caching to compensate for any network interruptions and is designed to not get in the way of the log files being written to disk. 

The remote syslog option is usable when you want to forward only your syslog messages over to the central LogSee server via a package such as Rsyslog, or if you are using a device such as Pfsense or a device that only has the ability to send syslog messages to a remote server.

## What is done with the logs?
The central logsee server does multiple things. The logs sent in are stored in a row in the mysql database with a unique id, timestamp and a retention value. This retention value allows us to purge old log files after X amount of days (configurable) as if we decide to keep all log files for all time, well.. that's bad juju for our disks. 

The LogSee server has a filtering ability, so it has the ability to ignore log data that you specify, for example snmpd by default logs stupidly large amounts of useless data, so you can set the filtering to automatically nuke those messages from our sorry, meaningless existence.  

Those messages are also scanned to see if they meet a set of alert rules, should you specify them, so if Apache restarts, it will detect the log messages, and send you an alert via your preferred method. 

Once the data is stored in the database and processed, you can view the logs on a per node basis in the LogSee web interface, you can also view graphs displaying trend analysis, log counts etc within the web interface and much much more.

## Retention Periods
in LogSee, the default retention period is three months. There is an option to configure (on a per client basis) how long the log files are kept for within the database, of course the longer you keep them, the more disk space you will require. Please see the wiki article on capacity planning to help you size your LogSee server correctly. 

Every hour a poll job will run on the database to purge any records that are older than the time specified in the LogSee configuration. Again, we will probably make this configurable, so if you have large quantities of logs you may wish to reduce or increase the time between purge runs to help you avoid server load during peak times, we might look into allowing a time/date specification if you only wish to run the purge poller once per day etc.

## Flow chart

if all this wall of text is a little too much for you to handle, I drew a pretty little flow chart of the data flow for you
![FlowChart](https://i.imgur.com/oiVigAj.png)