Generate a certificate only if all your existing certificates will be expired after 30 days:

```
java -jar acme_client.jar -a /path/to/account.key -w /root/workdir/ \
--command renew-certificate --cert-dir /path/to/cert/ --csr /path/to/example.com.csr
```

Generate a certificate only if all your existing certificates will be expired after 10 days:

```
java -jar acme_client.jar -a /path/to/account.key -w /root/workdir/ \
--command renew-certificate --cert-dir /path/to/cert/ --csr /path/to/example.com.csr
--max-expiration-time 864000000 
```

Force to generate a new certificate:

```
java -jar acme_client.jar -a /path/to/account.key -w /root/workdir/ \
--command renew-certificate --cert-dir /path/to/cert/ --csr /path/to/example.com.csr
--force
```

See other [example scenarios](https://github.com/porunov/acme_client/wiki/Example-scenarios)