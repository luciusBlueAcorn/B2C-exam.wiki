**If you import cartridges before you have an active server connection or have failed to link a cartridge to the server, perform the following steps to ensure that cartridges upload correctly:**

1. Right click the server connection and select Properties
2. In the properties dialog, select Project References. Then select the cartridge that you want uploaded to the server connection. Click OK

**If auto-upload is disabled**

Under certain error conditions, auto-upload is automatically disabled so that the error messages are not shown repeatedly. For example, if your server is unreachable, the upload file operation continually shows an 'unable to connect' error dialog.

Studio disables auto-upload under the following conditions:

* studio encounters errors connecting to the server

* your API is out-of-date and you choose not to download the new API, then we disable auto-upload. If you eventually download the new API, auto-upload is no longer disabled.

* the upload staging directory doesn't exist.

**Server Connection Issue**

* check that the server connection has Active Server and Auto Upload selected

  * in studio, on the navigator tab, view the connection folder icon
  * or, on the studio toolbar, click the Salesforce B2C Commerce Server icon, and select the CommerceCloudServer connection

* check the server connection configuration

  * in studio, on the navigator tab, right-click CommerceCloudServer
  * select B2C Commerce Server > Update Server Configuration
    * check that the correct instance is configured
    * check that the correct user and password are entered

* check whether a firewall is interfering with your connection

* To force an upload
  * on the Studio toolbar, click the Commerce Cloud server button > the connection > Upload Cartridges
