**This is a document that explains the LogSee client config.json file**

All the options within the config file can be either directly edited, or done via the WebUI which is enabled by default.

Let's quickly go over the config file

### Client
* `ClientSideFiltering` 
    * `boolean` *(Default False)*
    * if enabled, the client will only send data that's filtered, else, sends all the data and the server filters this out. If enabled, the LogSee client will utilize more resources. Filters can be configured in the config file or the web interface

* `ScanFrequency`
    * `Int` *(Default 10)*
    * How often the scan loop runs its check on files in milliseconds, 0 = off

* `LogSee Server`
    * `String` *(Default `0.0.0.0`)*
    * The URL in which the central LogSee server is running on.

* `LogSee Port`
    * `String` *(Default `1339`)*
    * The Port in which the central LogSee server is running on.

LogSee Server Username = Username to auth to the streamer
LogSee Server Password = md5 hash of credentials for streamer auth

* `PingInterval` = the amount of time the client sends a "I'm still here!" message to the central server to let LogSee know it is still alive

### WebUI
* `Enable`
    * `Boolean` *(Default `false`)*
    * Setting this to `true` will have the client run it's own web interface in which you can edit configuration settings and view more detail about the client.

* `Port`
    * `Int` *(Default `1338`)*
    * The port in which the client WebUI will run on. Requires `WebUI.Enabled` to be `true`

* `IP`
    * `String` *(Default `0.0.0.0`)*
    * The IP in which the client WebUI will run on



### PathsToScan
This is an array, or list, of file paths that the LogSee client will scan.

Below is an example.

You may see this and ask yourself "Why are they using an array of dicts when the dict only has 1 item?" to which we'll reply with "Future Plans"
``` json
[
    {
        "Location": "C:\\Users\\Popzi\\Documents\\GitHub\\LogSee\\out.txt"
    },
    {
        "Location": "C:\\Users\\Popzi\\Documents\\LogFiles\\"
    }
]
```

*Do note that the backslashes (`\`) in the path must be escaped (`\\`), alternitavly you can use forward slashes.*

You can see that in the first example, a file has been specified. LogSee will see this and pull through that file.

On the second entry in the array, you can see a directory was specified. LogSee will also see this and grab every .log  file within that directory. Do note that it will ignore .log.* files.
Test
