##Overview
Here are all of the command line arguments the program accepts.

To see some use cases, head to [How to Run](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/How-to-Run)

To see how to use a custom install script with the Manual, FTP, or WebDav plugin see [here](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Install-Script).

NOTE: Arguments are saved for each site so the same arguments apply when renewed. If you don't want an argument to apply to multiple sites, then run the program multiple times.

##Arguments
```
  --baseuri             (Default: https://acme-v01.api.letsencrypt.org/) The
                        address of the ACME server to use.

  --accepttos           Accept the terms of service.

  --renew               Check for renewals.

  --test                Overrides BaseUri setting to
                        https://acme-staging.api.letsencrypt.org/

  --manualhost          A host name (or CSV list of host names in --san mode) to manually get a certificate for.
                        --webroot must also be set.

  --webroot             (Default: %SystemDrive%\inetpub\wwwroot) A web root for
                        the manual host name for authentication.

  --script              A script for installation of non IIS Plugin. (Not Yet Released)

  --scriptparameters    Parameters for the script for installation of non IIS
                        Plugin. (Not Yet Released)

  --centralsslstore     Path for Centralized Certificate Store (This enables
                        Centralized SSL). Ex. \\storage\central_ssl\

  --hidehttps           Hide sites that have existing HTTPS bindings

  --san                 Certificates per site instead of per host
                        --manualhost maybe used to pass a list of hosts, the first of which will be used as the primary CN.

  --keepexisting        Keep existing HTTPS bindings, and certificates

  --help                Display this help screen.

  --version             Display version information.

  --warmup              Load the site URI(s) before authorization

  --forcerenewal        Causes the renewal logic to ignore the Date in the registry and renew the certificate.

  --notaskscheduler     Skips the prompt and code for creating/updating the scheduled task.

  --closeonfinish       Prevents the app from waiting for a key press at the end of execution.
```