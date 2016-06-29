#Introduction
The Service Client is used for checking a Lenddo Application Submission's state. Is it Verified? what is the Lenddo Score? What is Lenddo's recommendation? (Approve or Deny the user).

##ApplicationVerification
```c#
ApplicationVerification(string applicationId, string partnerScriptId, Callback clientCallback)
This function checks the verification state of the User Application.
```

###Parameters
* **applicationId** - The unique id of the application submission.
* **partnerScriptId**- The partnerscript id used during the application submission.
* **clientCallback** - An anonymous function that gets called upon completion. This function must contain parameter of type ApplicationVerificationResponse.

Example
```c#
serviceClient.ApplicationVerification(MYNT_CLIENT_ID, MYNT_PARTNER_SCRIPT_ID, (ApplicationVerificationResponse response) => {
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

##ApplicationScore
```c#
ApplicationScore(string applicationId, string partnerScriptId, Callback clientCallback)
This function checks the Lenddo Score result of the User Application.
```

###Parameters
* **applicationId** - The unique id of the application submission.
* **partnerScriptId**- The partnerscript id used during the application submission.
* **clientCallback** - An anonymous function that gets called upon completion. This function must contain parameter of type ApplicationScoreResponse.

Example
```c#
serviceClient.ApplicationScore(MYNT_CLIENT_ID, MYNT_PARTNER_SCRIPT_ID, (ApplicationScoreResponse response ) => {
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

##ApplicationDecision
```c#
ApplicationDecision(string applicationId, string partnerScriptId, Callback clientCallback)
This function checks the Lenddo Decision for the User Application.
```

###Parameters
* **applicationId** - The unique id of the application submission.
* **partnerScriptId**- The partnerscript id used during the application submission.
* **clientCallback** - An anonymous function that gets called upon completion. This function must contain parameter of type ApplicationDecisionResponse.

Example
```c#
serviceClient.ApplicationDecision(MYNT_CLIENT_ID, MYNT_PARTNER_SCRIPT_ID, (ApplicationDecisionResponse response ) => {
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