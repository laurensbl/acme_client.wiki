Download all `HTTP01` challenges for all your authorizations (domains). Challenges for different domains will be places in different folders (i.e. `/path/to/wellknown/${domain}/${challenge_token}`):

```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
--command download-challenges \
--well-known-dir /path/to/wellknown
```

Download all HTTP01 challenges for domains `example.com`, `www.example.com`, `admin.example.com`. Challenges for different domains will be places in different folders (i.e. /path/to/wellknown/${domain}/${challenge_token}):

```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
--command download-challenges -d example.com -d www.example.com -d admin.example.com \
--well-known-dir /path/to/wellknown
```

Download all `HTTP01` challenges for all your authorizations (domains) and place them into one dir (i.e. `/path/to/wellknown/${challenge_token}`)

```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
--command download-challenges \
--well-known-dir /path/to/wellknown --one-dir-for-well-known
```

Download all `DNS01` challenges for all your authorizations (domains).

```
java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
--command download-challenges \
--well-known-dir /path/to/wellknown --challenge-type DNS01
```

See other [example scenarios](https://github.com/porunov/acme_client/wiki/Example-scenarios)