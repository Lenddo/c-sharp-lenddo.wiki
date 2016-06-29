#Introduction
The **WhiteLabelClient** allows 3rd party clients to utilize Lenddo services without having the user leave their own ecosystem. It provides two primary functions, sending a network token (SendPartnerToken), and sending an application (CommitPartnerJob).

##SendPartnerToken
```
//Format
SendPartnerToken(string applicationId, Providers provider, string oAuthKey, string oAuthSecret, SendPartnerTokenCallback clientCallback)
```
This function allows you to send social network oauth tokens to Lenddo. These tokens will be used in the second step (CommitPartnerJob) to provide scoring services for your client. This call returns a profile_id which you will be required to save so that you can send it for use with the CommitPartnerJob function.

###Parameters
* **applicationId** - this is the client id that you're posting the token for. This must match the APPLICATION_ID you use in the CommitPartnerJob function.
* **provider**- this is the token provider. Valid values are provided in the enum WhiteLabelClient.Providers.
* **oAuthKey**- this is the key returned by oauth for interacting with the token.

    > **note:** The **key** and **secret** are not your _application_ key and secret.
    > They're the values which are returned after a user successfully authenticates with the social network's oauth.successfully authenticates with the social network's oauth.

* **oAuthSecret**- optional, put an empty string if not applicable. Some OAuth providers may return a secret, when this is returned Lenddo will required the secret to use the token.
* **clientCallback** - An anonymous function that gets called upon completion. This function must contain parameter of type SendPartnerTokenResponse.

Example
```
WhiteLabelClient whiteLabelClient = new WhiteLabelClient(API_USER, API_SECRET);
whiteLabelClient.SendPartnerToken(CLIENT_ID, WhiteLabelClient.Providers.Facebook,
	"V@l1dOAuthKeyF0RProV1Der", null, (SendPartnerTokenResponse response) => {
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
		this.txtLenddoSays.Text = "Generated profile Id '" + response.Data.ProfileId.ToString() + "'.";
	}
});
```

##CommitPartnerJobCallback
```
//Format
CommitPartnerJob(string applicationId, string partnerScriptId, string[] profileIds, VerificationData verification, CommitPartnerJobCallback clientCallback)
```
This function creates a job for scoring based on the a one-time-use id (known as the APPLICATION_ID), a list of profile_ids which you gathered from the first service call, and finally a partner_script_id which dictates how Lenddo will inform you of the results.

###Parameters
* **applicationId** - This is essentially a one time use transaction id. Once this ID is used it cannot be used again. You can use this value in the ServiceClient::applicationScore to retrieve the score results.
* **partnerScriptId**- this is the Partnerscript Id that will be used for the transaction.
* **profileIds**- This is an array of ID's composed from the results from calling the WhiteLabelClient.SendPartnerToken.
* **verification**- This is an optional argument which will allow you to send probe data with the verification struct object.
* **clientCallback** - An anonymous function that gets called upon completion. This function must contain parameter of type CommitPartnerJobResponse.

Example
```
WhiteLabelClient whiteLabelClient = new WhiteLabelClient(API_USER, API_SECRET);
whiteLabelClient.CommitPartnerJob(CLIENT_ID, PARTNER_SCRIPT_ID, profileIds, ver, (CommitPartnerJobResponse response) => {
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
                if (response.Data.IsSuccess) {
                    Textbox1.Text = "Job submitted successfully!";
                } else
                    this.txtLenddoSays.Text = "Job was not submitted successfully!";
                }
	}
});
```