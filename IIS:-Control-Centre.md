It is recommended that you execute the control centre as a separate web site within IIS. 

To do this:

* Set up a new web site using the IIS manager, ensuring the app pool is in integrated mode and using the .NET 4.0 CLR. 
* Bind it to a port of your choice, as the control centre only operates under http currently

Let's say you bind it to port 8085; navigate to the site at http://localhost:8085/. If you have set up the site correctly, you'll be told you need to set up configuration, and redirected to the configuration page.

(A guide to control centre operation is [here](https://github.com/afgbeveridge/Quorum/wiki/Control-Centre).

Assuming you are happy with the defaults (http transport and so on), enter the name of your own machine (must be the name, and not the IP address). If preferred, press the 'Shallow scan' button, and all reachable machine names will be inserted into the text box.

Navigate back to the Home page, and the page should display correctly.

