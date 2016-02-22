# How to Generate a SAN Certificate for Exchange 2016

##Limitations
Before I go any further, I should mention some limitations of Let’s Encrypt. The big one is that they don’t support wildcard certificates. They absolutely will not issue a cert for *.domain.com. However, they do support SAN certificates, which is the suggested type of cert for Exchange anyway.

In Exchange 2016, the suggested namespaces you’ll need to worry about for a basic cert for OWA and Outlook would be:
autodiscover.domain.com  
mail.domain.com  

For my lab, I want to concentrate on a SAN cert that handles just those two names and nothing else. Let's Encrypt only allows up to 100 SANs on a certificate, so be aware of that limitation if you’re planning a very complicated Exchange deployment.

Let's Encrypt also has some limits on certificates, you can only generate 5 certificates for a given domain per 7 days. A SAN certificate counts as 1 certificate even if you have 100 subdomains of domain.com on it. You may run into this limit if you have issues with generating and installing your certificate.

If your exchange environment isn't live yet, or if you can take an outage, you should run the client with the ```--test ``` argument in addition to the others. That won't count against your limits, but it doesn't generate a trusted certificate. So you will get certificate warnings.

##Namespace Planning
There are a number of articles out there these days that talk about this. I’m a big fan of [Ross Smith IV’s article](http://blogs.technet.com/b/exchange/archive/2015/10/06/namespace-planning-in-exchange-2016.aspx) and also [this article](http://exchangeserverpro.com/exchange-server-2016-client-access-namespace-configuration/) by Paul Cunningham, a Microsoft MVP.
For a lab environment, setting your URLs so that all of them point to mail.domain.com with the additional autodiscover.domain.com names will make your life much easier. Just having the two SANs on your certificate makes your cert request much easier and DNS much easier to deal with.

For a more detailed tutorial on this, Gareth does a great job with this [article](https://supertekboy.com/2015/09/22/install-exchange-2016-in-your-lab-part-5/).
Anyway, if you’ve followed my advice, you only need a certificate for mail.domain.com and autodiscover.domain.com. If you’re planning something else, please use the above to make sure those other domains are added as SANs when you create your certificate request. Especially if you’re planning to have regional URLs in the bound model described by Ross Smith IV.

##IIS Settings Changes (Manual Install)
Before you can do anything else, we need to make sure that IIS will respond with the appropriate authorization responses externally. The ACME servers will try to verify that you’re running the client on the server that you’re trying to get a certificate for. So the client software will create files in %SystemDrive%\inetpub\wwwroot in a folder called “.well-known/acme-challenge”.

By default, this directory won’t be visible to the outside world. You need to adjust IIS settings for this directory to allow access.

1. Create the .well-known/acme-challenge folder in your wwwroot directory. By default, this path should be: C:\inetpub\wwwroot\\.well-known\acme-challenge
2. In Internet Information Services (IIS) Manager, under Default Web Site, find the new acme-challenge folder you created.
3. Open the SSL settings for that folder.
4. Uncheck “Require SSL”. Click Apply on the right side.
5. Verify that the Authentication settings allow Anonymous Authentication.
6. IIS doesn’t allow files without an extension to be retrieved from a server by default. There isn’t a MIME type created for files without an extension, so IIS will refuse those requests with a 404 Not Found. Check the acme-challenge directory and replace the web.config file with the Web_Config.xml file in the client's root folder (c:\letsencrypt) in the example below.

````
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <system.webServer>
        <staticContent>
            <mimeMap fileExtension="." mimeType="application/octet-stream" />
        </staticContent>
    </system.webServer>
</configuration>
````

If it doesn’t, make the adjustment so the fileExtension=".". If it’s ".*" this won’t work properly.

##Running the Client
Assuming you’ve installed the client on one of your Exchange 2016 servers, now you’ll need to run it. I ran it in PowerShell. Run PowerShell with administrative privileges. Then change your directory to be wherever you’ve installed the letsencrypt.exe client. Mine was in c:\letsencrypt
````
letsencrypt.exe --san
````
Choose M for Manual
````
M
````
This is the name of the primary host:
````
webmail.domain.com
````
This is the list of SANs on the certificate:
````
webmail.domain.com,autodiscover.domain.com
````
This is the path to the Default Web Site root directory, notice, I’m using the same path the script mentions when it lists out the various sites. If you try to use C:\inetpub\wwwroot, it’ll fail to create the certificate properly:
````
%SystemDrive%\inetpub\wwwroot
````
Choose yes to update the schedule task (I had an old one created during testing of the script. If you don’t fail a few times, like I did, you probably won’t be prompted for this).
````
Y
````
No to use a different user account. I’m logged in as the account I want to run this under, so I chose No.
````
N
````
If you select No above, the renewal will only run when you are logged on, if you want it to run when you are not logged on, select ```Y ``` and enter your credentials.

Updating Website Bindings to Use the New Certificate
At this point, the cert will be installed and registered in IIS, but the Default Web Site won’t switch to using it automatically. You’ll need to right-click “Default Web Site”. Choose “Edit Bindings…”. Click on https, port 43, *. Click “Edit…”. Change the SSL certificate to the one named “webmail.domain.com” which will be followed by the date you created the certificate using Let’s Encrypt. Click Ok. Try to access https://webmail.domain.com/owa to verify it works.
##Final Steps
Now that you’ve installed this cert on one of your Exchange servers, you’ll need to install this cert on the other servers in your lab.

The private/public keys will be stored here:
````
$env:userprofile\AppData\Roaming\letsencrypt-win-simple\httpsacme-v01.api.letsencrypt.org
````
Mine was called webmail.domain.com-all.pfx

Copy that to your other machine, import it. I imported it into the System context, rather than local user.
Once imported, just like above, you need to edit the bindings in IIS to use the webmail.domain.com certificate. Once you’ve done this on all of your servers, your lab should be all ready to use SSL.

##Other Ways To Run

###Auto Install on IIS
You can also have the client automatically create and install the certificate on IIS if you have HTTP bindings for the host name(s).
Instead of selecting ```M ``` Enter the Site ID for the Default Web Site ```1 ```.
It will find the web root automatically, create the .well-known/acme-challenge/ folders, create the web.config file, authorize the site, generate the certificate, create/ update the IIS HTTPS bindings for the new certificate.

###Centralized SSL Support
If you are using IIS 8.0 or greater you can take advantage of Centralized Certificates Stores. Add the ```--centralsslstore C:\Central_SSL\``` argument when you run the client and the client will save the certificate there. You can also use this with the Auto Install method above to install it automatically and use the central ssl store.

##Verification
To make sure all is working properly, I’d encourage you to use the [connectivity testing tools](https://testconnectivity.microsoft.com/). The Microsoft Autodiscover and ActiveSync Autodiscover tests are really useful for testing this out. With Outlook 2016 requiring the use of [Autodiscover to connect to Exchange]( http://blogs.technet.com/b/exchange/archive/2015/11/19/outlook-2016-what-exchange-admins-need-to-know.aspx ), verifying that this works properly is an important step is making sure your environment is setup correctly.