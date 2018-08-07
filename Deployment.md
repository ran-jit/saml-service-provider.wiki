#### This section includes, how to run service provider in your environment.

#### * Local Setup
1. Clone/download this repository. _(git clone https://github.com/ran-jit/saml-service-provider.git)_
2. Update application.yml file. _([Reference](https://github.com/ran-jit/saml-service-provider/wiki/Configuration))_
3. Run [ServiceProviderApplication.java](https://github.com/ran-jit/saml-service-provider/blob/master/src/main/java/service/provider/ServiceProviderApplication.java) file.

#### * Accessing Service Provider
<table>
<tr>
<td>Metadata URL</td>
<td>{sp.url.base value}{sp.url.metadata value} <br/> &nbsp;&nbsp; <u>example</u>: https://sp.ranmanic.in:9000/sso/exchange/data <br/> &nbsp;&nbsp; <u>sp.url.base value</u>: https://sp.ranmanic.in:9000 <br/> &nbsp;&nbsp; <u>sp.url.metadata value</u>: /sso/exchange/data</td>
</tr>
</table>