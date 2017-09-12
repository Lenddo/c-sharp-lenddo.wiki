#Introduction
The Service Client is used for checking a Lenddo Application Submission's state. Is it Verified? what is the Lenddo Score? What is Lenddo's recommendation? (Approve or Deny the user).

##GetApplicationVerification
```c#
GetApplicationVerification(string applicationId, string partnerScriptId, Callback clientCallback)
This function checks the verification state of the User Application.
```

###Parameters
* **applicationId** - The unique id of the application submission.
* **partnerScriptId**- The partnerscript id used during the application submission.
* **clientCallback** - An anonymous function that gets called upon completion. This function must contain parameter of type GetApplicationVerificationResponse.

Example
```c#
serviceClient.GetApplicationVerification(CLIENT_ID, PARTNER_SCRIPT_ID, (ServiceClient.GetApplicationVerificationResponse response) => {
	if (response.Error != null)
	{
		if (response.Body != null)
		{
			Textbox1.Text = "Error returned:" + response.Body;
		}
		else
		{
			Textbox1.Text = "ERROR:" + response.Error.Message;
		}
	}
	else
	{
		Textbox1.Text = "Hello Partnerscript#" + response.Data.PartnerScriptId.ToString() + "!";
	}
});
```

##GetApplicationScore
```c#
GetApplicationScore(string applicationId, string partnerScriptId, Callback clientCallback)
This function checks the Lenddo Score result of the User Application.
```

###Parameters
* **applicationId** - The unique id of the application submission.
* **partnerScriptId**- The partnerscript id used during the application submission.
* **clientCallback** - An anonymous function that gets called upon completion. This function must contain parameter of type GetApplicationScoreResponse.

Example
```c#
serviceClient.GetApplicationScore(CLIENT_ID, PARTNER_SCRIPT_ID, (ServiceClient.GetApplicationScoreResponse response ) => {
	if (response.Error != null)
	{
		if (response.Body != null)
		{
			Textbox1.Text = "Error returned:" + response.Body;
		}
		else
		{
			Textbox1.Text = "ERROR:" + response.Error.Message;
		}
	}
	else
	{
		Textbox1.Text = "Congratulations! You scored " + response.Data.Score.ToString() + "!";
	}
});
```

##GetApplicationDecision
```c#
GetApplicationDecision(string applicationId, string partnerScriptId, Callback clientCallback)
This function checks the Lenddo Decision for the User Application.
```

###Parameters
* **applicationId** - The unique id of the application submission.
* **partnerScriptId**- The partnerscript id used during the application submission.
* **clientCallback** - An anonymous function that gets called upon completion. This function must contain parameter of type GetApplicationDecisionResponse.

Example
```c#
serviceClient.GetApplicationDecision(CLIENT_ID, PARTNER_SCRIPT_ID, (ServiceClient.GetApplicationDecisionResponse response ) => {
	if (response.Error != null)
	{
		if (response.Body != null)
		{
			Textbox1.Text = "Error returned:" + response.Body;
		}
		else
		{
			Textbox1.Text = "ERROR:" + response.Error.Message;
		}
	}
	else
	{
		Textbox1.Text = "Lenddo recommends that you " + response.Data.Decision.ToString() + " the applicant!";
	}
});
```