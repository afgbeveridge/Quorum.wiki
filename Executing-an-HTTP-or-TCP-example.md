## Overview
There is a simple console app in the main solution, that executes a quorum state machine and uses an HTTP or TCP communication sub system. It's very simple indeed, and you can supply one command line argument to switch between transports - either tcp or http can be used. 

It's primary use is for testing the basic quorum machinery and the installation of the Control Centre.

## Configuration
There are some app settings that are used to control behaviour. All except quorum.environment have default values.

See [here](https://github.com/afgbeveridge/Quorum/wiki/Configuration-Reference) for a full list.

You can edit quorum.environment in app.config with settings for your environment before building and running the console app. If you don't, the first time the QCC home page is accessed, it will send the machines configured in the QCC to each executing quorum member. This data is not cached, and until it is received, each executing quorum member will be in a 'pending configuration' state.

## HttpListener configuration
If you receive errors such as 503 or bad gateway when a quorum member attempts to contact another, it may be that you will need to 'open' the port to HttpListener use. 

The command below (executed as Admin) allows http traffic for my-PC on port 9999 from 'everyone'.

`netsh http add urlacl url=http://my-PC:9999/ user=everyone`

If you continue to encounter problems, ensure that the Windows firewall (or whatever firewall you are using) has port 9999 open. If you are using a secure protocol (https or tcps), configuration information is [here.](https://github.com/afgbeveridge/Quorum/wiki/Configuring-SSL-for-use)

If the communication sub system fails, it is possible for the quorum to enter a split brain state - which is not good :-)

## Executing
Just type _ConsoleQuorum http_ or _ConsoleQuorum tcp_ at a command line. The boot process enters the discovery state immediately, and if there are other neighbours, they will be absorbed into the quorum. If there is no master, an election occurs. Upon election results, a single member will be master, and any other neighbours will transition to a quiescent state.

Obviously, a more compelling test is to include at least two machines in the quorum. When the app is running, typing x <ENTER> will transition to the death state.

## Observe behaviour
If you have set up the control centre as per the previous step, navigating to the QCC web site home page should show at least your machine name as being in existence as a quorum member. If you are using the same transport type (http or tcp) for the console app and the web site, you should see the 'traffic light' relating to your machine name change from red to green.