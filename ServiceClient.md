#Introduction
The Service Client is used for checking a Lenddo Application Submission's state. Is it Verified? what is the Lenddo Score? What is Lenddo's recommendation? (Approve or Deny the user).

##ApplicationVerification(string applicationId, string partnerScriptId, Callback clientCallback)
This function checks the verification state of the User Application.

###Parameters
* applicationId - The unique id of the application submission.
* partnerScriptId- The partnerscript id used during the application submission.
* clientCallback - An anonymous function that gets called upon completion. This function must contain parameter of type IResponse.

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