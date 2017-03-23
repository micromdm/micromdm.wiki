MicroMDM uses https://letsencrypt.org/ to acquire and renew certificates for the MDM server. Doing so reduces a lot of the difficulties with getting started with MDM, like getting a TLS cert or adding anchor certificates for enrollment and DEP. However some users would like to run micromdm behind a firewall, or use self signed certificates. This page will explain how to do so. 

WIP: tracking issue [#104](https://github.com/micromdm/micromdm/issues/104)

Create a new certificate. Don't use localhost, but use the same domain as you specified in -server-url.
_Note_, for local testing, you might want to add the hostname to your hosts file if you don't have DNS configured:
```
sudo echo "127.0.0.1 mdm.acme.co" >> /etc/hosts
```

or for macOS:
```
sudo sh -c 'echo "127.0.0.1 mdm.acme.co\n" >> /etc/hosts'
```

Then generate your self-signed cert (for now you must do this yourself):
```
openssl genrsa -out server.key 2048
openssl rsa -in server.key -out server.key
openssl req -sha256 -new -key server.key -out server.csr -subj "/CN=mdm.acme.co"
openssl x509 -req -sha256 -days 365 -in server.csr -signkey server.key -out server.crt
rm -f server.csr
```

Once your certificate and private key are created, you can pass them to `micromdm serve`
```
# note: you still need to pass the -apns flags here
sudo micromdm serve -tls-cert=/path/to/server.crt -tls-key=/path/to/server.key
```