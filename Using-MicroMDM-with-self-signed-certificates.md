MicroMDM uses [Let's Encrypt](https://letsencrypt.org/) to acquire and renew certificates for the MDM server. Doing so reduces a lot of the difficulties with getting started with MDM, like getting a TLS cert or adding anchor certificates for enrollment and DEP. However some users would like to run MicroMDM behind a firewall, or use self-signed certificates. This page will explain how to do so. 

## Creating and using a self-signed certificate

Don't use `localhost` or any IP address for the certificate. Rather you'll need to use the same domain that you specified in the `-server-url` parameter to the server.

To generate your self-signed cert execute this OpenSSL one-liner (replacing the `DNSNAME=`) with your domain name:

```
 DNSNAME=mdm.example.org;  (cat /etc/ssl/openssl.cnf ; printf "\n[SAN]\nsubjectAltName=DNS:$DNSNAME\n") | openssl req -new -newkey rsa:2048 -days 365 -nodes -x509 -sha256 -keyout server.key -out server.crt -subj "/CN=$DNSNAME" -reqexts SAN -extensions SAN -config /dev/stdin
```

The output should look like:

```
Generating a 2048 bit RSA private key
...............+++
.........................+++
writing new private key to 'server.key'
-----
```

In short this generates an X.509 key-pair using a 2048-bit RSA key, SHA-256 signing algorithm as well as generating the SAN extensions for the certificate. If your openssl distribution is older, or has changed the location of the default `openssl.cnf` this command may fail. We hope to integrate this functionality in the future. See the tracking issue [#104](https://github.com/micromdm/micromdm/issues/104).

After this command has run successfully you should have two new files: a `server.key` and a `server.crt` file. These are the PEM-encoded private and public keys.

## Local testing & DNS

_Note_, for local testing you probably want to add the hostname to your hosts file if you don't have DNS configured:

```
sudo sh -c 'echo "127.0.0.1 mdm.acme.co\n" >> /etc/hosts'
```

## Using the new certificate

Once your certificate and private key are created, you can pass them to `micromdm serve`:

```
# Note the -tls-cert and tls-key flags at the bottom
sudo ./micromdm serve \
	-api-key MySuperSecretKey \
	-apns-cert apns.pem \
	-apns-key apns.key \
	-tls \
	-server-url https://mdm.example.org/ \
	-filerepo ./repo \
	-tls-cert server.crt \
	-tls-key server.key
```

## Not running as root

The default HTTP ports are 443 and 80 (privileged ports) and the default database location is in `/var/db/micromdm` (also likely privileged). MicroMDM can change the port numbers and database location to be able to run without being root. Combing this with the self-signed certificate invocation looks like this:

```
# Note the -http-addr, -redir-addr, and -config-path flags at the bottom
./micromdm serve \
	-api-key MySuperSecretKey \
	-apns-cert apns.pem \
	-apns-key apns.key \
	-tls \
	-server-url https://mdm.example.org/ \
	-filerepo ./repo \
	-tls-cert server.crt \
	-tls-key server.key \
	-http-addr :8443 \
	-redir-addr :8080 \
	-config-path /path/to/my/config
```

## DEP anchor certificate

TBD