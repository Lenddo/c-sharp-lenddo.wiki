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
serviceClient.ApplicationVerification(MYNT_CLIENT_ID, MYNT_PARTNER_SCRIPT_ID, (IResponse result) => {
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

##ApplicationScore(string applicationId, string partnerScriptId, Callback clientCallback)
This function checks the Lenddo Score result of the User Application.

###Parameters
* applicationId - The unique id of the application submission.
* partnerScriptId- The partnerscript id used during the application submission.
* clientCallback - An anonymous function that gets called upon completion. This function must contain parameter of type IResponse.

Example
```
serviceClient.ApplicationScore(MYNT_CLIENT_ID, MYNT_PARTNER_SCRIPT_ID, (IResponse result) => {
                ApplicationScoreResponse response = (ApplicationScoreResponse) result;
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
                    this.txtLenddoSays.Text = "Congratulations! You scored " + response.Data.Score.ToString() + "!";
                }
            });
```

##ApplicationDecision(string applicationId, string partnerScriptId, Callback clientCallback)
This function checks the Lenddo Decision for the User Application.

###Parameters
* applicationId - The unique id of the application submission.
* partnerScriptId- The partnerscript id used during the application submission.
* clientCallback - An anonymous function that gets called upon completion. This function must contain parameter of type IResponse.

Example
```
serviceClient.ApplicationDecision(MYNT_CLIENT_ID, MYNT_PARTNER_SCRIPT_ID, (IResponse result) => {
                ApplicationDecisionResponse response = (ApplicationDecisionResponse) result;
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
                    this.txtLenddoSays.Text = "Lenddo recomends that you " + response.Data.Decision.ToString() + " the applicant!";
                }
            });
```