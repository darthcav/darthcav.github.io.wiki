## Dependencies

+ Install the package `jpackage`
+ Download manually the JDK from Oracle. The license agreement needs to be accepted before the download. There are some scripts to download that automatically, but Oracle keeps changing the cookie name, thus the scripts become obsolete very quickly. Make sure that you download the file `*.tar.gz` for the correct system architecture.
+ Install dependencies
```bash
$ apt-get install libxslt1.1 libpango1.0-0 libxxf86vm1 \
  libavcodec53 libavformat53 libgtk2.0-0 \
  libxtst6 libgl1-mesa-glx  
```
+ Execute as non-root user the following command:
```bash
$ fakeroot make-jpkg jdk-7u51-linux-x64.tar.gz
```
+ Install the newly created package as root:
```bash
$ dpkg -i oracle-j2sdk1.7_1.7.0+update51_amd64.deb
```
+ Update Java version with the commands
```bash
$ update-alternatives --config java
$ update-alternatives --config javac
```
