Supported Java versions
=======================

Marlin has been tested so far on:
- Oracle JDK 6 to 10: see [builds](http://jdk.java.net/)
- OpenJDK 6 to 10 (+ jdk-dev)
- Azul Zulu 7 - 9 = OpenJDK builds available for Windows, Linux & MacOS: see [zulu.org](http://zulu.org/)

Tested OS:
- Windows 10 (64bits)
- Linux 64bits (Ubuntu 16.04)
- MacOS X 64bits

If you test it on other platforms (e.g. ppc, 32b OS) or other JDK vendors, let us know how it works.

How to use (basic)
==================
* For JDK 6 to 8:
1. Download a Marlin release: marlin-X.Y.jar (RenderingEngine only)
2. To use Marlin, just edit your java command line to add the marlin jar to the bootclasspath (append) and set the system property 'sun.java2d.renderer':

java -Xbootclasspath/a:[path]/marlin-X.Y.jar -Dsun.java2d.renderer=org.marlin.pisces.MarlinRenderingEngine ...


* For JDK 9+:
1. Download a jdk9+ marlin release: marlin-X.Y-OpenJDK9.jar (RenderingEngine only)
2. To use Marlin, just edit your java command line to add the marlin jar to the patch-module:

java --patch-module java.desktop=[path]/marlin-X.Y-Unsafe-OpenJDK9.jar ...


**If your application is a web server (hundred threads), consider setting also the system property 'sun.java2d.renderer.useThreadLocal' to false: see [Tuning-options](./Tuning-options)**

Finally run your java application and you should see following logs (System.out or in log files):
```
INFO: ===============================================================================
INFO: Marlin software rasterizer           = ENABLED
INFO: Version                              = [marlin-X.Y]
INFO: sun.java2d.renderer                  = org.marlin.pisces.MarlinRenderingEngine
...
```

Getting out every last ounce of performance 
===========================================

The above usage of the Marlin renderer plugs into the JDK 8 using a well supported mechanism. 
However, it is possible to get a bit more performance by replacing some JDK own classes with optimized versions contained in the `marlin-X.Y-sun-java2d.jar` file. 
This can be done by adding the following extra parameter to the Java startup options:

java -Xbootclasspath/p:[path]/marlin-X.Y.sun-java2d.jar

There is however a catch, according to the Oracle documentation using the "bootclasspath:p" option [violates](http://docs.oracle.com/javase/7/docs/technotes/tools/windows/java.html) the Oracle binary license agreement, as such, the above should be used only for experimental purposes.
The above applies to the Oracle JDK ONLY, as it does not apply to OpenJDK (GPL2 license).


Enjoy!

Feedback and bug reports are welcome !