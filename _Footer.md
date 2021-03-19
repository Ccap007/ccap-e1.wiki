## For myself-


Automation Framework concept for dummy
--Wasted time on Selenium with intellij X only for enterprise version
--Eclipse seems to work with JUnit and Selenium so Ill tear my hair out with Java again

1. Installed Java and the JDK, set the Environment Variables, added to PATH.  Installed Eclipse then downloaded the JAR files for JUnit and Selenium added to PATH.  
2. In Eclipse, create a Workspace>Project>Package>Java Class, then write simple open browser test.  Convert project to a Maven project = POM.xml.  maven-compiler-plugin artifact, dependencies org.hamcrest, org.seleniumhq.selenium.  Configure Build Path to add external JARs for JUnit and Selenium.  
    * A class for Chrome and a class for FF?  Gots to set the tests agnostic to the browser so any can run on any.
    * Do something to organize and store data safely for scripts like a dotenv equivalent 
    * generate reports on tests run BASIC

3. TestNG dependency added helps with reporting, new project created instead of modifying. Eclipse Workspaces are gnarly.  Not sure how i should organize the various projects within the same repo, i dont want to have so many diff repos


