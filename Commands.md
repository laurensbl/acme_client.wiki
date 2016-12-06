Every time you run acme_client you must set the parameter command parameter `--command`.<br>
Optional parameters for all commands are: `--log-dir`, `--log-level`, `--server-url`, `--with-agreement-update`, `--agreement-url`.<br>
For most of your commands you should specify working directory for your account (`--work-dir`) but you can left it by default.<br>
Every command returns a JSON object which always contains either `"status":"ok"` or `"status":"error"` and sometimes an additional information. You should check your log file if you get `"status":"error"`.

## Commands:

1. `register` - create a new account.<br>
    Requires parameters: `--account-key` <br>
    Optional parameters: `--email`

2. `get-agreement-url` - return a JSON object with `agreement_ur` key where value is the most up to date agreement. You must accept agreement if you want to use a service.<br> This command include `agreement_url` into JSON response (I.e. `{"status":"ok", "agreement_url":"https://..."}`).<br>
    Requires parameters: `--account-key`

3. `update-agreement` - accept agreement. If you do not specify `--agreement-url` you will automatically agree with the newest agreement.<br>
    Requires parameters: `--account-key`<br>
    Optional parameters: `--agreement-url`

4. `add-email` - add email to your account (some providers can recover your email if you lose your account private key).<br>
    Requires parameters: `--account-key`, `--email`

5. `deactivate-account` - deactivate your account<br>
    Requires parameters: `--account-key`

6. `authorize-domains`  authorize specified domains. You must specify all domains which you use in CSR (i.e. main domain and alternative domain names).<br> If you get `"status":"error"` this command may include domains which were not authorized (`"failed_domains":["example.com", "blog.example.com"]`). You can see  the reason in your log file.<br>
    Requires parameters: `--account-key`, `--domain`<br>
    Optional parameters: `--challenge-type`

7. `deactivate-domain-authorization` - deactive domain authorization for specific domain address (or for all if not specified) if you want to remove/sell your domain addresses.<br> If you get `"status":"error"` this command may include domains which were not deactivated (`"failed_domains":["example.com", "blog.example.com"]`). You can see  the reason in your log file.<br>
    Requires parameters: `--account-key`<br>
    Optional parameters: `--domain`<br>
    Must have a file in working dir: `authorization_uri_list`

8. `download-challenges` - Download challenges from your authorizations.<br> If you get `"status":"error"` this command may include authorizations' locations from which challenges wasn't been downloaded (`"failed_authorizations_to_download":["https://...", "https://..."]`). You can see  the reason in your log file.<br>
    Requires parameters: `--account-key`<br>
    Optional parameters: `--domain`, `--challenge-type`<br>
    Must have file in working dir: `authorization_uri_list`

9. `verify-domains` - Check your challenges and verify your domains.<br> If you get `"status":"error"` this command may include domains which were not verified (`"failed_domains":["example.com", "blog.example.com"]`). You can see  the reason in your log file.<br>
    Requires parameters: `--account-key`<br>
    Optional parameters: `--domain`<br>
    Must have a file in working dir: `authorization_uri_list`

10. `generate-certificate` - Generate new certificate.<br>
     Requires parameters: `--account-key`, `--csr`<br>
     Optional parameters: `--cert-dir`

11. `download-certificate` - Download your certificates which you have created earlier. If you specify `--newest-only` then you will download only newest certificate. Without that parameter you will download all certificates sorted by expiration date (i.e. `cert_0.pem` is the newest and `cert_15.pem` is the oldest).<br>
     Requires parameters: `--account-key`<br>
     Optional parameters: `--newest-only`<br>
     Must have a file in working dir: `certificate_uri_list`

12. `revoke-certificate` - revoke certificates. You can revoke either all your certificates or by time criteria. All certificates will be removed which are started after `--from-time` and which will be expired till `--to-time`. These parameters are written as GMT milliseconds.<br> If you get `"status":"error"` this command may include certificates' locations which were not revoked (`"failed_certificates":["https://...", "https://..."]`). You can see  the reason in your log file.<br>
     Requires parameters: `--account-key`<br>
     Optional parameters: `--from-time`, `--to-time`<br>
     Must have a file in working dir: `certificate_uri_list`

13. `renew-certificate` - Renew certificate either for existing CSR or for new CSR. Will create a new certificate only if all your certificates will expire after `--max-expiration-time`. `--max-expiration-time` is a time written in milliseconds (By default it is 2592000000 which is equal to 30 days).<br>
     Requires parameters: `--account-key`, `--csr`<br>
     Optional parameters: `--cert-dir`, `--max-expiration-time`, `--force`

See [Example scenarios](https://github.com/porunov/acme_client/wiki/Example-scenarios) to know how to use these commands.