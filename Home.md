#Table of Contents
* [Home](https://github.com/Lenddo/c-sharp-lenddo/wiki/Home/_edit)
* -[Service Client](https://github.com/Lenddo/c-sharp-lenddo/wiki/ServiceClient)

#Introduction
The C# Lenddo Client is a .NET (portable) Class Library used to make it easier for .NET Developers to create applications to access the Lenddo Services. Note that function calls are done asynchronously.

## Latest Version : 1.0.0.0

#Dependencies
The following needs to be installed on the client application referencing the library. You can find these dll in NuGet Package Manager of Visual Studio.
* PCLCrypto v2.0.147
* Microsoft.AspNet.WebApi.Client v5.2.3

#How to use
First reference the Lenddo API and Response namespace.
```
using Lenddo.API;
using Lenddo.API.Responses;
```
For this example, we will use the Service Client. To instantiate any Lenddo Client, it requires an API User Key and API Secret which is required to securely perform the necessary connections.

```
string API_USER = "AUniQuEcodeProviDedByL3nDdo";
string API_SECRET = "SEcR3TKeyThatISassOciaTedWithTHeAPIUser";
ServiceClient serviceClient = new ServiceClient(API_USER, API_SECRET);
```

Let us invoke 1 of the functions and see the response
```

serviceClient.ApplicationVerification("MyAppId", "MyPartnerScriptId", (IResponse result) => {
   ApplicationVerificationResponse response = (ApplicationVerificationResponse) result;
      if (response.Error != null)
      {
         if (response.Body != null)
      {
         this.txtLenddoSays.Text = "Error returned:" + response.Body;
      }
         else
      {
         this.txtLenddoSays.Text = "ERROR:" + response.Error.Message;
      }
   }
   else
   {
      this.txtLenddoSays.Text = "Hello Partnerscript#" + response.Data.PartnerScriptId.ToString() + "!";
   }
});
```
