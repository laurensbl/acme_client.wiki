# Welcome to the acme_client wiki!

## Java ACME client application for fully manual certificate installation/management.
## Suitable if you have your own automation tools (ansible, puppet, chef, saltstack...) or you want to automate your certificate management (generate/renew/revoke...) by your own (with your own scripts/programs/crond jobs...).

This application is based on Java ACME library implementation:<br>
https://github.com/shred/acme4j<br>
If you need more options or your own implementation you can use that library.

## Supported functions:
1. Account creation  
2. Retrieve url of the newest agreement.  
3. Update agreement.  
4. Add email to existing account.  
5. Deactivate account.  
6. Authorize domains.  
7. Deactivate domain authorization for different domains.  
8. Download challenges (either HTTP or DNS).  
9. Verify domains  
10. Generate certificates  
11. Download certificate/certificates  
12. Revoke certificate/certificates  
13. Renew certificate  

All functions are separated, so you can execute them as needed.