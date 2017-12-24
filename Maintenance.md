## **IMPORTANT**
_You can find the code related to the maintenance phase in the master branch_
_____________________________________________________________________________________________________________________

The goal of the maintenance phase is to correct the bugs and errors detected. As we didn't find any error nor failure in the testing phase, we only had to fix the problems found thanks to PMD, FindBugs and CheckStyle report.  

**_PMD REPORT_**

In the PMD report we only found errors in the classes Client, Server and Purchase Interface. The errors were related to nested conditional statements and some imports which were not needed. 

Report before maintenance:

![](https://github.com/Velaskus/CucumberEnterprise/blob/Resources/PMD-Before.png)

Report after maintenance:

![](https://github.com/Velaskus/CucumberEnterprise/blob/Resources/PMD-After.png)

As we can see all the errors detected in the PMD report have been fixed.





**_CHECKSTYLE REPORT_**

In the Checkstyle report we have found errors in all the classes of our projects. As there were so many errors, it's not possible to review each one. 

General report before maintenance:

![](https://github.com/Velaskus/CucumberEnterprise/blob/Resources/CheckStyle-Before.png)


General report after maintenance: 

![](https://github.com/Velaskus/CucumberEnterprise/blob/Resources/CheckStyle-After.png)


In the following part of the report we can see the number of errors in each class before the maintenance: 

![](https://github.com/Velaskus/CucumberEnterprise/blob/Resources/CS-Before.png)


After the maintenance, we have fixed 411 errors:

![](https://github.com/Velaskus/CucumberEnterprise/blob/Resources/CS-After.png)

**_FINDBUGS REPORT_**

In the FindBugs report we have found errors in just 4 classes of the project: Album, BrokerDB, Song and User.

![](https://github.com/Velaskus/CucumberEnterprise/blob/Resources/FindBugs1-Before.png)

As we can see in the following image, the errors in User, Album and Song are mainly based on the implementation of the method equals(), as there exists one in the super class Object it have to be also overriden, this also happens with the method HashCode() that implies other error so we have to implement it.

Report before maintenance:

![](https://github.com/Velaskus/CucumberEnterprise/blob/Resources/FindBugs2-Before.png)

There was also 2 errors in BrokerDB, one related to an useless variable, solved just deleting it.

Report after maintenance:

![](https://github.com/Velaskus/CucumberEnterprise/blob/Resources/FindBugs-After.png)

