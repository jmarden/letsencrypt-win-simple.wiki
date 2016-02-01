###Overview
SNI (Server name Indication) support was added in IIS 8. It allows you to have multiple HTTPS certificates on the same IP address. Without it, you can only use a single SSL certificate per IP address.

###Options
If you want to have SSL for multiple sites with multiple domains with IIS 7.5 & lower all binded to the same IP address your choices are to 

1 Generate a SAN certificate (to be supported in V 1.9) for all domains you host up to a maximum of 100 domains (that's the  max Let's Encrypt will currently support)

2 Upgrade to IIS 8 +

3 Another option is a wildcard SSL certificate, but that only works for subdomains and Let's Encrypt has said they will not support wildcard certs.