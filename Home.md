#### Welcome to the saml-service-provider wiki!

### SSO
Single sign-on (SSO) is an authentication process that allows a user to access multiple applications with one set of login credentials.

#### SSO advantages:
* Eliminates credentials, reauthentication and help desk requests.
* Improves compliance and security capabilities.
* Provides detailed user access reporting.


### SAML
Security Assertion Markup Language (SAML) is an XML-based framework for authentication and authorization between two entities: a Service Provider and an Identity Provider. The Service Provider agrees to trust the Identity Provider to authenticate users. In return, the Identity provider generates an authentication assertion, which indicates that a user has been authenticated.

SAML is a standard single sign-on (SSO) format. Authentication information is exchanged through digitally signed XML documents. It's a complex single sign-on (SSO) implementation that enables seamless authentication, mostly between businesses and enterprises.

With SAML, you don't have to worry about typing in authentication credentials or remembering and resetting passwords.

### Benefits of SAML Authentication
#### Standardization
* SAML is a standard format that allows seamless interoperability between applications, independent of implementation. It takes away the common problems associated with vendor and platform-specific architecture and implementation.

#### Improved User Experience
* Users can access multiple applications by signing in just once, without additional authentication, allowing for a faster and better experience at each application. This eliminates password issues such as reset and recovery.

#### Increased Security
* Security is a key aspect of software development, and when it comes to enterprise applications, it is extremely important. SAML provides a single point of authentication, which happens at a secure identity provider. Then, SAML transfers the identity to service providers. This form of authentication ensures that credentials don't leave the firewall boundary.

#### Loose Coupling of Directories
* SAML doesn't require user information to be maintained and synchronized between directories.

#### Reduced Costs for Service Providers
* With SAML, you don't have to maintain user account information across multiple applications. The identity provider bears this burden.

### SAML requirements

| SSO considerations              | Preferences                                                          |
|---------------------------------|----------------------------------------------------------------------|
| Scope of user credentials (IdP) | Should be all users.                                                 |
| Type of connection	          | Both IdP initiated and SP initiated.                                 |
| Expected NameID value format	  | Supports: EMAIL, TRANSIENT, PERSISTENT, UNSPECIFIED. default: EMAIL. |
| Expected attributes             | Configurable.                                                        |

* **Service provider configuration details.. [saml-service-provider/configuration](https://github.com/ran-jit/saml-service-provider/wiki/Configuration)**
* **Service provider deployment instructions.. [saml-service-provider/deployment](https://github.com/ran-jit/saml-service-provider/wiki/Deployment)**

### How It Works

Here’s a visualization of a typical SAML transaction between a service provider and an identity provider.
<br /><br />
![saml-sp-transaction](https://github.com/ran-jit/saml-service-provider/blob/master/src/main/resources/saml-sp-transaction.jpg)
1. User try to access the resource on the server, which in SAML terminology is a service provider. The service provider in turn checks to see if you're already authenticated within the system. If you are, you skip to step 7; if you're not, the service provider starts the authentication process.
2. Service provider determines the appropriate identity provider for you and redirects you to that provider.
3. Your browser sends an authentication request to the SSO service; the service then identifies you.
4. The SSO service returns an XHTML document, which includes the authentication information needed by the service provider in a SAMLResponse parameter.
5. The SAMLResponse parameter is passed on to the service provider.
6. The service provider processes this response and creates a security context for you — basically, it logs you in and then tells you where your requested resource is.
7. With this information, you can now request the resource you're interested in again.
8. The resource is finally returned to you!