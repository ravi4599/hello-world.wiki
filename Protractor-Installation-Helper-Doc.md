
**Step 1:  Install Node JS**

Node JS download: https://nodejs.org/en/ 

**Step 2:   Install Protractor**

1. First setup the proxy for the npm command installation by entering the commands below into cmd (*Make sure you enter your EID and password*)

**npm config set proxy "http://<EID>:<Passwd>@proxy.kdc.capitalone.com:8099"**

![](http://i67.tinypic.com/15wnk1i.jpg)

 

**npm config set "https-proxy http://<EID>:<Passwd>@proxy.kdc.capitalone.com:8099"**
![](http://i67.tinypic.com/1y7j3o.png)

 

2. Next open command prompt and run 

**npm install -g protractor**

![](http://i65.tinypic.com/wm11zl.png)
 

**npm install -g protractor-jasmine2-html-reporter**
![](http://i65.tinypic.com/24w7o01.png)
 


**Step 3:  Selenium Webdriver**

1. Run the below command in command prompt

**webdriver-manager update**

   ![](http://i65.tinypic.com/2prs6qe.png)

2. Navigate to below path. (AppData is hidden folder)

‘C:\Users\\<UserID>\\AppData\Roaming\npm\node_modules\protractor\node_modules\webdriver-manager\selenium’

![](http://i68.tinypic.com/dzuk2c.png)

3. Start webdriver-manager

**webdriver-manager start**

Selenium standalone server should be started and running in separate command prompt window.

![](http://i67.tinypic.com/35lu2bo.png)

If any error occurred, please follow the below steps.

1. Verify node_modules folder created under path 

‘C:\Users\<UserID>\AppData\Roaming\npm’

2. Navigate to webdriver-manager folder

‘C:\Users\\<UserID>\\AppData\Roaming\npm\node_modules\protractor\node_modules\webdriver-manager\selenium’

3. Download chrome driver and Selenium standalone server from the below Klink and copy the files to the above path.


**Step 4:  Clone Project from GIT**

Clone PortfolioTracker-UI-Regression Project from GIT repository. (Refer GIT helper doc)


**Step 5:  Install Editor **

Install **SubLime Text 3** Editor and open the project folder to view scripts.




**Installation Docs:**

**Klink - Selenium server, Chrome driver:**

https://knowledgelink.kdc.capitalone.com/kl/livelink.exe?func=ll&objid=1256193370&objAction=browse&sort=name&viewType=1

**Protractor installation document:**

**Klink**: https://pulse.kdc.capitalone.com/docs/DOC-126291

**PT Automation Framework**:

**GIT-HUB**: https://github.kdc.capitalone.com/PortfolioTracker/PortfolioTracker-UI-Regression


**Issues:**

1.	**webdriver-manager update** command will throw error, due to VM restrictions.
2.	Identify the path of Installed Protractor files, after installations.
3.	Selenium standalone server should be started in port: 5555, default port: 4444 will throw error on starting selenium server.








