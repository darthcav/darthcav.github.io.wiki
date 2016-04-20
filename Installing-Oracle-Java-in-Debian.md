## Introduction

Many Java applications work more efficiently taking advantage of the capabilities of the Oracle Linux distribution. Some Linux distributions like Debian do not support **RPM** packages. Fortunately, Debian provides an utility to convert the RPM package to a `.deb` package.

What follows is partially extracted from: [JavaPackage](https://wiki.debian.org/JavaPackage).

## Dependencies

First of all you need to add the `contrib` component to: `/etc/apt/sources.list`. 

+ Install as **root** the packages:

  ```console
  # aptitude install libgl1-mesa-glx libxslt1.1 libxtst6 libxxf86vm1 java-package
  ```
+ [Download the desired Java JDK/JRE binary distribution](http://www.oracle.com/technetwork/java/javase/downloads). Choose the `*.tar.gz` archives or self-extracting archives for the correct system architecture, do not choose the RPM.  The license agreement needs to be accepted before the download. There are some scripts to download that automatically, but Oracle keeps changing the cookie name, thus the scripts become obsolete very quickly.
+ Execute as non-root user the following command:

  ```console
  $ fakeroot make-jpkg jdk-8u66-linux-x64.tar.gz
  ```
+ Install the newly created package as root:

  ```console
  # dpkg -i oracle-java8-jdk_8u66_amd64.deb
  ```

The appropriate java binary will automatically be in the `PATH` by the `/usr/bin/java` alternative symlink. You can test your running Java version with the command:
```console
$ java -version
```

If that does not work, you can use the update alternatives commands:
```console
# update-alternatives --auto java
```
or:
```console
# update-alternatives --config java
# update-alternatives --config javac
```
