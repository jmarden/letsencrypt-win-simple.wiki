##Overview

Here are some ways to run the app. This page is currently a work in progress.

To see how to use a custom install script with the Manual, FTP, or WebDav plugin see [here](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/Install-Script).

(I) Means it is interactive and requires info from the user

(U) Means it is unattended and shouldn't require any further info from the user

###Certificate for Single IIS Binding (I)

```letsencrypt.exe ```

###Certificate for Single IIS Site (I)

```letsencrypt.exe --san```

###Certificate for Manual Site (I)

```letsencrypt.exe ```

###Certificate for Manual Site (U)

```letsencrypt.exe --accepttos --manualhost www.domain.com --webroot C:\sites\wwwroot```

###Certificate for Manual Site SAN (I)

```letsencrypt.exe --san --manualhost mainhost.domain.com,host1.otherdomain.co.uk,host2.whatever.com --webroot C:\sites\wwwroot```

###Certificate for Single IIS Binding with Centralized SSL Support (I)

```letsencrypt.exe --centralsslstore C:\Central_SSL\```

###Certificate for Single IIS Site with Centralized SSL Support (I)

```letsencrypt.exe --san --centralsslstore C:\Central_SSL\```

###Hide any Existing HTTP Bindings that already have HTTPS Bindings (I)

```letsencrypt.exe --hidehttps```

###Renew Certificates for BaseUri (U)

```letsencrypt.exe --renew --baseuri https://acme-v01.api.letsencrypt.org/```

###Run Against the Test BaseUri (I)

```letsencrypt.exe --test```

###Specify a BaseUri (I)

```letsencrypt.exe --baseuri https://acme-v01.api.letsencrypt.org/```

###Warmup site URI before authorization (I)

```letsencrypt.exe --warmup```

###Certificate for Site SAN, warming up all sites before authorization (I)

```letsencrypt.exe --san --warmup```