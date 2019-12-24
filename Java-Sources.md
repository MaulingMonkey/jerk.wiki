# OpenJDK

* https://openjdk.java.net/install/
* `sudo apt-get install openjdk-8-jre` (Debian, Ubuntu)
* `su -c "yum install java-1.8.0-openjdk"` (Fedora, Oracle Linux, Red Hat)

Installation locations:
* C:\Program Files\Java\jdk-13.0.1\

Zip archives containing:
* openjdk-13.0.1_windows-x64_bin\jdk-13.0.1\bin\server\jvm.dll `(x64 only)`

# Oracle

* https://www.oracle.com/technetwork/java/javase/downloads/index.html

Zip archives:
* jdk-13.0.1_windows-x64_bin\jdk-13.0.1\bin\server\jvm.dll `(x64 only)`

# AdoptOpenJDK

* Untested by me
* https://adoptopenjdk.net/?variant=openjdk13&jvmVariant=hotspot
* https://adoptopenjdk.net/archive.html?variant=openjdk13&jvmVariant=hotspot

# Debian Packages

| arch      | JDK                                                               | JRE                                                                       | libjvm.so                         |
| --------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------- | --------------------------------- |
| x64       | https://packages.debian.org/stretch/amd64/openjdk-8-jdk/filelist  | https://packages.debian.org/stretch/amd64/openjdk-8-jre-headless/filelist | jre/lib/amd64/server/libjvm.so    |
| x86       | https://packages.debian.org/stretch/i386/openjdk-8-jdk/filelist   | https://packages.debian.org/stretch/i386/openjdk-8-jre-headless/filelist  | jre/lib/i386/server/libjvm.so     |
| arm64     | https://packages.debian.org/stretch/arm64/openjdk-8-jdk/filelist  | https://packages.debian.org/stretch/arm64/openjdk-8-jre-headless/filelist | jre/lib/aarch64/server/libjvm.so  |
| armel     | https://packages.debian.org/stretch/armel/openjdk-8-jdk/filelist  | https://packages.debian.org/stretch/armel/openjdk-8-jre-headless/filelist | jre/lib/arm/server/libjvm.so      |
| armhf     | https://packages.debian.org/stretch/armhf/openjdk-8-jdk/filelist  | https://packages.debian.org/stretch/armhf/openjdk-8-jre-headless/filelist | jre/lib/arm/client/libjvm.so      |
