# Introduction
The C# Lenddo Client is a .NET Standard (1.3) Class Library used to make it easier for .NET Developers to create applications to access the Lenddo Services. The function calls are all done asynchronously and responses are received thru a callback delegate.

# Dependencies
The following needs to be installed on the client application referencing the library. You can find of these DLL's in [NuGet Package Manager](https://visualstudiogallery.msdn.microsoft.com/27077b70-9dad-4c64-adcf-c7cf6bc9970c) of Visual Studio.
_[for instructions on using NuGet please check out this [link](http://www.c-sharpcorner.com/UploadFile/8a67c0/use-nuget-package-manager-in-visual-studio-2015/)]_
* Newtonsoft.json 10.0.3
* System.Json v4.4.0
* System.Net.Http v4.3.2
* System.Runtime.Serialization.Json 4.3.0
* System.Runtime.Serialization.Primitives 4.3.0
(Note that installing these will also include some dependent modules)

# How to use
First, start a new project whether a console or webform application then add the LenddoSDK.dll as a reference to this project. The namespace Lenddo.SDK contains the client classes that we instantiate to access the necessary services.

```c#
using Lenddo.SDK;
```

For this example, we will use the [ServiceClient](https://github.com/Lenddo/c-sharp-lenddo/wiki/Lenddo.SDK.ServiceClient). To instantiate any Lenddo Client, it requires an API User Key and API Secret which is required to securely perform the necessary connections.

* An API User key is a unique identifier provided by Lenddo to identify the partner application
* API Secret is a hash provided by Lenddo to a partner that is used to authenticate the API User

```c#
string API_USER = "AUniQuEcodeProviDedByL3nDdo";
string API_SECRET = "SEcR3TKeyThatISassOciaTedWithTHeAPIUser";
ServiceClient serviceClient = new ServiceClient(API_USER, API_SECRET);
```

Let us invoke the GetApplicationVerification function and see the response
```c#

serviceClient.GetApplicationVerification("MyPartnerScriptId", "MyAppId", (ServiceClient.GetApplicationVerificationResponse response) => {
    try {
        //Lenddo server has responded, do anything you want here
 if (response.Error != null)
          {
              if (response.Body != null)
              {
                 Console.WriteLine("[A] Error returned:" + response.Body);
              }
              else
              {
                 Console.WriteLine("[A] ERROR:" + response);
              }
          }
          else
          {
              Console.WriteLine("[A] Hello Partnerscript#" + response.Data.PartnerScriptId.ToString() + "!");
          }
    } catch (Exception ex) {
        //handle errors here
    }
    Console.Readline();
});
```

## Callback
The GetApplicationVerification sample above requires 3 parameters, the first two are the necessary parameters to make the request while the third is an Anonymous Function that serves as the callback. In the SDK, the Callback parameter is a delegate or function which return a parameter that inherits from Lenddo.SDK.APIResponse. Once the client SDK receives a response from the Lenddo Services, it will try to manage the data and then trigger the callback passing all these data into this parameter. all the API Functions in the SDK receives responses thru this callback scheme. The reason behind it is the fact that the calls are all done **Asynchronously** and therefore it is up to the developer consuming this SDK to manage the client interface state to ensure that their users will not get confused if the request was submitted or is in progress.

The sample callback that boxes the response using the APIResponse class
```c#
(APIResponse result) => {
    try {
        //Lenddo server has responded, do anything you want here
    } catch (Exception ex) {
        //handle errors here
    }
}
```