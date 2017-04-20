* [add-email](#add-email)
* [authorize-domains](#authorize-domains)
* [deactivate-account](#deactivate-account)
* [deactivate-domain-authorization](#deactivate-domain-authorization)
* [download-certificates](#download-certificates)
* [download-challenges](#download-challenges)
* [generate-certificate](#generate-certificate)
* [get-agreement-url](#get-agreement-url)
* [register](#register)
* [renew-certificate](#renew-certificate)
* [revoke-certificate](#revoke-certificate)
* [update-agreement](#update-agreement)
* [verify-domains](#verify-domains)

## add-email
Add an e-mail address to your account or change the existing e-mail address on your account.  
Required options: [`--account-key`](./Option-reference#--account-key--a), [`--email`](./Option-reference#--email--e)

Example:
```
java -jar acme_client.jar --command add-email -a /path/to/account.key
  -e admin@example.com
```


## authorize-domains
Request authorization for the specified domains, i.e. request generation of new challenges and download them.  
Required options: [`--account-key`](./Option-reference#--account-key--a), [`--domain`](./Option-reference#--domain--d)  
Optional option: [`--challenge-type`](./Option-reference#--challenge-type), [`--work-dir`](./Option-reference#--work-dir--w), [`--well-known-dir`](./Option-reference#--well-known-dir), [`--dns-digests-dir`](./Option-reference#--dns-digests-dir), [`--one-dir-for-well-known`](./Option-reference#--one-dir-for-well-known)

During execution, PJAC stores information about the downloaded challenges in the file `/path/to/workdir/authorization_uri_list`. This information is used with subsequent operations that involve previously generated challenges: [deactivate-domain-authorization](#deactivate-domain-authorization), [download-challenges](#download-challenges) and [verify-domains](#verify-domains).

:information_source: Each domain name a certificate is requested for (i.e. the main domain name -aka common name- and alternative domain names) must be authorized and verified, otherwise generation of the certificate will fail. Hence, it's good practice to specify all domains which you use in the Certificate Signing Request (CSR) when executing this command.

:information_source: In case you already have valid authorizations for specific domains, new authorizations won't be generated but previously created (and already verified) challenges will be returned instead for those domains.

Example:  
```
java -jar acme_client.jar --command authorize-domains -a /path/to/account.key
  -w /path/to/workdir/ -d example.com -d www.example.com -d admin.example.com
  -d www.admin.example.com --well-known-dir /path/to/wellknown
  --one-dir-for-well-known
```


## deactivate-account
Deactivate the account associated with the specified user account key.  
Required option: [`--account-key`](./Option-reference#--account-key--a)

:bangbang: **WARNING**  
With Let's Encrypt, currently there is no way to reactivate your account. However, you can register again using the same (or a new) user account key. In that case, you won't be able perform operations on previously generated authorizations and/or certificates (deactivate, download, revoke etc) but you can always generate new authorizations and certificates. Except for rate limits, there is no limit on the number of accounts, authorizations and certificates you can create.

Example:  
```
java -jar acme_client.jar --command deactivate-account -a /path/to/account.key
```


## deactivate-domain-authorization
Deactivate all domain authorizations for all or specific domains. Useful if you want to remove/sell one or more domains.  
Required option: [`--account-key`](./Option-reference#--account-key--a)  
Optional option: [`--domain`](./Option-reference#--domain--d), [`--work-dir`](./Option-reference#--work-dir--w)  
Needs: `authorization_uri_list`

Examples:  
Deactivate all authorizations for all domains:
```
java -jar acme_client.jar --command deactivate-domain-authorization
  -a /path/to/account.key -w /path/to/workdir/  
```
Deactivate all authorizations for domains `admin.example.com` and `www.example.com`:
```
java -jar acme_client.jar --command deactivate-domain-authorization
  -a /path/to/account.key -w /path/to/workdir/ -d admin.example.com
  -d www.example.com
```


## download-certificates
Download previously generated certificates. By default, all existing certificates are downloaded, sorted ascending by expiration date (`cert_0.pem` being the most recent certificate). Use newest-only to download only the most recent certificate.  
Required option: [`--account-key`](./Option-reference#--account-key--a)  
Optional option: [`--newest-only`](./Option-reference#--newest-only), [`--work-dir`](./Option-reference#--work-dir--w)  
Needs: `certificate_uri_list`

Examples:  
Download most recent certificate:
```
java -jar acme_client.jar --command download-certificates -a /path/to/account.key
  -w /path/to/workdir/ --cert-dir /path/to/certdir/ --newest-only
```
Download all certificates sorted by expiration date:  
If this command downloads 5 certificates, `cert_0_pem` is the most recent and `cert_4_pem` the oldest certificate.
```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/
  --command download-certificates --cert-dir /path/to/certdir/
```


## download-challenges
Download challenges for previously generated authorizations.  
Required options: [`--account-key`](./Option-reference#--account-key--a)  
Optional options: [`--domain`](./Option-reference#--domain--d), [`--challenge-type`](./Option-reference#--challenge-type), [`--work-dir`](./Option-reference#--work-dir--w), [`--well-known-dir`](./Option-reference#--well-known-dir), [`--dns-digests-dir`](./Option-reference#--dns-digests-dir), [`--one-dir-for-well-known`](./Option-reference#--one-dir-for-well-known)  
Needs: `authorization_uri_list`

Examples:  
Download all HTTP01 challenges for all authorizations for all domains. The challenge for each domain will be placed in a corresponding directory, i.e.  
`/path/to/wellknown/${domain}/${challenge_token}`:
```
java -jar acme_client.jar --command download-challenges -a /path/to/account.key
  -w /path/to/workdir/ --well-known-dir /path/to/wellknown
```
Download all HTTP01 challenges for all authorizations for domains `example.com`, `www.example.com` and `admin.example.com`. Like in the previous example, the challenges for each domain will be placed in a corresponding directory, i.e.  
`/path/to/wellknown/${domain}/${challenge_token}`:
```
java -jar acme_client.jar --command download-challenges -a /path/to/account.key
  -w /path/to/workdir/ -d example.com -d www.example.com -d admin.example.com
  --well-known-dir /path/to/wellknown
```
Download all HTTP01 challenges for all authorizations for all domains and place them in one directory, i.e.  
`/path/to/wellknown/${challenge_token}`:
```
java -jar acme_client.jar --command download-challenges -a /path/to/account.key
  -w /path/to/workdir/ --well-known-dir /path/to/wellknown --one-dir-for-well-known
```
Download all DNS01 challenges for all authorizations for all domains:
```
java -jar acme_client.jar --command download-challenges -a /path/to/account.key
  -w /path/to/workdir/ --well-known-dir /path/to/wellknown --challenge-type DNS01
```


## generate-certificate
Generate a new certificate and download it.  
Required options: [`--account-key`](./Option-reference#--account-key--a), [`--csr`](./Option-reference#--csr--c)  
Optional option: [`--cert-dir`](./Option-reference#--cert-dir), [`--work-dir`](./Option-reference#--work-dir--w)

During execution, PJAC stores information about the generated certificates in the file `/path/to/workdir/certificate_uri_list`. This information is used with subsequent operations that involve previously generated certificates: [download-certificates](#download-certificates) and [revoke-certificate](#revoke-certificate).

Example:  
```
java -jar acme_client.jar --command generate-certificate -a /path/to/account.key
  -w /path/to/workdir/ --csr /path/to/example.com.csr --cert-dir /path/to/certdir/
```


## get-agreement-url
Returns the URL to the most recent Subscriber Agreement, written to the JSON object (before the status), i.e `{"agreement_url":"https://...","status":"ok"}`.  
Required options: [`--account-key`](./Option-reference#--account-key--a)

Example:  
```
java -jar acme_client.jar --command get-agreement-url -a /path/to/account.key
```


## register
Create a new account with [your CA](./Option-reference#--server-url--u) which will be associated with the specified user account key.  
Required option: [`--account-key`](./Option-reference#--account-key--a)  
Optional option: [`--email`](./Option-reference#--email--e)

Example:  
```
java -jar acme_client.jar --command register -a /path/to/account.key
  --email admin@example.com --with-agreement-update 
```


## renew-certificate
Generate a new certificate and download it, either for an existing CSR or a new CSR. Only generates a new certificate if your most recent certificate will expire within \<max-expiration-time\>, specified in milliseconds. By default it is set to 2592000000 (30 days).  
Required options: [`--account-key`](./Option-reference#--account-key--a), [`--csr`](./Option-reference#--csr--c)  
Optional options: [`--cert-dir`](./Option-reference#--cert-dir), [`--work-dir`](./Option-reference#--work-dir--w), [`--max-expiration-time`](./Option-reference#--max-expiration-time), [`--force`](./Option-reference#--force)

During execution, PJAC stores information about the generated certificates in the file `/path/to/workdir/certificate_uri_list`. This information is used with subsequent operations that involve previously generated certificates: [download-certificates](#download-certificates) and [revoke-certificate](#revoke-certificate).

:information_source: renew-certificate with option --force produces the same result as generate-certificate.

Examples:  
Generate a certificate only if all your existing certificates will be expired within 30 days (default):
```
java -jar acme_client.jar --command renew-certificate -a /path/to/account.key
  -w /path/to/workdir/ --cert-dir /path/to/certdir/ --csr /path/to/example.com.csr
```
Generate a certificate only if all your existing certificates will be expired within 10 days:
```
java -jar acme_client.jar --command renew-certificate -a /path/to/account.key
  -w /path/to/workdir/ --cert-dir /path/to/certdir/ --csr /path/to/example.com.csr
  --max-expiration-time 864000000 
```
Force to generate a new certificate:
```
java -jar acme_client.jar --command renew-certificate -a /path/to/account.key
  -w /root/workdir/ --cert-dir /path/to/certdir/ --csr /path/to/example.com.csr
  --force
```


## revoke-certificate
Revoke certificates. You can revoke either all your certificates or by time criteria. All certificates will be removed which are generated after \<from-time\> and which will be expired by \<to-time\>.  
Required option: [`--account-key`](./Option-reference#--account-key--a)  
Optional options: [`--from-time`](./Option-reference#--from-time), [`--to-time`](./Option-reference#--to-time), [`--work-dir`](./Option-reference#--work-dir--w)  
Needs: `certificate_uri_list`

Examples:  
Revoke all certificates:
```
java -jar acme_client.jar --command revoke-certificate -a /path/to/account.key
  -w /path/to/workdir/
```
Revoke certificates generated after `Mon Dec 05 2016 10:28:50`:
```
java -jar acme_client.jar --command revoke-certificate -a /path/to/account.key
  -w /path/to/workdir/ --from-time 1480933730000
```
Revoke certificates which will expire before `Sun Mar 05 2017 11:06:00`:
```
java -jar acme_client.jar --command revoke-certificate -a /path/to/account.key
  -w /path/to/workdir/ --to-time 1488711960000
```
Revoke certificates which are generated after `Mon Dec 05 2016 10:28:50` and will expire before `Sun Mar 05 2017 11:06:00`:
```
java -jar acme_client.jar --command revoke-certificate -a /path/to/account.key
  -w /path/to/workdir/ --from-time 1480933730000 --to-time 1488711960000
```


## update-agreement
Accept the Subscriber Agreement. If the option agreement-url is omitted you will automatically accept the most recent agreement.  
Required option: [`--account-key`](./Option-reference#--account-key--a)  
Optional option: [`--agreement-url`](./Option-reference#--agreement-url)

See also [--with-agreement-update](./Option-reference#--with-agreement-update).

Example:  
To agree to the latest Subscriber Agreement:
```
java -jar acme_client.jar --command update-agreement -a /path/to/account.key
```
To agree to a specific Subscriber Agreement:
```
java -jar acme_client.jar --command update-agreement -a /path/to/account.key
  --agreement-url "https://letsencrypt.org/documents/LE-SA-v1.1.1-August-1-2016.pdf"
```


## verify-domains
Verify authorization for specified domains. This command requests the CA to check the authorization of specified domains and, if authorization is expired, to renew it.  
Required option: [`--account-key`](./Option-reference#--account-key--a)  
Optional option: [`--domain`](./Option-reference#--domain--d), [`--work-dir`](./Option-reference#--work-dir--w)  
Needs: `authorization_uri_list`

:information_source: In case authorizations for specific domains are still valid ([authorize-domains](#authorize-domains) returned previously created and already verified challenges), challenge files for those domains won't be checked (retrieved from your webserver) by the CA.

Examples:  
Verify all domains for which authorization is requested:
```
java -jar acme_client.jar --command verify-domains -a /path/to/account.key
  -w /path/to/workdir/
```
Verify domains `example.com`, `www.example.com` and `admin.example.com`:
```
java -jar acme_client.jar --command verify-domains -a /path/to/account.key
  -w /path/to/workdir/ -d example.com -d www.example.com -d admin.example.com
```