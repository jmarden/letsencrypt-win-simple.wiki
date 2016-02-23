###Overview
You can run an install script directly from the client after the certificate is generated via the Manual, FTP, or WebDav plugins.

###Notes
This is not currently in a released version

###How to Use
You just need to append 1 or 2 arguments to the client when you run it.
```
  --script              A script for installation of non IIS Plugin.

  --scriptparameters    Parameters for the script for installation of non IIS
                        Plugin.
```

```--script ``` is needed to use a script. You just need to put in the location of the script you want to run.
```
--script C:\Scripts\SuperCertificateInstalLScript.bat
```

```--scriptparameters ``` accepts a string to format the available parameters. If you don't specify it, no parameters are sent to your script.
The string would look like this ```"{0} {2}"``` if you wanted the first parameter and the third (it's zero based).


Let's put it all together now
```
--letsencrypt.exe --manualhost domain.com --webroot C:\sites\domain.com\ --script C:\scripts\certinstall.bat --scriptparameters "{0} {2}"
```

The parameters passed to your script would look like this
```
domain.com C:\Users\leuser\AppData\Roaming\letsencrypt-win-simple\httpsacme-v01.api.letsencrypt.org\domain.com-all.pfx
```

If you need to put double quotes around your parameters you just have to escape them ```"{0} \"{2}\""```

If you want to add in your own parameters into it you can
```
"myparam1 {0} myparam2 myparam3 {1} myparam4:{2}"
```

###Available Script Parameters
####Regular (Non-Central SSL)
```
{0} - target.Host - The host name, or primary host name for a SAN cert
{1} - Properties.Settings.Default.PFXPassword - The pfx password as specified in the app.config file
{2} - pfxFilename - The filename and location of the PFX file
{3} - store.Name - The certificate store name the cert was installed to
{4} - certificate.FriendlyName - The friendly name of the cert in the certificate store
{5} - certificate.Thumbprint - The certificate's thumbprint
```
####Central SSL
```
{0} - target.Host - The host name, or primary host name for a SAN cert
{1} - Properties.Settings.Default.PFXPassword - The pfx password as specified in the app.config file
{3} - Program.Options.CentralSslStore- The location of the Central SSL Store
```