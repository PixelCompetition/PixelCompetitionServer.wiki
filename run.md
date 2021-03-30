## How to run

There are two different ways to start the server. (manual or with systemctl)

Depending on the intended use, choose the one that's right for you.

```
cd /opt/PixelCompetitionServer/src/dotnet/PixelCompetitionServer/PixelCompetitionServerApp
sudo -u pixel ./bin/Release/net5.0/linux-x64/PixelCompetitionServerApp
# or:
sudo -u pixel ./bin/Release/net5.0/linux-x64/PixelCompetitionServerApp Youtube.xml

# or:

systemctl start pixelcompetition
```