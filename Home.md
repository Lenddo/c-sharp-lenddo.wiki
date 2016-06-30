<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Latest Version : 1.0.0.0](#latest-version--1000)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

#Introduction
The C# Lenddo Client is a .NET (portable) Class Library used to make it easier for .NET Developers to create applications to access the Lenddo Services. The function calls are all done asynchronously and responses are received thru a callback delegate.

#Dependencies
The following needs to be installed on the client application referencing the library. You can find these dll in NuGet Package Manager of Visual Studio.
* PCLCrypto v2.0.147
* Microsoft.AspNet.WebApi.Client v5.2.3

#How to use
First we must reference the Lenddo API and Response namespace. The API namespace contains the client classes that we instantiate to access the necessary services while the API.Response namespace contains the classes that defines the response types that the clients may return.
```c#
using Lenddo.API;
using Lenddo.API.Responses;
```
For this example, we will use the [ServiceClient](https://github.com/Lenddo/c-sharp-lenddo/wiki/Lenddo.API.ServiceClient). To instantiate any Lenddo Client, it requires an API User Key and API Secret which is required to securely perform the necessary connections.

* An API User key is a unique identifier provided by Lenddo to identify the partner application
* API Secret is a hash provided by Lenddo to a partner that is used to authenticate the API User
```c#
string API_USER = "AUniQuEcodeProviDedByL3nDdo";
string API_SECRET = "SEcR3TKeyThatISassOciaTedWithTHeAPIUser";
ServiceClient serviceClient = new ServiceClient(API_USER, API_SECRET);
```

Let us invoke the ApplicationVerification function and see the response
```c#

serviceClient.ApplicationVerification("MyAppId", "MyPartnerScriptId", (IResponse result) => {
    try {
        //Lenddo server has responded, do anything you want here
    } catch (Exception ex) {
        //handle errors here
    }
});
```

##Callback
The ApplicationVerification sample above requires 3 parameters, the first two are the necessary parameters to make the request while the third is an Anonymous Function that serves as the callback. In the SDK, the Callback parameter is a delegate which has the format `Callback(Lenddo.API.Response.IResponse response)`. Once the client SDK receives a response from the Lenddo Services, it will try to manage the data and then trigger the callback passing all these data into the IResponse parameter. all the API Functions in the SDK receives responses thru this callback scheme. The reason behind it is the fact that the calls are all done **Asynchronously** and therefore it is up to the developer consuming this SDK to manage the client interface state to ensure that their users will not get confused if the request was submitted or is in progress.

```c#
(IResponse result) => {
    try {
        //Lenddo server has responded, do anything you want here
    } catch (Exception ex) {
        //handle errors here
    }
}
```