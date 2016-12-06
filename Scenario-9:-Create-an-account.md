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