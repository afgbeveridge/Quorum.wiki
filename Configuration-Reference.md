Reasonable defaults are provided for all configuration items except quorum.environment.

### General
* _quorum.environment_ - comma separated list of machine names that form the quorum. No default.
* _quorum.listenerPort_ - the TCP port on which quorum members communicate. Default 9999.
* _quorum.secureListenerPort_ - the TCP port on which secure communications occur. Default is 8999.
* _quorum.machine.strength_ - the relative strength of an individual machine. Can be Compute, IO or Memory. Default Compute.
* _quorum.discoveryPeriodMs_ - the time in milliseconds for each member to wait until checking the quorum state. Default is 30000.
* _quorum.responseLimit_ - the maximum time in milliseconds for a quorum member to respond to a query. Default 5000.
* _quorum.transport_ - the transport mechanism to be used - either http or tcp. Default http.
* _quorum.minimalLogLevel_ - log verbosity control. Levels supported Debug, Info, Warn and Error. Default is Debug.

### TCP specific
* _quorum.tcp.backlogSize_ - the number of pending requests allowed. Default 5.
* _quorum.tcp.frameSizeSpecificationLength_ - the number of bytes used in inbound requests to hold the length of that request. The standard default is 6.
* _quorum.tcp.connectionTimeout_ - the maximum time in milliseconds to wait for a TCP connection 'handshake'. Default 1000.

### Windows Service specific
* _quorum.workerTypeAssembly_ - the assembly that contains a worker implementation for the Windows service to use. No default.

### Security
* _quorum.customHeader_ - the value of the http/tcp header to be emitted. The default is X-QuorumMember, with a value of the unique node id of the node sending the request
* _quorum.emitCustomHeader_ - if true, insert the custom header in each outbound request, and expect its presence in any inbound request. Default is true.
* _quorum.maxPayloadLength_ - the maximum size, in bytes, of a request that can be accepted. Default is 4096.
* _quorum.encryptedTransportRequired_ - if true, require that channels enforce transport level encryption. Default is false.
* _quorum.byPassCertificateValidation_ - if true, disable normal certificate validation procedures. This setting may be useful for debugging, but is not recommended for production use. Default is false.