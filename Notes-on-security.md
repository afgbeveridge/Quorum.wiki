There are a few points worthy of consideration.

### Source validation
The base quorum software supports a simple form of request source validation. When enabled (which is the default), inbound and outbound requests include a custom header that has as its value a cryptographic hash of the senders host name. This is used for simple validation purposes. 

The configuration reference is [here](https://github.com/afgbeveridge/Quorum/wiki/Configuration-Reference).

### Authentication/Authorization
There is no authentication or authorization directly built into the quorum software, as it is expected to execute within a trusted environment. However, the type SimpleRequestValidator implements IRequestValidator, which is called before each request is executed.

SimpleRequestValidator includes a virtual method, ExamineAuthentication, which accepts a dictionary of 'directives' - in the case of an http quorum, all the http headers sent by a requester, therefore including an Authorization header (for example) and attendant password if given. There is no support for a 401 response from a quorum member, so authentication approaches must be understood when a request is dispatched.

If one were to employ basic authentication, then the quorum members logically must execute over TLS (SSL), which at this moment in time is only supported in the base http listener implementation. However, a number of configuration steps are required to make it operate successfully - see [here](https://github.com/afgbeveridge/Quorum/wiki/Configuring-SSL-for-use).