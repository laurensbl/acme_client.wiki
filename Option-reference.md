:information_source: If an optional option-parameter is omitted, the default value is used.

:information_source: The options [`--server-url`](#--server-url--u), [`--log-dir`](#--log-dir), [`--log-level`](#--log-level), [`--with-agreement-update`](#--with-agreement-update) and [`--agreement-url`](#--agreement-url) can be used with all commands.

* [--account-key, -a](#--account-key--a)
* [--agreement-url](#--agreement-url)
* [--cert-dir](#--cert-dir)
* [--challenge-type](#--challenge-type)
* [--csr, -c](#--csr--c)
* [--dns-digests-dir](#--dns-digests-dir)
* [--domain, -d](#--domain--d)
* [--email, -e](#--email--e)
* [--force](#--force)
* [--from-time](#--from-time)
* [--help](#--help)
* [--log-dir](#--log-dir)
* [--log-level](#--log-level)
* [--max-expiration-time](#--max-expiration-time)
* [--newest-only](#--newest-only)
* [--one-dir-for-well-known](#--one-dir-for-well-known)
* [--server-url, -u](#--server-url--u)
* [--to-time](#--to-time)
* [--version, -v](#--version--v)
* [--well-known-dir](#--well-known-dir)
* [--with-agreement-update](#--with-agreement-update)
* [--work-dir, -w](#--work-dir--w)


## --account-key, -a
   Your user account key. This is the key that you use to [register](./Command-reference#register) with the CA (e.g. Let's Encrypt) and to provide authentication with subsequent operations.

## --agreement-url
   The URL to a Subscriber Agreement. The URL to the most recent Subscriber Agreement can be retrieved by running the command [get-agreement-url](./Command-reference#get-agreement-url). This option can be used with all commands.

## --cert-dir
   The directory where downloaded certificates will be saved to.  
   Default: `/var/acme_work_dir/cert/`

## --challenge-type
   Challenge type to use when authorizing domains.  
   Possible values: `HTTP01`, `DNS01`  
   Default: `HTTP01`

## --csr, -c
   Certificate Singing Request (CSR) file.

## --dns-digests-dir
   Directory to save DNS digest files to.  
   Default: `/var/acme_work_dir/dns_digests/`

## --domain, -d
   Domain name. Can be used multiple times, up to CA's limit (Let's Encrypt CA, for instance, has a limit of 100 domains for one certificate).

## --email, -e
   E-mail address to associate with an user account. Can be used to i.a. retrieve an account if you lost your associated user account key (if supported by your provider) and to receive notifications from the CA.

## --force
   Force [renewal](./Command-reference#renew-certificate) without checking expiration time.  
   Default: false

## --from-time
   [Revoke](./Command-reference#revoke-certificate) all certificates which are generated after this time. The time is specified in milliseconds since the UNIX epoch (January 1, 1970 00:00:00 UTC). See also [--to-time](#--to-time).  
   Default: `-9223372036854775808`

## --help
   Show help.  

## --log-dir
   The directory PJAC's log files will be saved to. This option can be used with all commands.  
   Default: `/var/log/acme/`

## --log-level
   Level of detail for logging.  
Possible values: `OFF` - no logging; `ERROR` - errors only; `WARN` - errors and warnings; `INFO` - errors, warnings and information; `DEBUG` - errors, warnings, information and debug information; `TRACE` - errors, warnings, information, debug information and operations tracing. This option can be used with all commands.  
Default: `WARN`

## --max-expiration-time
   Expiration time in milliseconds to use with [renew-certificate](./Command-reference#renew-certificate). A certificate will be renewed only if your most recent existing certificate will expire within \<max-expiration-time\>. By default max-expiration-time is set to 2592000000 milliseconds (30 days).  
Default: `2592000000`

## --newest-only
   Download only the most recent certificate with [download-certificates](./Command-reference#download-certificates).  
Default: false

## --one-dir-for-well-known
   By default challenge files will be saved in separate directories on a per-domain basis. Use this option to save all downloaded challenge files to one directory.  
Default: false

## --server-url, -u
   ACME Server URL. Can be specified to use a different CA server, e.g. a staging server (test server). This option can be used with all commands.  
Default: `https://acme-v01.api.letsencrypt.org/directory`

## --to-time
   [Revoke](./Command-reference#revoke-certificate) all certificates which will expire before this time. The time is specified in milliseconds since the UNIX epoch (January 1, 1970 00:00:00 UTC). See also [--from-time](#--from-time).  
   Default: `9223372036854775807`

## --version, -v
   Show version of the PJAC.  

## --well-known-dir
   Directory to save challenge files to.  
   Default: `/var/acme_work_dir/well_known/`

:information_source: All challenge files must be accessible from internet via link:  
`http://${domain}/.well-known/acme-challenge/${token}`, where ${token} is the name of the challenge file and ${domain} is the domain name the challenge file corresponds to.

## --with-agreement-update
   Automatically agree to the latest Subscriber Agreement. Once in a while, the CA changes the Subscriber Agreement. Instead of manual updating (agreeing) to the latest Subscriber Agreement ([retrieve agreement URL](./Command-reference#get-agreement-url), read the agreement and [update the agreement](./Command-reference#update-agreement)) each time the agreement is changed, you can automate this process. This option can be used with all commands.  
Default: false

Don't set this parameter if you don't want to agree with stuff you didn't read, but be aware that a new Subscriber Agreement you didn't yet update (agree with) can break unattended operations.  

## --work-dir, -w
   Directory to save information about authorizations (`authorization_uri_list`) and about generated certificates
(`certificate_uri_list`) to. These files contain no sensitive information, but you have to store them for use with later operations.  
If `authorization_uri_list` is lost you need to perform [authorization](./Command-reference#authorize-domains) again and if `certificate_uri_list` is lost PJAC cannot [download certificates](./Command-reference#download-certificates) or check [expiration times](#--max-expiration-time) of previously generated certificates.  
Default: `/var/acme_work_dir/`
