# Config.js Settings

## Server
`SQL_Host` - default is `0.0.0.0`, set this to your sql server IP address

`SQL_Port` - default is `3306`, set this to your sql server port

`SQL_DB` - database for LogSee

`SQL_User` - default is `admin`, set this to a user that has access to your SQL Server

`SQL_Pass` - default is `admin`, set this to your sql users password

## WebUI
`Enabled` - default is `True`, this enables or disables the web interface

`Port` - default is `1339`, this is the port the management web interface will run on

`IP` - default is`0.0.0.0`, this listens on all available IP's, change this to a single IP if you wish

`RequireAuth` - default is `True`, this enables authentication to the web interface

`AuthUser` - self explanatory

`AuthPass` - self explanatory

## Email
`Enabled` - default = False, this enables / disables the email ability, used for password resets etc.

`SmtpServer`, set your smtp server here

`SmtpPort`, set your smtp server port here

`Username`, self explanatory

`Password`, self explanatory

`FromAddress`, email address the emails come from, ie Logsee@LogSee.io

## Notifications

### Simplepush
`Enabled` = True/False - Enables the simplepush sender for android alerts

`Key` = XXXX - Enter your simplepush api key here

***

# Administrator Levels
1.  Read only User, ideal for wallboards etc
2.  Report User, allows reporting features
3.  Client Administrator, allows addition and removal of clients to Logsee
4.  User Administrator, allows user management
5.  Super Administrator, full access to every configuration option and all aspects of LogSee

***
