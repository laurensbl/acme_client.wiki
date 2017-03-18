Create account without email:
```
java -jar acme_client.jar -a /path/to/account.key \
--command register
```

Create account with email:
```
java -jar acme_client.jar -a /path/to/account.key \
--command register -e admin@example.com
```

See other [example scenarios](https://github.com/porunov/acme_client/wiki/Example-scenarios)