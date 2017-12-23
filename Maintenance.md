## **IMPORTANT**
You can find the code related to the maintenance phase in the master branch
_____________________________________________________________________________________________________________________

The goal of the maintenance phase is to correct the bugs and errors detected. As we didn't find any error nor failure in the testing phase, we only had to fix the problems found thanks to PMD, FindBugs and CheckStyle report.  

**_PMD REPORT_**

In the PMD report we only found errors in the classes Client, Server and Purchase Interface. The errors were related to nested conditional statements and some imports which were not needed. 

Report before maintenance:
![](https://github.com/Velaskus/CucumberEnterprise/blob/Resources/PMD-Before.png)

Report after maintenance:
![](https://github.com/Velaskus/CucumberEnterprise/blob/Resources/PMD-After.png)

As we can see all the errors detected in the PMD report have been fixed.