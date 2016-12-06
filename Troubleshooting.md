If you see one of the next exceptions in your log file then you must add a provider's certificate to your Java (Only last versions of Java 8 have Letsencrypt's certificate):

1)

```
Caused by: javax.net.ssl.SSLHandshakeException: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
```

2)

```
Caused by: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
```

3)

```
Caused by: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
```

See how to add your provider's certificate to your Java: http://magicmonster.com/kb/prg/java/ssl/pkix_path_building_failed.html