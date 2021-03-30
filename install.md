## How to install
To use the PixelCompetitionServer clone the repository and install the required dotnet dependencies.

After that, you are able to [build](../build) the application.

### Commands to run

```bash
apt update
apt install -y apt-transport-https fail2ban git ffmpeg nftables
wget https://packages.microsoft.com/config/debian/10/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
apt install ./packages-microsoft-prod.deb
rm ./packages-microsoft-prod.deb
apt update
apt install -y dotnet-sdk-5.0 aspnetcore-runtime-5.0
git clone https://github.com/PixelCompetition/PixelCompetitionServer.git /opt/PixelCompetitionServer
useradd pixel
chown -R pixel:pixel /opt/PixelCompetitionServer
```

### Create these files

/etc/systemd/system/pixelcompetition.service 
```
[Unit]
Description=PixelCompetition Server
After=network.target

[Service]
Type=simple
User=pixel
WorkingDirectory=/opt/PixelCompetitionServer/src/dotnet/PixelCompetitionServer/PixelCompetitionServerApp

ExecStartPre=-/usr/bin/rm -fR /opt/PixelCompetitionServer/target
ExecStartPre=/usr/bin/cp -R /opt/PixelCompetitionServer/src/dotnet/PixelCompetitionServer/PixelCompetitionServerApp/bin/Release/net5.0/linux-x64 /opt/PixelCompetitionServer/target

ExecStart=/opt/PixelCompetitionServer/target/PixelCompetitionServerApp Youtube.xml
Restart=on-failure
# Other restart options: always, on-abort, etc
TimeoutSec=15

# For a user service that you want to enable and start automatically, use `default.target`
# For system level services, use `multi-user.target`
[Install]
WantedBy=multi-user.target
```

/etc/nftables.conf
```
#!/usr/sbin/nft -f

flush ruleset

table inet filter {
        chain input {
                policy drop;
                iif lo accept;
                type filter hook input priority 0;
                icmp type {echo-reply, echo-request} accept;
                icmpv6 type {echo-reply, echo-request, nd-neighbor-solicit, nd-neighbor-advert, parameter-problem} accept;
                tcp dport ssh accept;
                tcp dport 2342 ct state new limit rate 10/second burst 20 packets accept;
                ct state established,related accept;
        }
        chain forward {
                policy drop;
                ct state established,related accept;
                type filter hook forward priority 0;
        }
        chain output {
                policy accept;
                type filter hook output priority 0;
        }
}
```


