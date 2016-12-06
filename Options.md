All available options:
```
--account-key, -a
   Your private key for account.
--agreement-url
   Url for agreement
--cert-dir
   Directory where generated certificates will be downloaded
   Default: /var/acme_work_dir/cert/
--challenge-type
   Challenge type (supported: HTTP01, DNS01. Default: HTTP01)
   Default: HTTP01
--command
   Command to execute. Command can be on of the next commands: register,
   get-agreement-url, update-agreement, add-email, deactivate-account, authorize-domains,
   deactivate-domain-authorization, download-challenges, verify-domains,
   generate-certificate,download-certificate, revoke-certificate, renew-certificate. 
   Read below 'Main commands' section to know how to use these commands.
--csr, -c
   CSR file.
--dns-digests-dir
   Directory to place dns digest files
   Default: /var/acme_work_dir/dns_digests/
--domain, -d
   Domain addresses. Can be any count till providers limits (I.e.
   Letsencrypt has 100 domains limit for one certificate).
--email, -e
   Email address to retrieve an account if you lost your private key (If it
   is supported by your provider)
--force
   Force renewal if you don't want to check expiration time before renew.
   Works the same as 'generate-certificate' command
   Default: false
--from-time
   When you revoke your certificates you can set this option. It means that
   all certificates which are started from this date will be revoked (date in
   milliseconds GMT.)
   Default: -9223372036854775808
--help
   Show help.
   Default: false
--log-dir
   Directory for log files
   Default: /var/log/acme/
--log-level
   Log level. Can be one of the next: 'OFF' - without logs; 'ERROR' - only
   errors; 'WARN' - errors and warnings; 'INFO' - errors, warnings, information;
   'DEBUG' - errors, warnings, information, debug; 'TRACE' - errors, warnings,
   information, debug, trace;
   Default: WARN
--max-expiration-time
   Set expiration time in milliseconds. A certificate will be renewed only
   when your existed certificates will expire after max-expiration-time. By
   default it is 2592000000 milliseconds which is equal to 30 days. It means that
   when you call 'renew-certificate' command it will be renewed only if your
   certificate will expire in 30 days.
   Default: 2592000000
--newest-only
   If you want to download only the newest certificate you can use this
   parameter. Otherwise you will download all your certificates.
   Default: false
--one-dir-for-well-known
   By default well-known files will be placed separately for each domain (in
   different directories). Set this parameter if you want to generate all challenges
   in the same directory.
   Default: false
--server-url, -u
   Acme api URL. You can use debug api for example
   Default: https://acme-v01.api.letsencrypt.org/directory
--to-time
   When you revoke your certificates you can set this option. It means that
   all certificates which will expire till this date will be revoked (date in
   milliseconds GMT.)
   Default: 9223372036854775807
--well-known-dir
   Directory to place well-known files. All your well-known files must be
   accessible via link: http://${domain}/.well-known/acme-challenge/${token} where
   ${token} is a name of a file and ${domain} is your domain name
   Default: /var/acme_work_dir/well_known/
--with-agreement-update
   Automatically updates agreement to the newest. Some times provider can
   change an agreement and you should update the agreement link manually. (I.e. get
   an agreement url, read an agreement, update an agreement). If you want to
   automate this process you can use this parameter with each command you are using.
   You shouldn't use this parameter if you are not agree with a new agreement or
   if you use different commands very often.
   Default: false
--work-dir, -w
   Working directory to place authorization information and certificates
   information (i.e. files 'authorization_uri_list' and 'certificate_uri_list'). This
   files are public but you have to keep them safe to not lose them. Otherwise you
   have to contact your provider to recover your lost certificates (Or create new
   ones).
   Default: /var/acme_work_dir/
```

See [Commands](https://github.com/porunov/acme_client/wiki/Commands) to know how to use commands