Generate a certificate

```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
--command generate-certificate --csr /path/to/example.com.csr --cert-dir /path/to/cert/
```

See other [example scenarios](https://github.com/porunov/acme_client/wiki/Example-scenarios)