This is a collection of JavaFX examples for demonstration purposes.  Currently (June 17, 2015), there's only a single example, the Old Scores application, but the parent project will allow additional applications to be added. For presentations on the concepts in this code, visit the [Bekwam Blog](http://bekwam.blogspot.com/).

# examples-javafx-oldscores

Old Scores is an application that compares standardized test scores from before 1995 with those of today.  In 1995, the test scores were recentered to allow a better analysis.  This app has a screen "Scores" which lets you convert verbal and math scores.  Start the application using either the OldScoresApplication, OldScoresApplication1, or OldScoresApplication2 mains.  They all should be functionally equivalent.

The difference between the three apps lies in the implementation.  OldScoresApplication, stored in the oldscores package, is a plain FXML application.  OldScoresApplication1 (oldscores1 package) uses Google Guice for some basic wiring.  OldScoresApplication2 (oldscores2 package) continues with Google Guice and is a refactor of the data layer.

## OldScores App 

This is a plain JavaFX app with no framework dependencies.  The following UML shows a MainViewController being created by a Stage "OldScoresApplication".  There are several Dialogs that can be launched from MainViewController.  Each of these Dialogs are implemented as Stage / Scene pairs and make use of an FXML file and Controller.  The Controller, if needed, will use DAOs to provide data access.

Both DAOs are file-based.  SettingsDAO is an Active Record with a property read from a config file ".oldscores". RecenteredDAO returns sets of scores from a pair of JSON files deployed with the application.

![UML of Initial Old Scores Application](http://www.bekwam.com/images/Old%20Scores%20Class%20Model.png)

Functionally, the code works, but there are a few things to work in the sequence of refactors.  At the top of the list is the excessive coupling.  The blue lines between the View and Controller components and the model components (DAOs) indicate a needed relationship.  The black lines are relationships that exist just for passing a DAO object from where it's created (MainViewController), through view objects (like ScoresDialog), the the destination Controllers.  A future refactor will eliminate these uneeded relationships.

There is also a lot of duplicated code involved in the Dialog classes which all lazily initialize a Stage object with a Scene and FXML contents.