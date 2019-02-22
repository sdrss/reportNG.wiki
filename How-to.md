### Report screenshots : 

Using org.testng.Reporter you have to : 

 `Reporter.log("Screenshot " +"<a href=\"myscreenshotFile.png\" /><p align=\"left\">Screenshot at " + new Date() + "</p>");`


### Report pretty Json : 
Using org.testng.Reporter you have to : 

 `Reporter.log("<div><textarea class=\"text\" rows=\"1\" hidden=\"true\">" + myJasonAsString+ "</textarea></div>" +
	     "<div id=\"output\" class=\"output\"></div>");`