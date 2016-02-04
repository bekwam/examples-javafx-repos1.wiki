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

# examples-javafx-oldscores

Old Scores is an application that compares standardized test scores from before 1995 with those of today.  In 1995, the test scores were recentered to allow a better analysis.  This app has a screen "Scores" which lets you convert verbal and math scores.  Start the application using either the OldScoresApplication, OldScoresApplication1, or OldScoresApplication2 mains.  They all should be functionally equivalent.

The difference between the three apps lies in the implementation.  OldScoresApplication, stored in the oldscores package, is a plain FXML application.  OldScoresApplication1 (oldscores1 package) uses Google Guice for some basic wiring.  OldScoresApplication2 (oldscores2 package) continues with Google Guice and is a refactor of the data layer.

## OldScores App 

This is a plain JavaFX app with no framework dependencies.  The following UML shows a MainViewController being created by a Stage "OldScoresApplication".  There are several Dialogs that can be launched from MainViewController.  Each of these Dialogs are implemented as Stage / Scene pairs and make use of an FXML file and Controller.  The Controller, if needed, will use DAOs to provide data access.

Both DAOs are file-based.  SettingsDAO is an Active Record with a property read from a config file ".oldscores". RecenteredDAO returns sets of scores from a pair of JSON files deployed with the application.

![UML of Initial Old Scores Application](http://www.bekwam.com/images/Old%20Scores%20Class%20Model.png)

Functionally, the code works, but there are a few things to work in the sequence of refactors.  At the top of the list is the excessive coupling.  The blue lines between the View and Controller components and the model components (DAOs) indicate a needed relationship.  The black lines are relationships that exist just for passing a DAO object from where it's created (MainViewController), through view objects (like ScoresDialog), the the destination Controllers.  A future refactor will eliminate these uneeded relationships.

There is also a lot of duplicated code involved in the Dialog classes which all lazily initialize a Stage object with a Scene and FXML contents.