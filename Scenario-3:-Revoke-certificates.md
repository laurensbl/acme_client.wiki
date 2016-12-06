Revoke all your certificates:

```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
---command revoke-certificate 
```

Revoke certificates which is started after `Mon Dec 05 2016 10:28:50`

```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
---command revoke-certificate \
--from-time 1480933730000
```

Revoke certificates which will expire till `Sun Mar 05 2017 11:06:00`

```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
---command revoke-certificate \
--to-time 1488711960000
```

Revoke certificates which is started after `Mon Dec 05 2016 10:28:50` and which will expire till `Sun Mar 05 2017 11:06:00`

```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
---command revoke-certificate \
--from-time 1480933730000 --to-time 1488711960000
```

See other [example scenarios](https://github.com/porunov/acme_client/wiki/Example-scenarios)