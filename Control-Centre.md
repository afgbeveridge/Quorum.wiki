# Overview
The quorum control centre (qcc) is a simple MVC web app that allows you to:
* See in real time the state of the quorum
* Configure the quorum for local use
* Probe the network to see what machines might be quorum available

# Configuration page
Before you can use the qcc, you should configure it with some minor details. Note that the qcc web app uses local storage only for configuration, so this must be available in your browser for this to execute correctly.

Required configuration is:

* The desired transport mechanism - either http or tcp
* List of comma separated names of machines that will be part of the quorum
* The port all quorum machines will be listening on
* The time-out for querying any member of the quorum

Pressing 'Shallow scan' examines the local network and inserts a comma separated list of machine names as discovered. This _does_ not necessarily mean they are quorum capable.

An example view is:
![](https://github.com/afgbeveridge/Quorum/blob/master/Wiki/Configuration-Example.PNG)

# Home page
This is the main monitor page for the quorum. Here you can see what machines are configured to be a part of the quorum, what their status is, their machine details and history of events handled. A simple traffic light system is used to indicate the status of a machine, as in:
* red - not contactable or not quorum capable
* amber - part of the quorum, but not the master quorum member
* green - the quorum master

Changed opacity of a view row is used to indicate if the machine is even reachable. If it is, then the row is fully visible, else it is displayed with a css opacity of 0.6.

An example view is:
![](https://github.com/afgbeveridge/Quorum/blob/master/Wiki/Home-Page-Example.PNG)

# Probe network 
It is possible to probe the network using the qcc. There are three stages, as below:

Start the probe - this is the initial view:
![](https://github.com/afgbeveridge/Quorum/blob/master/Wiki/Probe-Start-Example.PNG)

Once, complete, all discovered machines will be displayed:
![](https://github.com/afgbeveridge/Quorum/blob/master/Wiki/Probe-Done-Example.PNG)

If the "query discovered machines" button is pressed, all discovered machines will be interrogated and the results could be similar to:
![](https://github.com/afgbeveridge/Quorum/blob/master/Wiki/Probe-Query-Done-Example.PNG)
