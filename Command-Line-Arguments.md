##Overview
Here are all of the command line arguments the program accepts.

To see some use cases, head to [How to Run](https://github.com/Lone-Coder/letsencrypt-win-simple/wiki/How-to-Run)

##Arguments


	  --baseuri      	    (Default: https://acme-v01.api.letsencrypt.org/) The address
                            of the ACME server to use.

	  --accepttos    	    Accept the terms of service.

	  --renew        	    Check for renewals.

	  --test         	    Overrides BaseURI setting to
			 	            https://acme-staging.api.letsencrypt.org/

	  --help         	    Display this help screen.

	  --version      	    Display version information.
	  
	  --centralsslstore	    The path to the central ssl store to use

	  --hidehttps           Hides HTTP bindings that already have HTTP bindings

	  --san                 Runs per site not per host, supports SAN certificates (Pre-Release)

	  --keepexisting        Keeps existing HTTPS bindings, (Not yet released)
                            (https://github.com/Lone-Coder/letsencrypt-win-simple/issues/94)