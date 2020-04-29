# Introduction
The C# Lenddo Client is a .NET Standard (2.0) Class Library used to make it easier for .NET Developers to create applications to access the Lenddo Services. The function calls are all done asynchronously and responses are received thru a callback delegate. This library is available here but is best retrieved thru NUGET.

# How to use
First, start a new project whether a console or webform application using the latest .NET Framework or Standard editions. 
![New project creation using Visual Studio](https://raw.githubusercontent.com/Lenddo/c-sharp-lenddo/master/guide/images/new_project.png)
Then add the LenddoSDK.dll as a reference to this project. you may add it manually as a referenced dll or via Nuget Package Manager.

# Nuget Package Installation
The best way to use the SDK is thru Nuget. 

![NUGET: LenddoSDK](https://raw.githubusercontent.com/Lenddo/c-sharp-lenddo/master/guide/images/nuget_open.png)

The following needs to be installed on the client application. _[for instructions on using NuGet please check out this [link](http://www.c-sharpcorner.com/UploadFile/8a67c0/use-nuget-package-manager-in-visual-studio-2015/)]_
* LenddoSDK v2.8.0
* System.Json v4.5.0
(Note that installing these may also auto include some dependent modules)

![NUGET: LenddoSDK](https://raw.githubusercontent.com/Lenddo/c-sharp-lenddo/master/guide/images/nuget_lenddosdk.png)

![NUGET: LenddoSDK](https://raw.githubusercontent.com/Lenddo/c-sharp-lenddo/master/guide/images/nuget_json.png)

## Sample Code
Lets try running one of the available clients and get a result from the server.

```c#
using Lenddo.SDK;
using Lenddo.SDK.ServiceClient;
```

For this example, we will use the [ServiceClient](https://github.com/Lenddo/c-sharp-lenddo/wiki/Lenddo.SDK.ServiceClient). To instantiate any Lenddo Client, it requires an API User Key and API Secret which is required to securely perform the necessary connections.

* An API User key is a unique identifier provided by Lenddo to identify the partner application
* API Secret is a hash provided by Lenddo to a partner that is used to authenticate the API User
* API Secret is a 24 character hex provided by Lenddo to a partner that is used to identify a certain product configuration.

```c#
string API_USER = "AUniQuEcodeProviDedByL3nDdo";
string API_SECRET = "SEcR3TKeyThatISassOciaTedWithTHeAPIUser";
string PARTNER_SCRIPT_ID = "0123456789abcd0123456789";
ServiceClient serviceClient = new ServiceClient(API_USER, API_SECRET, PARTNER_SCRIPT_ID );
```

Let us invoke the GetApplicationVerification function and see the response
```c#

serviceClient.GetApplicationVerification(PARTNER_SCRIPT_ID , "MyAppId", (GetApplicationVerificationResponse response) => {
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