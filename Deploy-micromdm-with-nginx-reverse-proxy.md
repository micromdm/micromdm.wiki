Sometimes we need to deploy micromdm behind a firewall. There is a document discussed [Using-MicroMDM-with-self-signed-certificates](https://github.com/micromdm/micromdm/wiki/Using-MicroMDM-with-self-signed-certificates). This article would explain how to deploy micromdm using nginx reverse proxy.

## Disable https for micromdm

Following the [doc](https://github.com/micromdm/micromdm/blob/v1.11.0/docs/user-guide/quickstart.md#up-and-running-with-micromdm), You can set `-tls=false` to disable https. `=` can not be ignored for boolean flag. You also can set enviroment variable `MICROMDM_TLS=false`. Those flags have corresponding enviroment variables.

## Enviroment variables

You can put all those enviroment variables into a configuration file, `mdm.conf`.
```text
MICROMDM_SERVER_URL=https://mdm.example.org/micromdm/
MICROMDM_API_KEY=MySecretAPIKey
MICROMDM_TLS=false
MICROMDM_HTTP_ADDR=http://mdm.acme.co
MICROMDM_HTTP_PROXY_HEADERS=true
MICROMDM_WEBHOOK_URL=http://mdm-webhook.acme.co
MICROMDM_HTTP_HOMEPAGE=false
```
`MICROMDM_SERVER_URL=https://mdm.example.org/micromdm/` is published to internet with Let's Encrypted certificates, which will also be used to communicate to Apple. `MICROMDM_HTTP_ADDR=http://mdm.acme.co` is micromdm startup url. If you want `mdmctl` to access micromdm, you should tell micromdm `MICROMDM_HTTP_ADDR` instead of `MICROMDM_SERVER_URL`. More enviroment variable detail see [here](https://github.com/micromdm/micromdm/blob/v1.11.0/cmd/micromdm/serve.go#L105).

## Run micromdm as service

Then you start micromdm following the wiki, [Running MicroMDM as a Service](https://github.com/micromdm/micromdm/wiki/Running-MicroMDM-as-a-Service).

You should create `micromdm.service` and put it `/etc/systemd/system/`.

```text
[Unit]
Description=MicroMDM MDM Server
Documentation=https://github.com/micromdm/micromdm
After=network.target

[Service]
EnvironmentFile=/etc/micromdm/mdm.conf
ExecStart=/usr/local/bin/micromdm serve
Restart=on-failure
RestartSec=20s

[Install]
WantedBy=multi-user.target
```
You should run `systemctl daemon-reload` after you editing `micromdm.service`.

See system logs by using:

```bash
journalctl -u micromdm.service -f
```

## nginx configuration

Setting nginx configuraiton with proxy configuration and let's encrypt certification.

```text
 listen       443 ssl http2;
 #listen       [::]:443;
 server_name  mdm.example.org;
 #root         /usr/share/nginx/html;

ssl_certificate /etc/letsencrypt/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/privkey.pem;

 # Load configuration files for the default server block.
 include /etc/nginx/default.d/*.conf;


 location /micromdm/ {
 	proxy_pass       http://mdm.acme.co/;
 	proxy_set_header Host      $host;
 	proxy_set_header X-Real-IP $remote_addr;
 	proxy_set_header REMOTE_HOST $remote_addr;
 	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}


```

Don't forget the forwad slash `/` at the end of `http://mdm.acme.co/`.

## The enrollment endpoint

You should change your enrollment endpoint in `enroll.mobileconfig` as `MICROMDM_SERVER_URL` by following this [doc](https://github.com/micromdm/micromdm/blob/v1.11.0/docs/user-guide/enrolling-devices.md#a-custom-enrollment-endpoint).

```xml
        <key>CheckInURL</key>
        <string>https://mdm.example.org/micromdm/checkin</string>
        <key>ServerURL</key>
        <string>https://mdm.example.org/micromdm/connect</string>
```

Reference

http://nginx.org/en/docs/http/ngx_http_core_module.html#location

https://timleland.com/how-to-run-a-linux-program-on-startup/

https://askubuntu.com/questions/864722/where-is-journalctl-data-stored

https://unix.stackexchange.com/questions/225401/how-to-see-full-log-from-systemctl-status-service

https://www.freedesktop.org/software/systemd/man/journald.conf.html#

https://serverfault.com/questions/413397/how-to-set-environment-variable-in-systemd-service/910655#910655

https://github.com/micromdm/micromdm/wiki/Running-MicroMDM-as-a-Service
