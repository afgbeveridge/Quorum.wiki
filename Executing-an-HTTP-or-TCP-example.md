## Overview
There is a simple console app in the main solution, that executes a quorum state machine and uses an HTTP or TCP communication sub system. It's very simple indeed, and you can supply one command line argument to switch between transports - either tcp or http can be used. 

It's primary use is for testing the basic quorum machinery and the installation of the Control Centre.

## Configuration
There are some app settings that are used to control behaviour. All except quorum.environment have default values.
* _quorum.environment_ - a comma separated list of all host names that form the quorum 'net'. No default.
* _quorum.listenerPort_ - the port the console app will be active on. Default 9999.
* _quorum.machine.strength_ - the notable 'quality' of self. Can be Compute, IO or Memory. Default is Compute.
* _quorum.discoveryPeriodMs_ - the period of neighbour discovery, used to validate the state of the quorum. Default is 15000.
* _quorum.responseLimit_ - the expected maximum response time (in ms) to a query across the quorum. Default 2000

## HttpListener configuration
If you receive errors such as 503 or bad gateway when a quorum member attempts to contact another, it may be that you will need to 'open' the port to HttpListener use. The command below (executed as Admin) allows http traffic for my-PC on port 9999 from 'everyone'.

netsh http add urlacl url=http://my-PC:9999/ user=everyone

If the communication sub system fails, it is possible for the quorum to enter a split brain state - which is not good :-)

## Executing
Just type _ConsoleQuorum http_ or _ConsoleQuorum tcp_ at a command line. The boot process enters the discovery state immediately, and if there are other neighbours, they will be absorbed into the quorum. If there is no master, an election occurs. Upon election results, a single member will be master, and any other neighbours will transition to a quiescent state.

Obviously, a more compelling test is to include at least two machines in the quorum. When the app is running, typing x <ENTER> will transition to the death state.
