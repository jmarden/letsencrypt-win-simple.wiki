# letsencrypt-win-simple
A Simple ACME Client for Windows

# Overview

This is a ACME windows CLI client built in native .net and aims to be as simple as possible to use.

It's built on top of the [.net ACME protocol library](https://github.com/ebekker/letsencrypt-win/).

# Usage

1. Download latest build from https://github.com/Lone-Coder/letsencrypt-win-simple/releases
2. Unzip files to a permanent location (so that it can run for renewals)
3. Run letsencrypt.exe with administrator privileges.

**Currently only IIS is supported.** It will scan IIS for bindings with host names so you may need to add one for this client to work.

The client will write out an answer file to the web server directory that needs to be visible to the ACME server to verify domain ownership.

Certificate .pfx files are written to disk as well as imported into the windows certificate store. The client can also create or update an https binding in IIS for you.

**Automatic renewals should be fully working.** It will create a task in Windows Task Schedule that will run each morning and update the certs automatically every 60 days. For renewals your web site must still be able to pass authorization via the answer file.

There's no support for AWS or Azure sites yet. Pull requests for them are welcome. For more complicated scenarios try the [PowerShell Client](https://github.com/ebekker/letsencrypt-win/wiki/Example-Usage).

#IIS Support
IIS 7.5 and lower don't support SNI. Read the [IIS 7.5 and Lower](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/IIS-7.5-and-Lower) Wiki page for more details.
IIS 8+ fully support SNI and allow for multiple SSL certificates on the same IP address.
# [web.config](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/web.config)

# [Command Line Arguments](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Command-Line-Arguments)

# [How To Run](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/How-to-Run)

# Build Notes

To get the project to build correctly you may need to copy the nuget "packages" folder that nuget creates into the letsencrypt-win/letsencrypt-win/ folder.

You can see a full walk-through of building the app at https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/How-to-Compile-From-Source-Code

# Server Plugin System

Adding a new server type can be as easy as adding a subclass of [this class](https://github.com/Lone-Coder/letsencrypt-win-simple/blob/master/letsencrypt-win-simple/Plugin/Plugin.cs) to the project and implementing just two methods.

Server modules for lighttpd, apache, AWS, azure, etc. should be easily creatable. Pull requests are welcome for them.

# Support

If you run into trouble please open an issue at https://github.com/Lone-Coder/letsencrypt-win-simple/issues