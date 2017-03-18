Deactivate all authorizations for all domains:

```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
--command deactivate-domain-authorization
```

Deactivate all authorizations for domains `admin.example.com`, `www.example.com`:

```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
--command deactivate-domain-authorization -d admin.example.com -d www.example.com
```

See other [example scenarios](https://github.com/porunov/acme_client/wiki/Example-scenarios)