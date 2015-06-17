This is a collection of JavaFX examples for demonstration purposes.  Currently (June 17, 2015), there's only a single example, the Old Scores application, but the parent project will allow additional applications to be added. For presentations on the concepts in this code, visit the [Bekwam Blog](http://bekwam.blogspot.com/).

# examples-javafx-oldscores

Old Scores is an application that compares standardized test scores from before 1995 with those of today.  In 1995, the test scores were recentered to allow a better analysis.  This app has a screen "Scores" which lets you convert verbal and math scores.  Start the application using either the OldScoresApplication, OldScoresApplication1, or OldScoresApplication2 mains.  They all should be functionally equivalent.

The difference between the three apps lies in the implementation.  OldScoresApplication, stored in the oldscores package, is a plain FXML application.  OldScoresApplication1 (oldscores1 package) uses Google Guice for some basic wiring.  OldScoresApplication2 (oldscores2 package) continues with Google Guice and is a refactor of the data layer.




