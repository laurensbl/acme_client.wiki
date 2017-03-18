## Get a certificate for domains: 
`example.com`, `www.example.com`, `admin.example.com`, `www.admin.example.com`

1. generate a private account key

  ```
  openssl genrsa -out account.key 2048
  ```
  
2. generate a private domain key
  
  ```
  openssl genrsa -out example.com.key 2048 
  ```
  
3. Configure openssl to use alternative names. If you have only one domain you should skip this section

  1. Copy `openssl.cnf` config to your custom location. For example on CentOS 7:
    
    ```
    cp /etc/pki/tls/openssl.cnf openssl.cnf
    ```
    
  2. Edit your `openssl.cnf` file and change next parameters (you should create your own `[alt_names]`). Add only alternative names to your `[alt_names]`, do not put your main domain (i.e. example.com) into your `[alt_names]`:
  
    ```
    [ req ]
    req_extensions = v3_req

    [ v3_req ]
    basicConstraints = CA:FALSE
    keyUsage = nonRepudiation, digitalSignature, keyEncipherment
    subjectAltName = @alt_names

    [ v3_ca ]
    subjectAltName = @alt_names

    [alt_names]
    DNS.1 = www.example.com
    DNS.2 = admin.example.com
    DNS.3 = www.admin.example.com
    ```

4. generate a csr (Certificate Signing Reques) based on the private domain key
  
  ```
  openssl req -new -key example.com.key -sha256 -nodes \
  -subj '/C=US/ST=Delaware/L=Wilmington/O=My company/OU=IT Department/CN=example.com/emailAddress=support@example.com' \
  -config openssl.cnf -outform PEM -out example.com.csr
  ```
    
5. register your account

  ```
  java -jar acme_client.jar -a /path/to/account.key --command register --with-agreement-update --email admin@example.com
  ```
  
6. authorize domains

  ```
  java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
  --command authorize-domains -d example.com -d www.example.com -d admin.example.com -d www.admin.example.com \
  --well-known-dir /path/to/wellknown --one-dir-for-well-known
  ```

7. Copy your files from /path/to/wellknown directory to your server so that they can be retrievable via the next link:
`http://${domain}/.well-known/acme-challenge/${token}` where `${token}` is a name of a file and `${domain}` is your domain name.<br>
For example you can use next technique:

   1. Crete directory for your server and subdirectories for wellknown files
    
     ```
     mkdir -p /tmp/public_html/.well-known/acme-challenge
     ```
  
   2. Enter your server directory
    
     ```
     cd /tmp/public_html
     ```
    
   3. Copy your wellknown files into your server location under `.well-known/acme-challenge/`:
  
     ```
     cp /path/to/wellknown/* /tmp/public_html/.well-known/acme-challenge/
     ```
  
   4. Run your server:
  
     ```
     $(command -v python2 || command -v python2.7 || command -v python2.6) -c \
     "import BaseHTTPServer, SimpleHTTPServer; \
     s = BaseHTTPServer.HTTPServer(('', 80), SimpleHTTPServer.SimpleHTTPRequestHandler); \
     s.serve_forever()"
     ```

8. verify domains

  ```
  java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
  --command verify-domains -d example.com -d www.example.com -d admin.example.com -d www.admin.example.com
  ```
  
9. generate certificates

  ```
  java -jar acme_client.jar -a /path/to/account.key -w /path/to/workdir/ \
  --command generate-certificate --csr /path/to/example.com.csr --cert-dir /path/to/cert/
  ```
  
10. Done. You should see next files in `/path/to/cert/` directory: `cert.pem`, `chain.pem`, `fullchain.pem`

See other [example scenarios](https://github.com/porunov/acme_client/wiki/Example-scenarios)