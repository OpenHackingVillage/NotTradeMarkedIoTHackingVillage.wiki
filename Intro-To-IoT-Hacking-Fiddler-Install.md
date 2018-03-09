# Fiddler Installation

1. Install prerequisites
```bash
apt-get install dirmngr
```
2. Install Mono Keys
```bash
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
```
3. Add Mono repository
```bash
echo "deb http://download.mono-project.com/repo/debian stable-raspbianstretch main" | sudo tee /etc/apt/sources.list.d/mono-official-stable.list
```

4. Update apt
```bash
apt-get update
```

5. Install Mono
```bash
apt-get install mono-complete
```

6. Change Directory into Desktop
```bash
cd /home/pi/Desktop
```

7. Make directory for fiddler
```bash
mkdir fiddler
```

8. Change Directory into fiddler
```bash
cd fiddler
```

9. Download Fiddler for Linux
```bash
wget http://telerik-fiddler.s3.amazonaws.com/fiddler/fiddler-linux.zip
```

10. Unzip Fiddler
```bash
unzip fiddler-linux.zip
```
