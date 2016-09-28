Assume **you have already setup [docker-letsencrypt-nginx-proxy-companion](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion) correctly**:

Create a folder for Transmission
``` bash
sudo mkdir -p /opt/transmission
```

Create a Docker Container (Transmission 2.9.2 based on Debian:Stretch)
```bash
sudo docker run -it --name transmission -p 127.0.0.1:9091:9091 \
            -p 51413:51413/tcp -p 51413:51413/udp \
            -v /opt/transmission:/var/lib/transmission-daemon \
            -e "TR_PEX_ENABLED=false" \
            -e "TR_LPD_ENABLED=false" \
            -e "TR_DHT_ENABLED=false" \
            -e "TR_DOWNLOAD_DIR=/var/lib/transmission-daemon/downloads" \
            -e "TR_INCOMPLETE_DIR=/var/lib/transmission-daemon/incomplete" \
            -e "TR_INCOMPLETE_DIR_ENABLED=true" \
            -e "TRUSER=<Your Username for Auth>" \
            -e "TRPASSWD=<Your Passcode for Auth>" \
            -e "VIRTUAL_HOST=<your.host.name>" \
            -e "VIRTUAL_PORT=9091" \
            -e "LETSENCRYPT_HOST=<your.host.name>" \
            -e "LETSENCRYPT_EMAIL=your@email" \
            -d coeusite/docker-transmission
```
**Remember to change your domain (VIRTUAL_HOST & LETSENCRYPT_HOST), your email (LETSENCRYPT_EMAIL), auth username (TRUSER) and auth passcode (TRPASSWD).**

Remember to open firewalld ports：
``` bash
sudo firewall-cmd --add-port=51413/tcp --add-port=51413/udp --permanent
sudo firewall-cmd --reload
```

Then you should be able to connect to your WebUI by [https://your.host.name](https://your.host.name).

*Optional:* You can install [Transmission Web Control](https://github.com/ronggang/transmission-web-control) by:
```bash
sudo docker exec transmission /root/install-tr-web-control.sh
```

*Optional:* You can use systemd to start it at boot:
``` bash
sudo tee /etc/systemd/system/docker@.service <<-'EOF'
[Unit]
Description=General systemd service profile for one docker container
Requires=docker.service
After=docker.service

[Service]
Restart=always
ExecStart=/usr/bin/docker start -a %i
ExecStop=/usr/bin/docker stop -t 2 %i

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl enable docker@transmission
```