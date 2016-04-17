# Framework Description

The Scouting App is built upon several frameworks so it has many layers.  First the app code is run by Tomcat.  The app's configuration files that tell Tomcat and Spring what to do are located in `/web/WEB-INF/`.  First Tomcat loads `web.xml` which describes the various servlet controllers to load and where to map them.  Because the app uses Spring `web.xml` loads a Spring loader class instead of the controller itself.  Next we have a series of xml files that Spring uses to configure the servlets describes in `web.xml`.  They follow the name scheme `[Name of servlet]-servlet.xml`.  These tell spring which package the controller class to be used for the servlet is located.  There is also `applicationContext.xml` which holds application wide configurations.  These files also describe dependencies that Spring needs to fill.  

When then app is build the continence of the `/web` become the servlet's root directory and anything outside of the WEB-INF directory will be severed like a normal web server.  All of the application's CSS and JavaScript is stored here as well `index.jsp` and `includes.jsp`.  `includes.jsp` contains all of the CSS and JavaScript includes that all of the pages need and included at the top of all other pages.  The directory `/web/WEB-INF/pages` contains jsp pages that are server by the scouting app's code not web server.

The Scouting App's Java code is contain in `/src`.  The `controller` package's sub packages contain the controller code that dictates that the app does when certain pages are loaded. 
 - `ScheduleController.java` handles the pages having to do with the schedule.
 - `MatchController.java` handles the match entry page and page that lists the matches entered.  
 - `TeamsController.java` handles the pages for listing all of teams, editing the team tags, and searching the teams.
 - `IOController.java` handles importing and exporting app data.
 - `AnalyticsController.java` handles generating scouting reports.

The classes with in the `service` package handles interfaces with the database and are broken up by database table.
`AnalyticsReportGenerator.java` in the `analytics` package handles generating scouting reports.

The classes in the `model` package are used to hold the data.  All of them except `AnalyticsReport.java` mirror the data in one row of their receptive database table.

The classes in the `mapper` package are used to map data retrieved form the database and map it to the respective model class.

The classes in the `wrapper` package are used to pass data to the jsp pages.