## How to build
If the [installation](../install) is done, you should be able to build the PixelCompetitionServer application.

After that, there are some ways to [run](../run) it.

### Commands to run
```
cd /opt/PixelCompetitionServer
sudo -u pixel git pull

cd /opt/PixelCompetitionServer/src/dotnet/PixelCompetitionServer
systemctl stop pixelcompetition.service
rm -r /opt/PixelCompetitionServer/src/dotnet/PixelCompetitionServer/PixelCompetitionServerLib/bin/Release
rm -r /opt/PixelCompetitionServer/src/dotnet/PixelCompetitionServer/PixelCompetitionServerApp/bin/Release

sudo -u pixel dotnet publish -c Release -r linux-x64 --no-self-contained
```

Try to [run](../run) the server :)