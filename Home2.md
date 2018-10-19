## Requirements

- [Register on the Yapily Dashboard](https://dashboard.yapily.com/register)

- [Install Postman](https://www.getpostman.com/apps)

Estimated time: ~15 mins

Start from...

Step 1 - if you do not have an application in the Yapily Dashboard

Step 5 - if you already have an application to test in the Dashboard

Step 12 - if you already have a Postman collection added

## Configure an Application

1. Register or log into the [Yapily Dashboard](https://dashboard.yapily.com/)
2. Click 'My Applications'
3. Click 'Add new' to create an application and fill in the name field.
4. Click Save and download the file containing your application's by clicking 'Download Secret'

**Note: This secret file is only generated once on application creation. If you lose the application secret, you will need to click the 'Revoke Secret' button. This will generate a new secret and also invalidate any requests using the old secret.**

5. Click 'Edit Application'
6. Click 'Add institution' in the application window
7. Select the 'Preconfigured Sandbox' tab and click 'Add' for any institution listed here. 
![Preconfigured Sandbox Institution](https://storage.googleapis.com/static.yapily.com/images/dashboard/preconfiguredSandbox.png)
(Note: The institutions in this tab are configured with an existing application registered for that institution's API. To manage your application with an institution, you will need to [register an application with the institution you are interested in](https://github.com/yapily/developer-resources/wiki/Institution-Configurations)).
8. Click 'Save'
9. Download the Secret
![Download Application Secret](https://storage.googleapis.com/static.yapily.com/images/dashboard/downloadApplicationSecret.png)

## Instructions

Complete any set of instructions below to see the Yapily API in action. The SDKs were generated for the Yapily API's [Swagger specification](https://api.yapily.com/docs/swagger.json). Alternatively, you can generate your own SDK manually or using [Swagger Code Generator](https://github.com/swagger-api/swagger-codegen).

<details>
    <summary>Using Postman</summary>
    
### Configure Postman

10. Under Tools, click 'Download Postman Collection'
11. Open Postman and import the application's Postman collection by clicking 'Import' and importing the file
![Import Postman collection](https://storage.googleapis.com/static.yapily.com/images/postman/ImportCollection.png)
12. Click the menu button (•••) for your imported collection and click Edit.
![Edit Postman variables](https://storage.googleapis.com/static.yapily.com/images/postman/Variable-Edit.png)
Under the variables tab, replace the value of the `application-secret` with the `application-secret` value from your downloaded credentials file (from step 9). Also set the value of the  `institution-id` to the ID of the institution that you added in the dashboard. This is visible in the dashboard and can also be obtained by making a call to the https://api.yapily.com/institutions endpoint in Postman.

**Notice the `application-uuid` and `application-secret` are configured in Postman as the credentials for basic authentication**

13. Expand the Application folder of your Postman collection and select the Create Users (POST https://api.yapily.com/users) request. Set a referenceId of any value you would like to represent the user in your application and click **Send**.
![Create Application User](https://storage.googleapis.com/static.yapily.com/images/postman/CreateUser.png)
14. Copy the `uuid` returned from this request and paste this as the `user-uuid` value as a global variable for this folder (the same as you did for the `application-secret` in step 12).

### User Authorisation

15. Expand the Financial Data folder of your Postman collection and select the Create Account Authorisation (POST https://api.yapily.com/account-auth-requests). Check the contents body. If you have a callback configured in the dashboard (it can be a dummy url), set it as the value of the `callback` field, otherwise remove it. Click **Send**.
![Account authorisation](https://storage.googleapis.com/static.yapily.com/images/postman/AccountAuthorisation.png)
16. Copy the `authUrl` value and paste into your internet browser. This is the url that users of your application will need to authenticate with the institution in order to authorise your application's access to their data. Follow the authorisation steps ([using the test users' credentials](https://github.com/yapily/developer-resources/wiki/Sandbox-Test-Users)).
17. Once you have logged in and given consent you will need to retrieve the consent token to sign queries for financial data and payments.

_If you used a callback: you will have received the consent token as the `consent` URL query parameter as well as the user id and institution id._

_If you did not use a callback (e.g. you intend to poll for the consent): return to Postman and select Get User Consents by Institution and hit **Send**. Copy the value of the `id` field in the response and paste it as the value for the `consent-id` Postman collection variable. Then select Get Consent and click **Send** to retrieve the consent token which is present as the `consentToken` value in the response._

Copy the consent token and set it as the value of the Postman collection variable `consent-token`.

### Get Financial Data!

18. Select the Get Accounts request and click **Send**. Copy the `accountId` of the account of interest and paste it as a Postman collection variable for your collection (see step 12).
19. Select the Get Account request and click **Send**.
20. Select the Get Transactions request and click **Send**.
</details>


<details>
    <summary>Using Java SDK</summary>

### Clone the example code

Clone the Java SDK project into a directory using Git

```
git clone git@github.com:yapily/yapily-sdk-java.git
```

### Configure the project

These steps can be completed in your IDE or on the command line. The command line commands are given below.

Change to the examples directory

```
cd yapily-sdk-java/examples
```

Open the file _src/main/java/yapily/examples/Constants.java_ in the editor of your choice and change the values of the string constants `APPLICATION_ID` and `APPLICATION_SECRET` to the application key and secret of your Yapily application obtained from the Dashboard.

In the folder _src/main/yapily/examples_ you will find classes prefixed with 'Example' (e.g. _ExampleAccountDetails.java_). Each class can be run independently with its own main method and performs a set of tasks that demonstrate connectivity to the Yapily API using the generated SDK. For classes that connect to an institution, you should set the value of the string constant `INSTITUTION_ID` to the ID of the insitution that you have added to your application in the dashboard before running.

### User Authorisation & Financial Data!

Once ready, simply run the example classes in your IDE of choice or, to run the ExampleAccountDetails class on the command line, run maven package, copy the dependencies and run the compiled class

```
mvn package
mvn dependency:copy-dependencies
java -cp target/yapily-sdk-examples-0.1.1.jar:target/dependency/* yapily.examples.ExampleAccountDetails
```

![Example Account Details](https://storage.googleapis.com/static.yapily.com/images/tutorial/exampleAccountDetailsJava.png)

</details>

## Next Steps

- Try getting account details for another institution. You will need a new consent token, as the consent token represents a user's consent for your application to query data from an institution.
- Want to see your own account data? Some banks also allow you to configure applications for access to your personal account. Add either Monzo or Starling Personal Access to your application in the Dashboard and set the relevant `institution-id` in your Postman collection variables. Follow steps 15-20, logging into your account using your own credentials.
- Some SDKs have been generated against the Yapily API's [Swagger specification](https://api.yapily.com/docs/swagger.json) with example code snippets. They can be found [here](https://github.com/yapily). Alternatively, you can generate your own SDK using [Swagger Code Generator](https://github.com/swagger-api/swagger-codegen) or manually.