### Introduction:
 - [Sandfly IDS](https://www.sandflysecurity.com/) is an agent-less intrusion detection and threat hunting tool built solely for Linux-based operating systems.
 - In a [previous lab](https://github.com/cfloquetprojects/homelab/wiki/Deploying-Sandfly-IDS-Server-on-Ubuntu-20.04-and-AL2) I have already discussed the installation of Sandfly on Ubuntu, and if you're curious they have a terrific [knowledge base site](https://support.sandflysecurity.com/support/home) to learn more about the product and implementation. 
 - Today we will be covering how to secure web-based access to our Sandfly server using internal certificates signed using our internal two-tier PKI infrastructure. 
   > 💡 If you're wondering what two-tier PKI is, or how to deploy it, I've covered this in a couple different wiki posts, which also have reference links to other great tutorials/guides as well. 

### Resources:

### Writing CSR Config File:
 - While it's possible to use prompts to manually configure a certificate signing request (.CSR) file, I've always thought it was easier to just have a static config (.CNF) file on hand that can be imported into the certificate request generation process using the `-config` flag on the `openssl` command. 

```
$ vi ubnt-sandfly01.cnf

[ req ]
default_bits       = 2048
distinguished_name = req_distinguished_name
req_extensions     = req_ext
prompt = no

[ req_distinguished_name ]
countryName                = <Country>
stateOrProvinceName        = <State>
localityName               = <City>
organizationName           = <Organization/Company Name>
commonName                 = <FQDN of Sandfly Server>

[ req_ext ]
subjectAltName = @alt_names
[alt_names]
DNS.1   = <FQDN of Sandfly Server>
```

### Generating RSA Key & Certificate Signing Request (CSR) on Sandfly Server:

$ openssl genrsa -out ubnt-sandfly01_private.key 2048

$ openssl req -new -key ubnt-sandfly01_private.key -out ubnt-sandfly01.csr -config ubnt-sandfly01.cnf



### submit CSR to subca and copy back the base64 encoded .cer file, as well as subca_pub.cer

$ openssl x509 -in ubnt-sandfly01_pub.cer -inform DER -out ubnt-sandfly01_pub.pem -outform PEM

$ openssl x509 -in YellowstoneRootCA.crt -out YellowstoneRootCA.pem

$ base64 ubnt-sandfly01.cer > ubnt-sandfly01.cer.txt

$ base64 subca_pub.cer > subca_pub.cer.txt

$ base64 ubnt-sandfly01_private.key > ubnt-sandfly01_private.key.txt

### convert all base64 encoded certificates into single line:

$ cat /home/sandfly/certs/ubnt-sandfly01_private.key.txt | tr -d '\n' > ubnt-sandfly01_private.key.txt.line

$ cat /home/sandfly/certs/ubnt-sandfly01.cer.txt | tr -d '\n' > ubnt-sandfly01.cer.txt.line

$ cat /home/sandfly/certs/subca_pub.cer.txt | tr -d '\n' > subca_pub.cer.txt.line
