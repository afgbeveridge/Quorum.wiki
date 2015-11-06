## Overview
There is a simple console app in the main solution, that executes a quorum state machine and relies on an HTTP communication sub system. It's very simple indeed, and uses the basic HttpListener to support external state reception.

## Configuration
There are some app settings that are used to control behaviour. All except quorum.environment have default values.
* _quorum.environment_ - a comma separated list of all host names that form the quorum 'net'. No default.
* _quorum.http.listenerPort_ - the port the HttpListener should be active on. Default 9999.
* _quorum.machine.strength_ - the notable 'quality' of self. Can be Compute, IO or Memory. Default is Compute.
* _quorum.discoveryPeriodMs_ - the period of neighbour discovery, used to validate the state of the quorum. Default is 10000.
* _quorum.http.responseLimit_ - the expected maximum response time (in ms) to a query across the quorum. Default 2000

## HttpListener configuration
If you receive errors such as 503 or bad gateway when a quorum member attempts to contact another, it may be that you will need to 'open' the port to HttpListener use. The command below (executed as Admin) allows http traffic for my-PC on port 9999 from 'everyone'.

netsh http add urlacl url=http://my-PC:9999/ user=everyone

If the communication sub system fails, it is possible for the quorum to enter a split brain state - which is not good :-)

## Executing
Just type ConsoleQuorum at a command line. The boot process enters the discovery state immediately, and if there are other neighbours, they will be absorbed into the quorum. If there is no master, an election occurs. Upon election results, a single member will be master, and any other neighbours will transition to a quiescent state.

Obviously, a more compelling test is to include at least two machines in the quorum. When the app is running, typing x <ENTER> will transition to the death state.