###Overview
Let's Encrypt recently switched to start using a new intermediate certificates ```Let's Encrypt Authority X3``` and ```Let's Encrypt Authority X4```, these have replaced ```Let's Encrypt Authority X1``` and ```Let's Encrypt Authority X2```. Since they used the same keys with the new certificates, that enable support for XP, that can cause IIS to send the incorrect certificate in the chain.

###Steps to Resolve
You need to remove the X1 and X2 (nobody should have the X2 cert anywhere but referencing it just to be sure) intermediate certificates from the certificate store.

Make sure you remove them as the Local Computer, any user that ran Let's Encrypt, and as the Local System.

Added a Certificates console to the Microsoft Management Console (MMC) [following these instructions](http://social.technet.microsoft.com/wiki/contents/articles/2167.how-to-use-the-certificates-console.aspx). Then navigate within that console to "Console Root > Certificates (Local Computer) > Intermediate Certification Authorities > Certificates" (shown below).

![](https://cdn-business.discourse.org/uploads/letsencrypt/original/2X/4/4c518d00358a12a5ed98567ff23effe533fe70cd.png)

You can see in the screenshot that "Let's Encrypt Authority X1" was present there. So remove it.

Again, make sure you remove it as the Local Computer, any user that ran Let's Encrypt, and as the Local System.

Note that since browsers may cache intermediates themselves, the most reliable test for the fix is an [openssl command](https://community.letsencrypt.org/t/iis-8-5-building-incorrect-chain-with-lets-encrypt-authority-x3/13320/76) or using SSL Server Test.

###Run MMC as Local System
You need to download [PsTools from SysInternals](https://technet.microsoft.com/en-us/sysinternals/psexec.aspx) and run psexec -i -s mmc.exe, go to File -> Add-Remove Snap-in, choose Certificates and My user account.


###References
[https://community.letsencrypt.org/t/iis-8-5-building-incorrect-chain-with-lets-encrypt-authority-x3/13320/](https://community.letsencrypt.org/t/iis-8-5-building-incorrect-chain-with-lets-encrypt-authority-x3/13320/)
[https://github.com/Lone-Coder/letsencrypt-win-simple/issues/177](https://github.com/Lone-Coder/letsencrypt-win-simple/issues/177)
