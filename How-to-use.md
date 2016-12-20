Supported Java versions
=======================

Marlin has been tested so far on:
- Oracle JDK 1.6, 1.7 & 1.8
- OpenJDK 1.6, 1.7 & 1.8
- Azul Zulu 7.x & 8.x = OpenJDK builds available for Windows, Linux & MacOS (see http://zulu.org/download/)

Tested OS:
- Windows 8.1 (32bits / 64bits)
- Linux 64bits (ubuntu & fedora)
- MacOS X 10.9 64bits

If you test it on other platforms (e.g. ppc, 32b OS) or other JDK vendors, let us know how it works.

How to use (basic)
==================
1. Download a marlin release: marlin-X.Y.jar (RenderingEngine only)
2. To use marlin, just edit your java command line to add the jar to the bootclasspath (append) and set the system property 'sun.java2d.renderer':

java -Xbootclasspath/a:[path]/marlin-X.Y.jar -Dsun.java2d.renderer=org.marlin.pisces.MarlinRenderingEngine ...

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

The above usage of the Marlin renderer plugs into the JDK using a well supported mechanism. 
However, it is possible to get a bit more performance by replacing some JDK own classes with optimized versions contained in the `marlin-X.Y-sun-java2d.jar` file. 
This can be done by adding the following extra parameter to the Java startup options:

java -Xbootclasspath/p:[path]/marlin-X.Y.sun-java2d.jar

There is however a catch, according to the Oracle documentation using the "bootclasspath:p" option [violates](http://docs.oracle.com/javase/7/docs/technotes/tools/windows/java.html) the Oracle binary license agreement, as such, the above should be used only for experimental purposes.
The above applies to the Oracle JDK only, as it does not apply to OpenJDK (GPLv2 license).


Enjoy!

Feedback and bug reports are welcome !