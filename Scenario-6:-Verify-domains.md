Verify all your domains which you have authorized:

```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
--command verify-domains
```

Verify domains `example.com`, `www.example.com`, `admin.example.com`:
```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
--command verify-domains -d example.com -d www.example.com -d admin.example.com
```

See other [example scenarios](https://github.com/porunov/acme_client/wiki/Example-scenarios)