## Properties and Configuration

This section includes topics about configuring the service provider inside [application.yml](https://github.com/ran-jit/saml-service-provider/blob/master/src/main/resources/application.yml) file and the detailed description.

| Property name | Description |
|---------------|-------------|
| |
| | **Server configuration** |
| server.port| service port number. |
| server.loadBalancerEnv | service provider is running in proxy environment make it to 'true'. <br/>&nbsp;&nbsp; _<u>default</u>: 'false'_|
| |
| | **SSL certificate configuration** |
| ssl.enabled | must be 'true'. |
| ssl.key-store | ssl key store file location. (_.jks extension file_) |
| ssl.key-alias | ssl key store alias. |
| ssl.key-store-password | ssl key store password. |
| |
| | **Tenant/Client identifier** |
| tenant.identifier | <u>supported values</u>: DNS, ATTRIBUTE <br /><br /> <p><table><tr><td>DNS</td><td><u>request url</u>: https://google.ranmanic.in. Based on the sub domain name tenant is been identified, client/tenant is "google".<br/><br/> for reference, <a href="https://github.com/ran-jit/saml-service-provider/tree/master/src/main/resources/config/dns/application.yml" target="_blank">sample configuration file</a></td></tr><tr><td>ATTRIBUTE</td><td><u>request url</u>: https://sp.ranmanic.in?tenant=google </a>. Based on the url parameter (tenant.identifierParam value) tenant is been identified, client/tenant is "google". <br/><br/> for reference, <a href="https://github.com/ran-jit/saml-service-provider/tree/master/src/main/resources/config/attribute/application.yml" target='_blank'>sample configuration file</a></td></tr></table></p> |
| tenant.identifierParam | attribute tenant identifier parameter. <br/>&nbsp;&nbsp; _<u>note</u>: https://sp.ranmanic.in?tenant=google. "tenant" is the identifierParam value._ |
| |
| | **Service Provider configuration** |
| sp.entityId | service provider entity id. (_this will be changed at runtime based on the tenant identifier_) |
| sp.nameId | name id formats. (<u>supported values</u>: EMAIL,TRANSIENT,PERSISTENT,UNSPECIFIED) <br/>&nbsp;&nbsp; _<u>default</u>: EMAIL_ <br/>&nbsp;&nbsp; _<u>note</u>: make sure values without blank spaces (like EMAIL,TRANSIENT)_ |
| sp.responseSkew | time difference between SP and IDP response. <br/>&nbsp;&nbsp; _<u>default</u>: 90 (seconds)_ |
| |
| | **Service Provider endpoint** |
| sp.url.base | service provider application base url. |
| sp.url.homePage | organization home page url. |
| sp.url.errorPage | organization error page url. <br/>&nbsp;&nbsp; _<u>default</u>: /error.html_ |
| sp.url.login | service provider login uri (entry point). <br/>&nbsp;&nbsp; _<u>example</u>: /sso/signin_ |
| sp.url.logout | service provider logout uri (exit point). <br/>&nbsp;&nbsp; _<u>example</u>: /sso/signout_ |
| sp.url.metadata | service provider metadata uri. <br/>&nbsp;&nbsp; _<u>example</u>: /sso/exchange/data_ |
| sp.url.loginFilter | service provider Assertion Consumer Service (ACS) uri. <br/>&nbsp;&nbsp; _<u>example</u>: /sso/web/signin_ |
| sp.url.logoutFilter | service provider Single Logout Endpoint. <br/>&nbsp;&nbsp; _<u>example</u>: /sso/web/signout_ |
| sp.url.authSuccessRedirection | authentication success redirection uri. <br/>&nbsp;&nbsp; _<u>example</u>: /auth/token_ |
| |
| | **Identity Provider configuration** |
| saml.idp.tenantId | tenant 'unique id'. Based on the value tenant is been identified. |
| | **Identity Provider Metadata** |
| saml.idp.metadata.filePath | metadata file location. <br/>&nbsp;&nbsp; _<u>example</u>: /Users/ranmanic/ping-idp.xml [or] https://sp.ranmanic.in/sso/exchange/data_ |
| saml.idp.metadata.trust-check | metadata truest check. <br/>&nbsp;&nbsp; _<u>note</u>: If certificate is expired make it to 'false'. But recommended value is 'true'_ |
| saml.idp.metadata.type | metadata file resource type. <br/>&nbsp;&nbsp; _<u>supported values</u>: FILE, URL_ |

* **Service provider deployment instructions.. [saml-service-provider/deployment](https://github.com/ran-jit/saml-service-provider/wiki/Deployment)**