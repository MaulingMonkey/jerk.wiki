# Windows

I've tested and currently recommend installing [AdoptOpenJDK 13](https://adoptopenjdk.net/releases.html?variant=openjdk13&jvmVariant=hotspot), since it has easy-to-access 32-bit and 64-bit installers, which makes it easy to install matching versions for use with 32-bit and 64-bit Rust builds.  I've specifically tested:
* [OpenJDK13U-jdk_x86-32_windows_hotspot_13.0.1_9.msi](https://github.com/AdoptOpenJDK/openjdk13-binaries/releases/download/jdk-13.0.1%2B9/OpenJDK13U-jdk_x86-32_windows_hotspot_13.0.1_9.msi)
* [OpenJDK13U-jdk_x64_windows_hotspot_13.0.1_9.msi](https://github.com/AdoptOpenJDK/openjdk13-binaries/releases/download/jdk-13.0.1%2B9/OpenJDK13U-jdk_x64_windows_hotspot_13.0.1_9.msi)

Feel free to try other versions - I may have mucked up the search paths for older JDKs, so that's a "use at your own risk" kind of thing, but I'll welcome any bug reports for them.

# Linux

Use your package manager.  I've tested:

```sh
sudo apt-get install openjdk-8-jdk
sudo apt-get install openjdk-8-jre-headless
```

Again, bug reports welcome.

# Off the beaten trail

If you're using a version of Java I haven't tried, `jerk` might not automatically find it.  Just set the `JAVA_HOME` env var appropriately.  Also [send me a bug report](https://github.com/MaulingMonkey/jerk/issues/new) if you installed it to a default location, so I can add it to the discovery list.