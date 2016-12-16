Basic usage:

```
java -jar acme_client.jar --command <command> [options]
```

#### ! Warning !
By default acme_client uses Letsencrypt's production server. I.e.:<br>
`https://acme-v01.api.letsencrypt.org/directory`

If you want to test the client then use a test server:<br>
`--server-url https://acme-staging.api.letsencrypt.org/directory`

If you use Letsencrypt's production server for testing you can reach limits which are set by Letsencrypt (or your ACME provider).

See [Example scenarios](https://github.com/porunov/acme_client/wiki/Example-scenarios) to see basic usage examples.

See [Options](https://github.com/porunov/acme_client/wiki/Options) and [Commands](https://github.com/porunov/acme_client/wiki/Commands) to know how to use it properly