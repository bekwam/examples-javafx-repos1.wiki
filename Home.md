This is a collection of JavaFX examples for demonstration purposes.  For presentations on the concepts in this code, visit the [Bekwam Blog](http://bekwam.blogspot.com/).

# examples-javafx-dynamic

If you're working on a small app, the component model is probably not that significant.  The component model is the grouping of binary code into something that's deployable.  Almost always, this is a JAR of class files.  The smaller app will use a single JAR containing all of the binary code for the project.

But as a project grows larger, the component model becomes more important.  You may share code from different deployables -- say a desktop JAR with a web services WAR -- and need to factor common classes into a shared JAR.  Your desktop application may need to split to support different build profiles, say Java 7 versus Java 8.  Finally, you may simply need more flexibility in moving different software parts in and out of a deployment.

examples-javafx-dynamic addresses the latter need by allowing you to dynamically construct your application at deployment time.  Rather than having the program refer explicitly to the different software components, a runtime scheme will seek out components, loading them if they are available.  This works for code packaged together in a single JAR or for code spread among different JARs.

See [Dynamic Modules](http://bekwam.blogspot.com/2015/02/dynamic-fx-application-modules-part-1.html) for a more detailed description with screenshots and diagrams.

## Code Structure

examples-javafx-dynamic consists of the following Maven projects

1. examples-javafx-dynamic - The main entry point to the application; responsible for building the system at runtime
2. examples-javafx-dynamic-framework - Code shared between the main and individual components
3. examples-javafx-dynamic-subapp_a, _b, _c - Three sample components that are built independently and loaded at runtime
4. examples-javafx-parent - Parent that factors dependencies and builds all related projects
