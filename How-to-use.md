Supported Java versions
=======================

Marlin has been tested so far on Oracle JDK 7 & 8, OpenJDK 7 & 8 on Windows 8.1 (32b / 64b jvm), Linux 64b and macOS X 10.9 (64b). It does not to work on JDK 6 (end of life).
If you test it on other platforms (e.g. ppc, 32b OS) or other JDK vendors let us if/know how it works.

How to use (basic)
==================
1. Download a marlin release: marlin-X.Y.jar (RenderingEngine only)
2. To use marlin, just edit your java command line to add the jar to your bootclasspath (append) and set the system property 'sun.java2d.renderer':

`java -Xbootclasspath/a:[path]/marlin-X.Y.jar`
`-Dsun.java2d.renderer=org.marlin.pisces.PiscesRenderingEngine ...`

Finally run your java application and you should see following logs (System.out or in log files):

`INFO: sun.java2d.renderer = org.marlin.pisces.PiscesRenderingEngine`
`INFO: PiscesRenderingEngine: sun.java2d.renderer.useThreadLocal = ...`
`INFO: PiscesRenderingEngine: sun.java2d.renderer.pixelsize = ...`

Getting out every last ounce of performance 
===========================================

The above usage of the Marlin renderer plugs into the JDK using well supported mechanism. 
However, it is possible to get a bit more performance by replacing some JDK own classes with optimized versions contained in the `marlin-X.Y-sun-java2d.jar` file. 
This can be done by adding the following extra parameter to the Java startup options:

`java -Xbootclasspath/p:[path]/marlin-X.Y.sun-java2d.jar`

There is however a catch, according to the Oracle documentation using the "bootclasspath:p" option [violates](http://docs.oracle.com/javase/7/docs/technotes/tools/windows/java.html) the Oracle binary license agreement, as such, the above should be used only for experimental purposes.
The above applies to the Oracle JDK, at the time of writing it is not clear if it may apply to OpenJDK as well, or not.



Enjoy!

Feedback and bug reports are welcome !

