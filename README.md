# check_letsencrypt

A very simple Nagios/Icinga plugin for a basic check if a lets encrypt certificate is about to expire.
The required input is the Common Name (CN) used for the certificate and how you want to perform the check.

This plugin can check a local file using the default file system structure. In that case make sure that the user executing this plugin has read access to the certificate file - either directly or via sudo (without password prompt).
But it can also look up the information in the internet. In that case it is the tool curl that you need instead of local access to something.

Default: it will trigger WARNING if the expiry date is between 10 and 30 days away. If the expiry date is 10 days or less away it will trigger a CRITICAL.
You can configure your own thresholds (see below).


````
$ ./check_letsencrypt.sh 

 This plugin will check if a lets encrypt certificate is about to expire.


 Usage: check_letsencrypt.sh -n <CN> [-l|-r] [-w <warning>] [-c <critical>]

   -n: Certificate Common Name
   -l: Use the certificate in /etc/letsencrypt/live for the check
   -r: Use http://crt.sh for the check (default)
   -w: WARNING days left for renewal (default: 30)
   -c: CRITICAL days left for renewal (default: 10)

   -h: print this help

$
````
