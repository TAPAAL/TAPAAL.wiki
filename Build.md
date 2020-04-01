TAPAAL offers two ways to build the source, using make or gradle.

To build / run tapaal during development we recommend using the new gradle build scripts. Most IDEs understands and integrates this into the gui.

To run gradle from commandline use the bootstrap scripts included in VCS, (gradlew for unix, gradlew.bat for Windows).
Remember to set JAVA_HOME to point to the location of your JDK.

List of commands (see gradlew tasks --all for all)
  * run - build and run the source
  * build - build the source
  * test - run unit tests
  * jar - make a jar file
  * assemble - make a release build

**For official builds please ONLY use the makefiles using "make release"**
