To get a URL of the newest agreement which you must agree.

```
java -jar acme_client.jar -a /root/account.key --log-dir /root/log/ \
--command get-agreement-url 
```

To agree with the agreement you should provide `--agreement-url` with the URL of the agreement which you agree.

```
java -jar acme_client.jar -a /root/account.key --log-dir /root/log/ \
--command update-agreement \
--agreement-url "https://letsencrypt.org/documents/LE-SA-v1.1.1-August-1-2016.pdf"
```

To automatically agree with the newest agreement you should skip `--agreement-url` parameter:

```
java -jar acme_client.jar -a /root/account.key --log-dir /root/log/ \
--command update-agreement
```

Also you can provide `--with-agreement-update` parameter with any of your commands. This parameter automatically will update agreement and then will execute the command you have provided. For example update agreement to the newest and then generate a new certificate:

```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
--command generate-certificate --csr /path/to/example.com.csr \
--cert-dir /path/to/cert/ --with-agreement-update
```

Also you can provide `--agreement-url` with `--with-agreement-update` parameter. For example:

```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
--command generate-certificate --csr /path/to/example.com.csr \
--cert-dir /path/to/cert/ --with-agreement-update \
--agreement-url "https://letsencrypt.org/documents/LE-SA-v1.1.1-August-1-2016.pdf"
```

See other [example scenarios](https://github.com/porunov/acme_client/wiki/Example-scenarios)