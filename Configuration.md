| Property Name | Description |
|---------------|-------------|
| |
| | **Server configuration** |
| server.port| service port number. |
| server.loadBalancerEnv | service provider is running in proxy environment make it to 'true'. _default: 'false'._|
| |
| | **SSL certificate configuration** |
| ssl.enabled | must be 'true'. |
| ssl.key-store | ssl key store file location (_.jks extension file_). |
| ssl.key-alias | ssl key store alias. |
| ssl.key-store-password | ssl key store password. |
| |
| | **Tenant/Client identifier** |
| tenant.identifier | supported values: DNS, ATTRIBUTE. |
| tenant.identifierParam | attribute tenant identifier parameter. |
| |
| | **Service Provider configuration** |
| sp.entityId | service provider entity id (_this will be changed based on the selected tenant identifier_). |
| sp.nameId | name id formats (supported values: EMAIL,TRANSIENT,PERSISTENT,UNSPECIFIED). _default: EMAIL_. |
| sp.responseSkew | time difference between SP and IDP response. _default: 90 (seconds)_. |
| |
| | **Service Provider endpoint** |
| sp.url.base | service provider application base url. |
| sp.url.homePage | organization home page url. |
| sp.url.errorPage | organization error page url. _default: /error.html_ |
| sp.url.login | service provider login uri (entry point). _example: /sso/signin_ |
| sp.url.logout | service provider logout uri (exit point). _example: /sso/signout_ |
| sp.url.metadata | service provider metadata uri. _example: /sso/exchange/data_ |
| sp.url.loginFilter | service provider Assertion Consumer Service (ACS) uri. _example: /sso/web/signin_ |
| sp.url.logoutFilter | service provider Single Logout Endpoint. _example: /sso/web/signout_ |
| sp.url.authSuccessRedirection | authentication success redirection uri. _example: /auth/token_ |
| |
| | **Identity Provider configuration** |
| saml.idp.tenantId | tenant 'unique id'. Based on the value tenant is been identified. |
| | **Identity Provider Metadata** |
| saml.idp.metadata.filePath | metadata file location. _example: /Users/ranmanic/ping-idp.xml [or] https://sp.ranmanic.in/sso/exchange/data_. |
| saml.idp.metadata.trust-check | metadata truest check (If certificate is expired make it to 'false'. But recommended value is 'true'). |
| saml.idp.metadata.type | metadata file resource type (supported values: FILE, URL). |
