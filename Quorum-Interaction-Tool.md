The Quorum c# solution contains a project that builds the quorum interaction tool (QIT).

The QIT provides a console app that accepts simple commands to interact with any existing quorum and its members. To use the QIT, you must ensure that the file _quorum.config.json_ contains a quorum JSON configuration document. 

It's easy to get a valid document by going to the quorum control centre, the Configuration page, and pressing the Export button. That will display the current configuration, which can be copied and pasted into quorum.config.json.

Type QIT followed by ENTER to see a list of available commands. An example use would be:

`QIT query`

which queries the current quorum members defined in quorum.config.json. 

All results are emitted to the console as a JSON document, with a property called _Result_, which contains any execution actions output, and a _Success_ property, which is true if the invocation succeeded, otherwise false. Success in this instance means the utility was invoked with acceptable options, not necessarily that the actual quorum action succeeded.

Additionally, if the utility rejected the request, then the exit code of the console app will be 1; otherwise, 0.