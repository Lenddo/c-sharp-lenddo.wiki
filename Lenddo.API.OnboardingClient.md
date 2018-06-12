# Introduction
The **OnboardingClient** allows 3rd party clients to utilize Lenddo's Authorize-API services without having the user leave their own ecosystem.

## SendPriorityData
```c#
//Format
SendPriorityData(string partnerScriptId, string applicationId, JsonObject partnerData, JsonObject verificationData, SendPriorityDataCallback clientCallback)
```
This function allows you to send prioritydata to be used for an application which requires it. Note that this works only for Partner Scripts that requires priority data input. This can be sent anytime even before an onboarding application was made for a certain application_id

### Parameters
* **partnerScriptId** - this is the PartnerScriptID provided by lenddo to the partner for these transactions.
* **applicationId** - this is the unique client/user identifier for a certain onboarding transaction. note that this should be unique per transaction so even if its the same user, a new one should be used to identify the user's transaction.
* **partnerData**- this is a C# JsonObject that contains data we want/need to provide to lenddo which can help improve the accuracy of the user scoring process.
* **verificationData**- this is a C# JsonObject that contains data we need to provide to lenddo which can help improve the accuracy of the verification process. The difference between this and partnerData is the mapping. If certain data can be broken down and provided following the verification data struct, then it can increase accuracy for the verification score.
* **clientCallback** - An anonymous function that gets called upon completion. This function must contain parameter of type SendPriorityDataResponse.

Example
```c#
OnboardingClient onboardingClient = new OnboardingClient(API_USER, API_SECRET);

JsonObject verificationData = new JsonObject
{
	{ "name",
		new JsonObject {
			{ "first", "adonis" },
			{ "middle", "Lee" },
			{ "last", "Villamor" }
		}
	},
	{ "employer", "LENDDO PTE. LTD." },
	{ "university", "De LaSalle University" }
};

JsonObject partnerData = new JsonObject
{
	{ "eats", "food" },
	{ "drinks", "juice" },
	{ "loves", "games" }
};

onboardingClient.SendPriorityData(ONBRD_PARTNER_SCRIPT_ID,
                ONBRD_APPLICATION_ID, partnerData, verificationData, (SendPriorityDataResponse response) => {
	if (response2.Error != null)
	{
		if (response2.JSON != null && response2.JSON.Count > 0)
		{
			Console.WriteLine("Error returned:" + response2.JSON.ToString());
			return;
		}
		else
		{
			Console.WriteLine("ERROR:" + response2.Error.Message);
			return;
		}
	}
	else
	{
		Console.WriteLine("Submitted : " + response2.JSON["submitted"].ToString());
		return;
	}
});
```

## CreateConfiguredSession
```c#
//Format
CreateConfiguredSession(string partnerScriptId, string applicationId, JsonObject partnerData, JsonObject verificationData, CreateConfiguredSessionCallback clientCallback)
```
This function creates a preconfigured onboarding session within the Authorize-API. This allows a partner to make onboarding easier by allowing users to start onboarding without the need to register their information which the partner already provided. The call would generate a short URL string that a user can go to in order to start the onboarding session.

### Parameters
* **partnerScriptId** - this is the PartnerScriptID provided by lenddo to the partner for these transactions.
* **applicationId** - this is the unique client/user identifier for a certain onboarding transaction. note that this should be unique per transaction so even if its the same user, a new one should be used to identify the user's transaction.
* **partnerData**- this is a C# JsonObject that contains data we want/need to provide to lenddo which can help improve the accuracy of the user scoring process.
* **verificationData**- this is a C# JsonObject that contains data we need to provide to lenddo which can help improve the accuracy of the verification process. The difference between this and partnerData is the mapping. If certain data can be broken down and provided following the verification data struct, then it can increase accuracy for the verification score.
* **clientCallback** - An anonymous function that gets called upon completion. This function must contain parameter of type CreateConfiguredSessionResponse.

Example
```c#
//note that authorize-api uses a different authentication scheme and to start this you must call StartConnection()
onboardingClient.StartConnection((StartConnectionResponse response) =>
{
	if (response.Error != null)
	{
		Console.WriteLine("[F] Error returned:" + response.Error.Message);
		return;
	}

	JsonObject verificationData = new JsonObject
	{
		{ "name",
			new JsonObject {
				{ "first", "adonis" },
				{ "middle", "Lee" },
				{ "last", "Villamor" }
			}
		},
		{ "employer", "LENDDO PTE. LTD." },
		{ "university", "De LaSalle University" },
	};
	onboardingClient.CreateConfiguredSession(
		ONBRD_PARTNER_SCRIPT_ID,
		ONBRD_APPLICATION_ID,
		null,
		verificationData,
		(CreateConfiguredSessionResponse response2) => {
			if (response2.Error != null)
			{
				if (response2.JSON != null && response2.JSON.Count > 0)
				{
					Console.WriteLine("Error returned:" + response2.JSON.ToString());
				}
				else
				{
					Console.WriteLine("ERROR:" + response2.Error.Message);
				}
			}
			else
			{
				Console.WriteLine("Short URL is : " + response2.JSON["short_url"].ToString());
			}
		});
});
```