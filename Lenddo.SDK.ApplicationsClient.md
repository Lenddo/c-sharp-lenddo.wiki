This guide aims to help you easily utilize the ApplicationsClient introduced in V2.6.0.  ApplicationsClient allows our partners in retrieving their data securely thru cryptography. The only way to decrypt the data transferred is by having the private key owned by the client and not shared to us. The client only needs to provide us the public key for it.

***

# Sample App
To start, make sure you have followed the sample instructions in the [https://github.com/Lenddo/c-sharp-lenddo/wiki](Wiki Homepage). after that, we add a simple button in MainWindow.xaml
![Add button for test app](https://raw.githubusercontent.com/Lenddo/c-sharp-lenddo/master/guide/images/frodo_app_add_button.png)

Modify MainWindow.xaml.cs to the following
```
using System;
using System.Windows;
using Lenddo.SDK;
using System.Json;

namespace MyLenddoIntegration
{
    /// <summary>
    /// Interaction logic for MainWindow.xaml
    /// </summary>
    public partial class MainWindow : Window
    {
        ApplicationsClient applicationsClient;
        const string PRIVATE_DECRYPT_KEY_PATH = "D:\\work\\Lenddo\\code\\c-sdk-source\\LenddoEFLManager\\private.pem";
        string strPartnerScriptId = "5c176c19f5b4950142448541";
        string strApiKey = "5643f97baa96123ee8a46f2c";
        string strApiSecret = "TNbNpQOST0R+xfQNgOJ7X4YoqgJeUNOlbr4XQ8pnirb0cPYPpOIDOD+efEd/35z3QeRN0EdSvKyH1pTavGzMCA==";

        public MainWindow()
        {
            InitializeComponent();
            Lenddo.SDK.Config.Environment = "qa";
            applicationsClient = new ApplicationsClient(strApiKey, strApiSecret, strPartnerScriptId, PRIVATE_DECRYPT_KEY_PATH);
        }

        private void Button_Click(object sender, RoutedEventArgs e)
        {
            //sample to retrieve the first 50 records for the past 90 days
            applicationsClient.GetApplications(
                new ApplicationsClient.GetApplicationsOptions(10, 1, DateTime.Now.AddDays(-90)),
                (Exception ex, JsonValue response) =>
                {
                    if (ex != null)
                    {
                        MessageBox.Show(ex.Message.ToString(), "Error", MessageBoxButton.OK);
                    }
                    else if (response["data_count"] <= 0)
                    {
                        MessageBox.Show("No applications for this partnerscript", "Error", MessageBoxButton.OK);
                    }
                    else
                    {
                        MessageBox.Show(response.ToString(), "Result");
                    }
                });
        }
    }
}
```

now run the app and click the button. You should get something like the response below
![Click button for test app](https://raw.githubusercontent.com/Lenddo/c-sharp-lenddo/master/guide/images/frodo_app_click_button.png)

# Code Analysis
![Code explanation](https://raw.githubusercontent.com/Lenddo/c-sharp-lenddo/master/guide/images/frodo_app_code.png)

***

# Decryption Key
The decryption key (PEM File) should exist in your local directory or network which will then be used during instantiation of the client

To generate the key, run the following in your terminal to create the private key
```
openssl genrsa -out private.pem 2048
```

Then create a public key (this will be provided to us through your respective account manager)
```
openssl rsa -in private.pem -outform PEM -pubout -out public.pem
```

***
# Functions
The client object has 3 main functions explained below
|Parameters	|•	pageSize - The size of records (max 100) to retrieve per request/page|
|               |•	pageNumber - The page number to retrieve from|
|               |•	dateFrom - The date the request will start at. defaults to system time less 24 hours|
|               |•	dateTo - The date the request will stop at. defaults to system time|
|Sample JSON result|	{{"application_ids": ["TESTjvw6irp0", "qa-5XrLajgGK9", "hdjdjdjcjciftyyey46355", "gjtiggfryuf4534", "hfufitkghhj", "qa-44GyoKLuGU", "ufnkg", "gggygryftt4557876", "jvyhfugruytf6355", "qa-FmOydnAn0F"], "data_count": 19, "page_count": 2}}|

| Function Name | GetApplications()  |
|---|---|
| Description | Retrieves a list of applications based on the date range, page size and page index (pagination) |
| Parameters | •	pageSize - The size of records (max 100) to retrieve per request/page •	pageNumber - The page number to retrieve from •	dateFrom - The date the request will start at. defaults to system time less 24 hours •	dateTo - The date the request will stop at. defaults to system time |
| Sample JSON result | {{"application_ids": ["TESTjvw6irp0", "qa-5XrLajgGK9", "hdjdjdjcjciftyyey46355", "gjtiggfryuf4534", "hfufitkghhj", "qa-44GyoKLuGU", "ufnkg", "gggygryftt4557876", "jvyhfugruytf6355", "qa-FmOydnAn0F"], "data_count": 19, "page_count": 2}} |

