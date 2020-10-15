key points in the POM
These are the key sections I have identified. Curiously enough, I did not see any packaging attribute in the xml file


project xmlns="http://maven.apache.org/POM/4.0.0"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd"
	
modelVersion>4.0.0</modelVersion
	groupId>edu.studio</groupId
	artifactId>maven-demo</artifactId
	version>0.0.1-SNAPSHOT</version
   groupId>org.junit.jupiter</groupId
            artifactId>junit-jupiter</artifactId
          
       

"Expand the project to view the directory structure and files within"
![](https://i.imgur.com/2a4uHdD.png)
It's very formatted and there's a lot of folders for the maven project standard format, so I guess for bigger projects, this makes navigation much easier than it not being standard. 


After running Maven clean, I got this output:


[INFO] Scanning for projects...
[INFO] 
[INFO] -----------------------< edu.studio:maven-demo >------------------------
[INFO] Building maven-demo 0.0.1-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-demo ---
[INFO] Deleting E:\downloads\software studio git\sample-maven-project\target
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  0.187 s
[INFO] Finished at: 2020-10-15T14:51:52-04:00
[INFO] ------------------------------------------------------------------------

It seems that the takeaway of this clean operation was to the line "Deleting E:\downloads\software studio git\sample-maven-project\target." This file was deleted to clean up unnecessary files in the target directory.