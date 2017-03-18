Download the newest certificate which you have:

```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
--command download-certificates --cert-dir /path/to/cert/ --newest-only
```

Download all your certificate sorted by expiration date (for example cert_0.pem is the newest and cert_15.pem is the oldest):

```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
--command download-certificates --cert-dir /path/to/cert/
```

See other [example scenarios](https://github.com/porunov/acme_client/wiki/Example-scenarios)