### Welcome to the AutomationFramework wiki!

You will need Maven2 to Build and Install, Eclipse (or other Editor) for Developing and making changes to the framework.

Download 
Maven https://maven.apache.org
Eclipse http://www.eclipse.org
<br/>
Add Maven bin Directory to PATH Environment variable, this will make maven commands accessible from anywhere in the system<br/>

Now Start Eclipse and In the Package Explorer Right Click -> Import -> Projects from Git<br/>
Select Clone URI, Click Next<br/>
URI : https://github.com/aryasindhu/AutomationFramework.git<br/>
Rest of the Fields will be automatically Filled, Refer Screenshot<br/>
![Check Out Page](http://i64.tinypic.com/3148ql0.png)<br/>

Click Next->Next->Next->Next-> Finish <br/>

Go to Package Explorer after it finishes checking out <br/>
Now Right Click on pom.xml inside AutomationFramework -> Run As -> Maven Build (there will be two maven build, click on the second maven build)<br/>
In the goals field add : clean package install eclipse:eclipse<br/>

![Maven Build Install](http://i63.tinypic.com/fd8tg1.jpg)
<br/>

Go To eclipse package explorer, Right click on AutomationFramework, click Refresh.

All Set Now, Happy Coding.

If any issues, please comment here.
