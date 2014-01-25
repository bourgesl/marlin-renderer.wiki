How to use
==========
1. Download a marlin release: marlin-X.Y.jar (RenderingEngine only)
2. To use marlin, just edit your java command line to add the jar to your bootclasspath (append) and set the system property 'sun.java2d.renderer':

`java -Xbootclasspath/a:[path]/marlin-X.Y.jar`
`-Dsun.java2d.renderer=org.marlin.pisces.PiscesRenderingEngine ...`

Finally run your java application and you should see following logs (System.out or in log files):

`INFO: sun.java2d.renderer = org.marlin.pisces.PiscesRenderingEngine`
`INFO: PiscesRenderingEngine: sun.java2d.renderer.useThreadLocal = ...`
`INFO: PiscesRenderingEngine: sun.java2d.renderer.pixelsize = ...`

Enjoy!

Feedback and bug reports are welcome !

