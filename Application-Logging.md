###Overview

The application is setup using [serilog](http://serilog.net/) for logging. By default it logs Warnings and higher to the Windows Application event log. You can configure the log level by changing a setting in the letsencrypt.exe.config file. See https://github.com/serilog/serilog/wiki/AppSettings#setting-the-minimum-level for the details. You can also change where it logs to in the config file. See https://github.com/serilog/serilog/wiki/AppSettings#adding-a-sink for the details.

###Currently Used Logging Levels

####Error

Logs any errors thrown or encountered.

####Warning

Logs any errors that don't cause fatal errors. Ex. an override parameter isn't set so it uses the default.

####Information

Anywhere the application prints to the console (besides asking for input)

####Debug

Logs additional information that can be useful for troubleshooting issues, including the full ACME response.